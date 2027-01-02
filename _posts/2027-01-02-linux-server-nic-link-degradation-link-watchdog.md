---
layout: post
title: "39일 무중단 리눅스 서버가 갑자기 10KB/s가 된 날: 유선 NIC 링크 열화와 3분 watchdog"
date: 2027-01-02 20:00:00 +0900
categories: [Hardware]
---

밤사이 원격 터널이 갑자기 10 KB/s로 기어갔다. 이틀 전 [패킷 로스 구간에서 TCP가 주저앉는 문제](/dev/tcp-bbr-bdp-tuning-packet-loss-notes/)로 BBR과 버퍼를 손본 지 얼마 안 돼서 이번에도 상위 회선이나 혼잡제어 쪽인 줄 알았다. 그런데 `ss -ti`를 찍어 보니 재전송 15~47%, `cwnd 1`. 증상은 그때와 똑같은데 원인은 상위 회선이 아니라 **서버 유선 NIC의 링크**였다. 39일 무중단으로 굴린 RK3588 Armbian 서버였다.

## 1. 증상: 터널만 10 KB/s

원격지에서 서버 터널을 타고 오가는 속도가 10 KB/s 수준이었다. 이 정도면 웹 페이지 하나도 못 연다. 처음 의심한 건 클라이언트 Wi-Fi, 프록시, 상위 회선 순이었다. 서버 쪽 서비스도 살아 있었고 새로 띄운 것도 없었다.

서버부터 확인하니 자원은 여유였다. CPU 85% 유휴, 메모리 39%, 디스크 38%, 프록시 프로세스는 정상 가동 중이고 로그 오류는 0건, 시계도 UTC로 맞았다. "서버가 바빠서 느린 것"은 아니었다.

## 2. 단서: 재전송 15~47%, `cwnd 1`

터널 소켓의 `ss -ti`를 보니 연결마다 `bytes_retrans`가 15~47%였고, `cwnd`는 1에 붙어 있었으며 BBR 추정 대역폭은 21~280 kbps로 찍혔다. 10 KB/s(약 80 kbps)라는 체감과 정확히 맞는 숫자다.

이틀 전 글에서 손실 구간의 `cwnd` 붕괴를 봤을 때는 기본 `cubic`이 원인 중 하나였다. 이번엔 이미 `fq` + BBR이 걸려 있는데도 창이 1이었다. BBR은 손실마다 창을 반토막 내는 대신 관측한 대역폭으로 pacing을 다시 잡는데, 그 BBR이 잡은 값이 20~280 kbps라는 건 **손실이 산발적이 아니라 계속해서 난다**는 뜻이다.

그래서 NIC을 봤다. `ethtool end0`은 `Link detected: yes`, `1000 Mbps Full`, flow control rx로 정상이었고, 하드웨어 카운터도 깨끗해 보였다. CRC 오류는 39일을 합쳐 605건, fifo·tx underflow는 0, rx/tx dropped도 낮았다. 이 숫자만 보면 랜카드는 멀쩡하다.

## 3. 첫 홉 ping에서 드러난 것

방향을 바꿔 게이트웨이를 직접 찍었다. 예시 주소로 적자면 `ping -c 60 -I end0 192.0.2.1`이다.

- 60발 중 49발 도착. **손실률 18.3%**였다.
- 바로 앞서 한 5발짜리 테스트에서는 **80%** 손실이 나왔다. 순간적으로 확 뛴 것이다.
- RTT는 0.65~0.80 ms로 정상이었다. 지연이 아니라 손실이다.

첫 홉에서 이미 이만큼 빠지니 그 밖은 말할 것도 없었다. 외부 DNS(1.1.1.1) ping은 30% 손실이었고, 서버에서 인터넷으로 나가는 TCP SYN은 타임아웃이 났으며(`curl`이 DNS 단계에서 10초를 기다렸다), 반대로 외부에서 서버로 들어오는 SYN도 40~50%가 사라져서 SSH가 10번에 1번만 붙었다.

손실이 **첫 홉부터**라는 게 결정적이었다. 공유기 안쪽에서 이미 패킷이 빠지고 있으니 상위 회선이나 터널 설정 문제가 아니다. 그렇다고 공유기 문제도 아니었다. 공유기는 설정을 건드리지 않았는데 서버 쪽 링크만 리셋했더니 게이트웨이 응답이 0% 손실로 돌아왔기 때문이다. 평소엔 응답하던 공유기 UPnP(SSDP)가 밤새 침묵하던 것도 같은 손실에 응답 패킷이 묻힌 것이었다.

원인은 **유선 NIC(GMAC 이더넷 컨트롤러 + RTL8211F PHY)가 39일 무중단 가동 뒤 링크가 열화된 것**으로 판정했다. 링크 협상 결과는 1 Gbps Full로 멀쩡히 보고되고 있었지만 실제 전달은 그렇지 않았다.

## 4. 조치: 링크 리셋 한 번

로컬 콘솔이라면 한 줄이면 끝난다.

```sh
ip link set end0 down; sleep 2; ip link set end0 up
```

문제는 이 서버에 SSH로 들어와 있었다는 거다. 같은 NIC 위로 들어온 세션에서 `ip link set end0 down`을 치는 순간 연결이 끊겨 `up`은 못 친다. 그래서 systemd에 예약 실행을 걸어 두고, 세션이 끊기면 systemd가 이어서 실행하게 했다.

```sh
# 링크가 내려가며 SSH 세션이 끊기므로 예약 실행으로 건다
systemd-run --unit=link-reset --on-active=2 \
  /bin/sh -c 'ip link set end0 down; sleep 2; ip link set end0 up'
```

커널 로그에 RTL8211F PHY 재초기화가 찍히고 `Link is Up - 1Gbps/Full - flow control rx`가 올라왔다. **협상 결과는 리셋 전과 똑같은 1 Gbps Full인데 결과는 달랐다.** 링크 속도와 듀플렉스만 보고 "링크 정상"이라 결론내면 안 되는 이유다.

리셋 직후 측정값은 이랬다.

- 게이트웨이 ping 60/60, **0% 손실**. 1.1.1.1도 20/20, 0%.
- 서버에서 인터넷으로 나가는 TCP SYN 정상, 외부에서 서버로 오는 연결 0.13~0.15초로 안정(재전송 0).
- 실제 클라이언트로 443 터널을 타서 10 MB를 받아 보니 **4.66 MB/s(약 37 Mbps)**. 10 KB/s에서 300배 넘게 올라왔다.

곁다리로 정리한 것도 있다. 링크가 죽어 있는 동안 굳어 버린 터널 소켓(established 80개)은 프로세스 재시작으로 쓸어냈다. 그리고 UPnP keepalive는 SSDP 응답을 한 번 놓치면 그대로 실패하는 구조라, SSDP 3회 재시도와 직접 URL fallback(`http://192.0.2.1:52869/picsdesc.xml`, 실제로는 각자 공유기 주소)을 넣었다. 링크에 손실이 있는 동안 UPnP 매핑 갱신이 밀리면 외부 접속까지 같이 끊기니 함께 챙겨야 한다.

## 5. 재발 방지: 3분 watchdog

재부팅 없이 39일을 버틴 PHY가 또 열화할 수 있다는 걸 확인했으니, 다음엔 사람이 밤새 눈치채기 전에 서버가 스스로 리셋하게 만들었다. root 권한의 `/usr/local/sbin/link_watchdog.sh`와 `link-watchdog.service` / `.timer`다.

동작은 단순하다.

- 3분마다 게이트웨이에 ping 8발.
- 손실이 **40% 이상**이면 `end0`을 down/up.
- 리셋 뒤 **10분 쿨다운**. 그 사이에는 점검만 하고 다시 리셋하지 않는다.
- 결과는 `/var/log/link_watchdog.log`에 누적하고, 정상일 때는 `/run/link_watchdog.ok`를 남긴다.

스크립트 뼈대는 이 정도다.

```sh
#!/bin/sh
GW=192.0.2.1              # 실제로는 공유기(게이트웨이) 주소
IF=end0
LOG=/var/log/link_watchdog.log
STAMP=/run/link_watchdog.last_reset
COOLDOWN=600              # 10분

now=$(date +%s)
if [ -f "$STAMP" ] && [ $((now - $(cat "$STAMP"))) -lt $COOLDOWN ]; then
  exit 0
fi

loss=$(ping -c 8 -W 1 -I "$IF" "$GW" 2>/dev/null \
  | sed -n 's/.*, \([0-9]*\)% packet loss.*/\1/p')
[ -z "$loss" ] && loss=100

echo "$(date '+%F %T') gw=$GW loss=${loss}%" >> "$LOG"

if [ "$loss" -ge 40 ]; then
  echo "$(date '+%F %T') reset $IF (loss ${loss}%)" >> "$LOG"
  echo "$now" > "$STAMP"
  rm -f /run/link_watchdog.ok
  ip link set "$IF" down; sleep 2; ip link set "$IF" up
else
  touch /run/link_watchdog.ok
fi
```

ping이 아예 실패하면 손실률 줄이 안 나오는데, 그때는 100%로 보고 리셋한다. 타이머 유닛은 이렇다.

```ini
# /etc/systemd/system/link-watchdog.service
[Unit]
Description=Ethernet link watchdog (end0)
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/link_watchdog.sh
```

```ini
# /etc/systemd/system/link-watchdog.timer
[Unit]
Description=Run link watchdog every 3 minutes

[Timer]
OnBootSec=2min
OnUnitActiveSec=3min
AccuracySec=10s
Unit=link-watchdog.service

[Install]
WantedBy=timers.target
```

`systemctl daemon-reload && systemctl enable --now link-watchdog.timer`로 켜고, 첫 실행이 healthy로 찍히는지 확인했다.

### 8발·40%라는 숫자의 뜻

임계값 40%에 8발이면 리셋 조건은 `⌈8 × 0.40⌉ = 4발` 이상 손실이다. 1~2발(12.5~25%) 빠지는 건 그냥 넘어가고, 4발 이상 빠지면 링크를 내렸다 올린다. 정상 링크에서 우연히 한 발 튀었다고 링크가 흔들리지 않게 둔 여유다.

대가는 완만한 손실을 잘 못 잡는다는 것이다. 관측한 18.3% 손실에서 한 창(8발)이 걸릴 확률은 이항분포로 4.22%밖에 안 된다. 한 번의 점검만 보면 거의 못 잡는다. 그런데 이걸 3분마다 반복하니 평균 23.7창, 약 71분 안에 한 번은 걸린다. 40% 손실이면 창당 40.6%라 2~3창(약 7분), 5% 손실이면 창당 0.04%로 하루(480창) 안에 걸릴 확률이 16%뿐이다.

5% 정도의 손실도 TCP는 느려지지만 이 워치독은 못 잡는다. 그 정도까지 잡고 싶으면 창을 늘리거나 임계값을 낮춰야 하고, 대신 정상 링크에서 헛리셋이 날 여지가 생긴다. 리셋은 2초 링크 다운이라 부담이 크지 않지만 공짜는 아니다.

## 6. 한계와 체크리스트

확실한 건 두 가지다. 손실이 첫 홉에서 났고, 링크 리셋으로 사라졌다. "PHY 링크 열화"는 PHY 내부 레지스터를 뜯어본 게 아니라 이 정황으로 내린 판정이다. 케이블, 포트, 보드 전원·발열, PHY 노화 중 어느 쪽인지는 아직 모른다. 재발하면 케이블과 포트부터 바꿔 보고, 링크 속도를 한 단계 낮춰 고정해 보는 순으로 확인하는 게 맞다.

하드웨어 카운터가 깨끗했다는 점도 기억해 둘 만하다. CRC 오류 605건/39일, fifo·tx underflow 0, dropped 낮음 — 이런 지표만 보고 "NIC은 정상"이라 결론내면 엉뚱한 곳을 판다. 첫 홉 ping은 공짜로 할 수 있는 가장 빠른 테스트다.

같은 상황을 만나면 이 순서로 본다.

1. **`ss -ti`로 재전송·`cwnd`·pacing rate를 본다.** `cwnd`가 1이고 BBR 추정 대역폭까지 kbps면 손실이 계속 난다는 뜻이다. `cubic` 탓으로 단정하지 않는다.
2. **`ethtool end0`과 하드웨어 카운터를 본다.** 다만 정상으로 나와도 NIC을 의심 목록에서 지우지 않는다.
3. **첫 홉에 60발 이상 ping을 찍는다.** `ping -c 60 -I end0 <게이트웨이>`. 짧게 한 번 찍고 끝내면 순간 80%처럼 튀는 구간을 놓친다.
4. **외부 ping과 양방향 SYN을 같이 본다.** 서버→인터넷, 외부→서버를 나눠 보면 범위가 어디서 좁혀지는지 드러난다.
5. **첫 홉부터 손실이면 공유기 설정보다 NIC 링크 리셋부터.** 원격 접속이면 `systemd-run` 예약으로 건다.
6. **리셋 뒤에도 그대로면 케이블·포트 교체, 전원과 발열 확인.** 링크 속도 고정은 그다음이다.
7. **재발하면 3분 watchdog.** 임계값은 정상 링크에서 헛리셋이 안 날 선에서 잡는다.

## 도구

[/tools/](/tools/)에 **ping 손실률 · 링크 워치독 감지 확률 계산기**를 추가했다. 보낸 패킷 수와 받은 수로 손실률을 구하고, 워치독 창 크기(발)·리셋 임계 손실(%)·점검 주기(분)를 넣으면 아래를 보여 준다.

- 관측 손실률 `p` = (보낸 수 − 받은 수) / 보낸 수
- 리셋 조건: 창 `n`발 중 `⌈n × 임계값 / 100⌉`발 이상 손실
- 한 창이 걸릴 확률 `P(X ≥ k)`, `X ~ B(n, p)`
- 평균 감지 시간 = 점검 주기 ÷ 확률
- 하루(점검 횟수만큼의 창) 안에 한 번이라도 걸릴 확률

기본값(60발 중 49발, 창 8발, 임계 40%, 3분)이면 손실률 18.3%, 리셋 조건 8발 중 4발 이상, 한 창 감지 확률 4.22%, 평균 71분(23.7창) 뒤 리셋, 하루 안에 걸릴 확률 99.9% 이상이 나온다. 이날 첫 홈 ping 결과와 watchdog 설정을 그대로 넣은 값이다.

임계값을 40%로 두면 관측 손실률이 임계값의 절반(20%) 미만일 때 도구가 "거의 못 잡는다"고 알려 준다. 손실률 5%를 넣어 보면 하루 확률이 16%로 떨어지는 걸 볼 수 있다. 점검 창끼리는 독립이라고 가정한 값이라, 손실이 몰려 나오는 실제 링크에서는 감지가 조금 더 빠를 수 있다.
