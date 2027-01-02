---
layout: default
title: "도구"
permalink: /tools/
description: "RF·PCB·전자회로와 오디오 작업할 때 바로 써먹는 미니 계산기 모음."
---

<section class="tools-page">
  <div class="wrap">
    <header class="page-head">
      <h1 class="page-title">도구</h1>
      <p class="page-desc">RF·PCB·회로와 오디오 작업할 때 바로 두드려 보는 간단한 계산기 모음입니다. 서버 전송 없이 브라우저에서만 계산합니다.</p>
    </header>

    <div class="tool-block">
      <h2>50Ω 마이크로스트립 선폭 (FR-4 근사)</h2>
      <p class="tool-note">Hammerstad 근사식 기반. 2층 FR-4(εr ≈ 4.3~4.5) 1.6mm에서 50Ω은 보통 3mm 안팎으로 나옵니다.</p>
      <div class="tool-grid">
        <label>기판 두께 H (mm)<input id="ms-h" type="number" step="0.1" value="1.6"></label>
        <label>유전율 εr<input id="ms-er" type="number" step="0.1" value="4.4"></label>
        <label>동박 두께 T (mm)<input id="ms-t" type="number" step="0.005" value="0.035"></label>
        <label>목표 임피던스 Z0 (Ω)<input id="ms-z0" type="number" step="1" value="50"></label>
      </div>
      <p class="tool-out" id="ms-out">-</p>
    </div>

    <div class="tool-block">
      <h2>1/4파장 (λ/4) 안테나 · 패턴 길이</h2>
      <p class="tool-note">속도 계수(VF)를 조절해 공기 중(1.0) 또는 FR-4/PCB 위(보통 0.6~0.7) 길이를 봅니다.</p>
      <div class="tool-grid">
        <label>주파수 (MHz)<input id="wl-f" type="number" step="1" value="2400"></label>
        <label>속도 계수 VF<input id="wl-vf" type="number" step="0.01" value="0.66"></label>
      </div>
      <p class="tool-out" id="wl-out">-</p>
    </div>

    <div class="tool-block">
      <h2>RC 저역통과 필터 차단주파수</h2>
      <div class="tool-grid">
        <label>저항 R (Ω)<input id="rc-r" type="number" step="1" value="1000"></label>
        <label>커패시터 C (nF)<input id="rc-c" type="number" step="0.1" value="100"></label>
      </div>
      <p class="tool-out" id="rc-out">-</p>
    </div>

    <div class="tool-block">
      <h2>저항 분압 계산기</h2>
      <div class="tool-grid">
        <label>입력 전압 Vin (V)<input id="vd-vin" type="number" step="0.1" value="5.0"></label>
        <label>상단 R1 (Ω)<input id="vd-r1" type="number" step="1" value="10000"></label>
        <label>하단 R2 (Ω)<input id="vd-r2" type="number" step="1" value="10000"></label>
      </div>
      <p class="tool-out" id="vd-out">-</p>
    </div>

    <div class="tool-block">
      <h2>SMD 저항 코드 해석기 (3자리 / 4자리 / R)</h2>
      <div class="tool-grid">
        <label>표기 코드<input id="smd-code" type="text" value="472" placeholder="예: 472, 1002, 4R7"></label>
      </div>
      <p class="tool-out" id="smd-out">-</p>
    </div>

    <div class="tool-block">
      <h2>GPU 학습 시간 · 비용 계산기</h2>
      <p class="tool-note">남은 스텝 수와 실측 스텝 속도(s/step), 시간당 GPU 단가로 예상 완료 시간과 비용을 봅니다.</p>
      <div class="tool-grid">
        <label>남은 스텝 수<input id="gpu-steps" type="number" step="100" value="2000"></label>
        <label>속도 (s/step)<input id="gpu-sec" type="number" step="0.01" value="2.77"></label>
        <label>GPU 단가 ($/hr)<input id="gpu-rate" type="number" step="0.01" value="0.59"></label>
        <label>현재 잔액 ($)<input id="gpu-bal" type="number" step="0.01" value="1.71"></label>
      </div>
      <p class="tool-out" id="gpu-out">-</p>
    </div>

    <div class="tool-block">
      <h2>LLM 추론 대역폭 · 예상 tok/s 계산기</h2>
      <p class="tool-note">자기회귀 디코딩은 토큰 하나마다 가중치 전체를 메모리에서 다시 읽습니다. 모델 크기와 메모리 대역폭으로 이론 상한과 실효 예상 속도를 봅니다.</p>
      <div class="tool-grid">
        <label>모델 파라미터 (B, 십억 · 3.4억 = 0.34)<input id="llm-params" type="number" step="0.01" min="0" value="0.34"></label>
        <label>양자화<select id="llm-quant">
          <option value="2" selected>FP16 / BF16 (2 B)</option>
          <option value="1">INT8 (1 B)</option>
          <option value="0.55">Q4 (0.55 B)</option>
          <option value="4">FP32 (4 B)</option>
        </select></label>
        <label>메모리 대역폭 프리셋<select id="llm-preset"></select></label>
        <label>메모리 대역폭 (GB/s)<input id="llm-bw" type="number" step="1" min="0" value="624"></label>
        <label>실효 효율 (0~1)<input id="llm-eff" type="number" step="0.05" min="0.05" max="1" value="0.65"></label>
      </div>
      <p class="tool-out" id="llm-out">-</p>
      <p class="tool-note" id="llm-hint">-</p>
    </div>

    <div class="tool-block">
      <h2>BPM · 마디 시간 · 딜레이 · 음표 Hz 계산기</h2>
      <p class="tool-note">4/4 기준으로 한 박·한 마디·점8분·16분 시간을 계산하고, 12평균율(A4 = 440 Hz)로 음표 이름·MIDI 번호·주파수를 서로 바꿉니다.</p>
      <div class="tool-grid">
        <label>BPM<input id="bpm-tempo" type="number" step="1" min="1" value="120"></label>
        <label>음표<select id="bpm-note"></select></label>
        <label>MIDI 번호<input id="bpm-midi" type="number" step="1" min="0" max="127" value="69"></label>
      </div>
      <p class="tool-out" id="bpm-out">-</p>
      <p class="tool-out" id="bpm-note-out">-</p>
      <p class="tool-note" id="bpm-hint">-</p>
    </div>

    <div class="tool-block">
      <h2>dBm ↔ mW ↔ Vrms ↔ Vpp 변환기 (사인파 · 50Ω 기본)</h2>
      <p class="tool-note">값 하나를 고치면 나머지가 바로 바뀝니다. Vpp = 2√2·Vrms는 순수 사인파 가정이고, PWM·구형파·변조 신호는 Vrms를 직접 넣으세요. 스코프를 1 MΩ 입력으로 재면 50Ω 종단보다 Vpp가 2배(+6.02 dB) 크게 보입니다.</p>
      <div class="tool-grid">
        <label>부하 임피던스 R (Ω)<input id="rf-r" type="number" step="1" min="1" value="50"></label>
        <label>전력 dBm<input id="rf-dbm" type="number" step="0.1" value="0"></label>
        <label>전력 mW<input id="rf-mw" type="number" step="0.1" value="1"></label>
        <label>전압 Vrms (V)<input id="rf-vrms" type="number" step="0.01" value="0.22361"></label>
        <label>전압 Vpp (V)<input id="rf-vpp" type="number" step="0.01" value="0.63246"></label>
      </div>
      <p class="tool-out" id="rf-out">-</p>
      <p class="tool-note" id="rf-hint">-</p>
    </div>

    <div class="tool-block">
      <h2>PCB 트레이스 허용 전류 · 발열 계산기 (IPC-2221)</h2>
      <p class="tool-note">IPC-2221 경험식 <code>I = k·ΔT^0.44·A^0.725</code>(A는 mil²)으로 필요 단면적과 선폭을 구하고, 20°C + ΔT 저항률로 길이에 따른 전압강하·손실 전력을 함께 봅니다. 열 기준만 계산하므로 비아·넥다운·주변 발열 부품은 따로 확인하세요.</p>
      <div class="tool-grid">
        <label>층 위치<select id="ipc-layer">
          <option value="0.048" selected>외층 (k = 0.048)</option>
          <option value="0.024">내층 (k = 0.024)</option>
        </select></label>
        <label>동박 두께<select id="ipc-oz">
          <option value="17.5">0.5 oz (17.5 µm)</option>
          <option value="35" selected>1 oz (35 µm)</option>
          <option value="70">2 oz (70 µm)</option>
          <option value="0">직접 입력 (µm)</option>
        </select></label>
        <label>동박 두께 직접 입력 (µm)<input id="ipc-um" type="number" step="1" min="1" value="35"></label>
        <label>목표 전류 I (A)<input id="ipc-i" type="number" step="0.1" min="0" value="2"></label>
        <label>허용 온도 상승 ΔT (°C)<input id="ipc-dt" type="number" step="1" min="1" value="10"></label>
        <label>트레이스 길이 L (mm)<input id="ipc-l" type="number" step="1" min="0" value="50"></label>
      </div>
      <p class="tool-out" id="ipc-out">-</p>
      <p class="tool-note" id="ipc-hint">-</p>
    </div>

    <div class="tool-block">
      <h2>LED 직렬 저항 · 배터리 사용시간 계산기</h2>
      <p class="tool-note">R = (V_supply − N·V_f) / I_f로 직렬 저항을 구하고, E12/E24 표준값으로 올림한 실제 전류와 저항 소비전력(정격 50% 디레이팅), 예상 배터리 사용시간을 함께 봅니다. 여유 전압이 0.5V 미만이면 전류가 V_f·온도·전원 변동에 크게 흔들립니다.</p>
      <div class="tool-grid">
        <label>전원 전압 V_supply (V)<input id="led-vs" type="number" step="0.1" min="0" value="5.0"></label>
        <label>직렬 LED 개수 N<input id="led-n" type="number" step="1" min="1" value="1"></label>
        <label>LED 색상 프리셋<select id="led-color">
          <option value="2.0">적 (Vf 2.0 V)</option>
          <option value="2.1">황 (Vf 2.1 V)</option>
          <option value="2.8">녹 (Vf 2.8 V)</option>
          <option value="3.0" selected>청/백 (Vf 3.0 V)</option>
          <option value="0">직접 입력</option>
        </select></label>
        <label>LED 순방향 전압 V_f (V)<input id="led-vf" type="number" step="0.05" min="0" value="3.0"></label>
        <label>목표 전류 I_f (mA)<input id="led-if" type="number" step="0.5" min="0" value="5"></label>
        <label>배터리 용량 C (mAh)<input id="led-cap" type="number" step="50" min="0" value="1000"></label>
        <label>유효율 η (0.5~1.0)<input id="led-eta" type="number" step="0.05" min="0.05" max="1" value="0.8"></label>
        <label>추가 부하 전류 I_other (mA)<input id="led-other" type="number" step="1" min="0" value="0"></label>
      </div>
      <p class="tool-out" id="led-out">-</p>
      <p class="tool-note" id="led-hint">-</p>
    </div>

    <div class="tool-block">
      <h2>TCP BDP · 버퍼 · 처리량 상한 계산기</h2>
      <p class="tool-note">BDP = 대역폭 × RTT / 8로 한 RTT 동안 파이프에 있어야 할 양을 구하고, 2×BDP 기준 권장 <code>rmem_max</code>/<code>wmem_max</code>, Mathis 식 단일 TCP 상한(<code>MSS / (RTT·√p) × 1.22</code>), 리눅스 기본 212 KB 버퍼 기준 상한을 함께 봅니다. MSS 1460은 이더넷 MTU 1500에서 IPv4·TCP 헤더 40 B를 뺀 값이고, PPPoE·VPN(WireGuard/OpenVPN) 구간이면 MTU가 1500 아래로 내려가 1300~1380 B로 보는 게 보수적입니다.</p>
      <div class="tool-grid">
        <label>목표 대역폭 (Mbps)<input id="tcp-bw" type="number" step="0.1" min="0" value="10"></label>
        <label>왕복 지연 RTT (ms)<input id="tcp-rtt" type="number" step="1" min="0" value="100"></label>
        <label>패킷 로스율 (%, 0~30)<input id="tcp-loss" type="number" step="0.1" min="0" max="30" value="1"></label>
        <label>MSS (bytes)<input id="tcp-mss" type="number" step="10" min="64" value="1460"></label>
      </div>
      <p class="tool-out" id="tcp-out">-</p>
      <p class="tool-note" id="tcp-hint">-</p>
    </div>

    <div class="tool-block">
      <h2>복소 극점 공진기 (LRU / ResState) 반감기 · 위상 계산기</h2>
      <p class="tool-note">상태 갱신 <code>h_t = r·e^(iω)·h_(t−1) + B·x_t</code>에서 극점 하나가 1토큰마다 진폭을 얼마나 줄이고(<code>r</code>) 위상을 얼마나 돌리는지(<code>ω</code>) 봅니다. 반감기는 진폭이 절반(0.5)이 될 때까지의 토큰 수이고, 1% 소멸은 진폭이 0.01 아래로 내려가는 토큰 수(<code>−ln(100)/ln r</code>)입니다. 극점 하나만 보는 계산이며 입력 의존 회전(<code>Δθ</code>)이나 여러 극점의 합은 들어 있지 않습니다.</p>
      <div class="tool-grid">
        <label>극점 반지름 r (0.01 ~ 0.9999)<input id="pole-r" type="number" step="0.001" min="0.01" max="0.9999" value="0.98"></label>
        <label>각주파수 ω (rad/token, 0 ~ π)<input id="pole-w" type="number" step="0.01" min="0" max="3.1416" value="0.5"></label>
        <label>토큰 길이 L<input id="pole-l" type="number" step="1" min="1" value="64"></label>
      </div>
      <p class="tool-out" id="pole-out">-</p>
      <p class="tool-note" id="pole-hint">-</p>
      <svg class="pole-svg" viewBox="0 0 220 200" role="img" aria-label="단위원 |z| = 1 위 현재 극점 z = r·e^(iω) 위치">
        <line x1="10" y1="100" x2="210" y2="100" stroke="currentColor" stroke-width="1" opacity=".35"></line>
        <line x1="110" y1="8" x2="110" y2="192" stroke="currentColor" stroke-width="1" opacity=".35"></line>
        <circle cx="110" cy="100" r="84" fill="none" stroke="currentColor" stroke-width="1" opacity=".6"></circle>
        <circle id="pole-ref" cx="110" cy="100" r="2.5" fill="currentColor" opacity=".35"></circle>
        <line id="pole-line" x1="110" y1="100" x2="110" y2="100" stroke="currentColor" stroke-width="1.5" opacity=".8"></line>
        <circle id="pole-dot" cx="110" cy="100" r="4" fill="currentColor"></circle>
        <text x="8" y="14" font-size="10" fill="currentColor" opacity=".55">|z| = 1</text>
        <text x="115" y="22" font-size="10" fill="currentColor" opacity=".55">Im</text>
        <text x="194" y="114" font-size="10" fill="currentColor" opacity=".55">Re</text>
        <text x="110" y="196" font-size="10" fill="currentColor" opacity=".55" text-anchor="middle">z = r·e^(iω)</text>
      </svg>
    </div>

    <div class="tool-block">
      <h2>ping 손실률 · 링크 워치독 감지 확률 계산기</h2>
      <p class="tool-note">ping 결과의 보낸 수와 받은 수로 손실률 <code>p</code>를 구하고, "창 <code>n</code>발 중 손실이 임계값 이상이면 링크를 리셋한다"는 워치독이 이 손실률에서 한 번의 점검에 걸릴 확률을 계산합니다. 걸리는 조건은 <code>⌈n × 임계값 / 100⌉</code>발 이상 손실이고, 확률은 이항분포 <code>X ~ B(n, p)</code>의 <code>P(X ≥ k)</code>입니다. 점검 창은 서로 독립이라고 보고 쿨다운은 넣지 않았습니다. 평균 감지 시간은 <code>점검 주기 ÷ 확률</code>입니다.</p>
      <div class="tool-grid">
        <label>보낸 패킷 수<input id="wd-sent" type="number" step="1" min="1" value="60"></label>
        <label>받은 패킷 수<input id="wd-recv" type="number" step="1" min="0" value="49"></label>
        <label>워치독 창 크기 (발)<input id="wd-win" type="number" step="1" min="1" max="1000" value="8"></label>
        <label>리셋 임계 손실 (%)<input id="wd-th" type="number" step="1" min="1" max="100" value="40"></label>
        <label>점검 주기 (분)<input id="wd-every" type="number" step="0.5" min="0.1" value="3"></label>
      </div>
      <p class="tool-out" id="wd-out">-</p>
      <p class="tool-note" id="wd-hint">-</p>
    </div>
  </div>
</section>

<style>
.tools-page .page-head { margin-bottom: 2rem; }
.tools-page .page-title { font-size: 1.5rem; font-weight: 700; margin: 0 0 .4rem; }
.tools-page .page-desc { margin: 0; opacity: .7; font-size: .95rem; }
.tool-block { padding: 1.25rem 0; border-top: 1px solid currentColor; border-color: rgba(128,128,128,.25); }
.tool-block h2 { font-size: 1.05rem; font-weight: 600; margin: 0 0 .35rem; }
.tool-note { font-size: .85rem; opacity: .65; margin: 0 0 .85rem; }
.tool-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: .75rem; margin-bottom: .75rem; }
.tool-grid label { display: flex; flex-direction: column; gap: .3rem; font-size: .85rem; opacity: .85; }
.tool-grid input, .tool-grid select { padding: .45rem .55rem; font-size: .95rem; border: 1px solid rgba(128,128,128,.35); border-radius: 4px; background: transparent; color: inherit; font-family: inherit; }
.tool-out { margin: .25rem 0 0; font-size: .95rem; font-weight: 600; font-variant-numeric: tabular-nums; }
.tools-page .pole-svg { display: block; width: 220px; max-width: 100%; height: auto; margin: .5rem 0 .25rem; }
</style>

<script>
(function () {
  function fmtOhm(v) {
    if (!isFinite(v) || v < 0) return "-";
    if (v >= 1e6) return (v / 1e6).toFixed(2).replace(/\.00$/, "") + " MΩ";
    if (v >= 1e3) return (v / 1e3).toFixed(2).replace(/\.00$/, "") + " kΩ";
    return v.toFixed(2).replace(/\.00$/, "") + " Ω";
  }

  function calcMS() {
    var H = parseFloat(document.getElementById("ms-h").value);
    var er = parseFloat(document.getElementById("ms-er").value);
    var T = parseFloat(document.getElementById("ms-t").value);
    var Z0 = parseFloat(document.getElementById("ms-z0").value);
    var out = document.getElementById("ms-out");
    if (!(H > 0 && er > 1 && Z0 > 0 && T >= 0)) { out.textContent = "-"; return; }
    var A = (Z0 / 60) * Math.sqrt((er + 1) / 2) + ((er - 1) / (er + 1)) * (0.23 + 0.11 / er);
    var B = (377 * Math.PI) / (2 * Z0 * Math.sqrt(er));
    var wh_narrow = (8 * Math.exp(A)) / (Math.exp(2 * A) - 2);
    var wh;
    if (wh_narrow < 2) {
      wh = wh_narrow;
    } else {
      wh = (2 / Math.PI) * (B - 1 - Math.log(2 * B - 1) + ((er - 1) / (2 * er)) * (Math.log(B - 1) + 0.39 - 0.61 / er));
    }
    var W = wh * H;
    if (T > 0) {
      W = Math.max(0.01, W - (T / Math.PI) * (1 + Math.log((2 * H) / T)) * 0.5);
    }
    var eeff = (er + 1) / 2 + ((er - 1) / 2) / Math.sqrt(1 + 12 / wh);
    out.textContent = "권장 선폭 W ≈ " + W.toFixed(2) + " mm  (εeff ≈ " + eeff.toFixed(2) + ")";
  }

  function calcWL() {
    var f = parseFloat(document.getElementById("wl-f").value);
    var vf = parseFloat(document.getElementById("wl-vf").value);
    var out = document.getElementById("wl-out");
    if (!(f > 0 && vf > 0)) { out.textContent = "-"; return; }
    var lamMm = (299.792458 / f) * vf * 1000;
    out.textContent = "λ/4 ≈ " + (lamMm / 4).toFixed(2) + " mm  (λ/2 ≈ " + (lamMm / 2).toFixed(2) + " mm, λ ≈ " + lamMm.toFixed(2) + " mm)";
  }

  function calcRC() {
    var R = parseFloat(document.getElementById("rc-r").value);
    var Cnf = parseFloat(document.getElementById("rc-c").value);
    var out = document.getElementById("rc-out");
    if (!(R > 0 && Cnf > 0)) { out.textContent = "-"; return; }
    var C = Cnf * 1e-9;
    var fc = 1 / (2 * Math.PI * R * C);
    var tauUs = R * C * 1e6;
    var fcText = fc >= 1e6 ? (fc / 1e6).toFixed(2) + " MHz" : fc >= 1e3 ? (fc / 1e3).toFixed(2) + " kHz" : fc.toFixed(2) + " Hz";
    out.textContent = "차단주파수 fc ≈ " + fcText + "  (시정수 τ = " + tauUs.toFixed(2) + " µs)";
  }

  function calcVD() {
    var Vin = parseFloat(document.getElementById("vd-vin").value);
    var R1 = parseFloat(document.getElementById("vd-r1").value);
    var R2 = parseFloat(document.getElementById("vd-r2").value);
    var out = document.getElementById("vd-out");
    if (!isFinite(Vin) || !(R1 >= 0 && R2 > 0)) { out.textContent = "-"; return; }
    var Vout = Vin * (R2 / (R1 + R2));
    var I_mA = (Vin / (R1 + R2)) * 1000;
    out.textContent = "출력 Vout = " + Vout.toFixed(3) + " V  (전류 ≈ " + I_mA.toFixed(3) + " mA)";
  }

  function calcSMD() {
    var raw = document.getElementById("smd-code").value.trim().toUpperCase();
    var out = document.getElementById("smd-out");
    if (!raw) { out.textContent = "-"; return; }
    var val = NaN;
    if (/^\d*R\d+$/.test(raw) || /^\d+R\d*$/.test(raw)) {
      val = parseFloat(raw.replace("R", "."));
    } else if (/^\d{3}$/.test(raw)) {
      val = parseInt(raw.slice(0, 2), 10) * Math.pow(10, parseInt(raw[2], 10));
    } else if (/^\d{4}$/.test(raw)) {
      val = parseInt(raw.slice(0, 3), 10) * Math.pow(10, parseInt(raw[3], 10));
    }
    out.textContent = isNaN(val) ? "인식 불가 (예: 472, 1002, 4R7, R10)" : fmtOhm(val);
  }

  ["ms-h","ms-er","ms-t","ms-z0"].forEach(function (id) { document.getElementById(id).addEventListener("input", calcMS); });
  ["wl-f","wl-vf"].forEach(function (id) { document.getElementById(id).addEventListener("input", calcWL); });
  ["rc-r","rc-c"].forEach(function (id) { document.getElementById(id).addEventListener("input", calcRC); });
  ["vd-vin","vd-r1","vd-r2"].forEach(function (id) { document.getElementById(id).addEventListener("input", calcVD); });
  document.getElementById("smd-code").addEventListener("input", calcSMD);

  function calcGPU() {
    var steps = parseFloat(document.getElementById("gpu-steps").value);
    var sec = parseFloat(document.getElementById("gpu-sec").value);
    var rate = parseFloat(document.getElementById("gpu-rate").value);
    var bal = parseFloat(document.getElementById("gpu-bal").value);
    var out = document.getElementById("gpu-out");
    if (!(steps >= 0 && sec > 0 && rate >= 0)) { out.textContent = "-"; return; }
    var totalSec = steps * sec;
    var hours = totalSec / 3600;
    var cost = hours * rate;
    var hh = Math.floor(totalSec / 3600);
    var mm = Math.round((totalSec % 3600) / 60);
    var diff = isFinite(bal) ? bal - cost : null;
    var tail = "";
    if (diff !== null) {
      tail = diff >= 0 ? "  (잔액 여유 $" + diff.toFixed(2) + ")" : "  (부족 $" + Math.abs(diff).toFixed(2) + ")";
    }
    out.textContent = "예상 " + hh + "시간 " + mm + "분  ·  비용 $" + cost.toFixed(2) + tail;
  }
  ["gpu-steps","gpu-sec","gpu-rate","gpu-bal"].forEach(function (id) { document.getElementById(id).addEventListener("input", calcGPU); });

  var LLM_PRESETS = [
    ["RX 7800 XT (624)", 624],
    ["RTX 4090 (1008)", 1008],
    ["RTX 5090 (1792)", 1792],
    ["RTX 3060 (360)", 360],
    ["Apple M2 / M3 (100)", 100],
    ["Apple M4 (120)", 120],
    ["Apple M2 Pro (200)", 200],
    ["Apple M2 Max (400)", 400],
    ["직접 입력", 0]
  ];
  var llmPreset = document.getElementById("llm-preset");
  LLM_PRESETS.forEach(function (p, i) {
    var opt = document.createElement("option");
    opt.value = String(p[1]);
    opt.textContent = p[0];
    if (i === 0) opt.selected = true;
    llmPreset.appendChild(opt);
  });

  function fmtK(v, d) {
    return v.toLocaleString("ko-KR", { minimumFractionDigits: d, maximumFractionDigits: d });
  }

  function calcLLM() {
    var P = parseFloat(document.getElementById("llm-params").value);
    var Bpp = parseFloat(document.getElementById("llm-quant").value);
    var bw = parseFloat(document.getElementById("llm-bw").value);
    var eff = parseFloat(document.getElementById("llm-eff").value);
    var out = document.getElementById("llm-out");
    var hint = document.getElementById("llm-hint");
    if (!(P > 0 && Bpp > 0 && bw > 0 && eff > 0)) { out.textContent = "-"; hint.textContent = "-"; return; }
    if (eff > 1) eff = 1;
    var bytes = P * 1e9 * Bpp;
    var gb = bytes / 1e9;
    var mib = bytes / (1024 * 1024);
    var ceil = bw / gb;
    var real = ceil * eff;
    function tps(v) { return v >= 100 ? fmtK(v, 0) : fmtK(v, 1); }
    out.textContent = "가중치 ≈ " + fmtK(gb, gb >= 10 ? 1 : 2) + " GB (" + fmtK(mib, 0) + " MiB)  ·  이론 상한 " + tps(ceil) + " tok/s  ·  실효 ≈ " + tps(real) + " tok/s";
    hint.textContent = "토큰 1개마다 " + fmtK(gb, gb >= 10 ? 1 : 2) + " GB를 읽는다고 가정한 값입니다. KV·SSM 캐시 읽기, 커널 오버헤드, prefill 비용은 빠져 있어 실제 측정은 보통 이보다 낮습니다.";
  }

  llmPreset.addEventListener("change", function () {
    var v = parseFloat(llmPreset.value);
    if (v > 0) {
      document.getElementById("llm-bw").value = v;
      calcLLM();
    }
  });
  document.getElementById("llm-bw").addEventListener("input", function () {
    var v = parseFloat(this.value);
    var match = null;
    for (var i = 0; i < LLM_PRESETS.length; i++) {
      if (LLM_PRESETS[i][1] > 0 && LLM_PRESETS[i][1] === v) { match = LLM_PRESETS[i]; break; }
    }
    llmPreset.value = match ? String(match[1]) : "0";
    calcLLM();
  });
  ["llm-params","llm-eff"].forEach(function (id) { document.getElementById(id).addEventListener("input", calcLLM); });
  document.getElementById("llm-quant").addEventListener("change", calcLLM);

  calcMS(); calcWL(); calcRC(); calcVD(); calcSMD(); calcGPU(); calcLLM();

  var NOTE_NAMES = ["C","C#","D","D#","E","F","F#","G","G#","A","A#","B"];
  function midiName(m) { return NOTE_NAMES[((m % 12) + 12) % 12] + (Math.floor(m / 12) - 1); }
  function midiHz(m) { return 440 * Math.pow(2, (m - 69) / 12); }
  var bpmNote = document.getElementById("bpm-note");
  for (var nm = 0; nm <= 127; nm++) {
    var noteOpt = document.createElement("option");
    noteOpt.value = String(nm);
    noteOpt.textContent = midiName(nm);
    bpmNote.appendChild(noteOpt);
  }
  bpmNote.value = "69";
  function fmtMs(v) {
    return v.toLocaleString("ko-KR", { minimumFractionDigits: 1, maximumFractionDigits: 1 });
  }
  function calcBPM() {
    var bpm = parseFloat(document.getElementById("bpm-tempo").value);
    var out = document.getElementById("bpm-out");
    var hint = document.getElementById("bpm-hint");
    if (!(bpm > 0 && isFinite(bpm))) { out.textContent = "-"; hint.textContent = "-"; return; }
    var beat = 60000 / bpm;
    var bar = beat * 4;
    out.textContent = "1박 " + fmtMs(beat) + " ms · 1마디(4/4) " + fmtMs(bar) + " ms (" + (bar / 1000).toFixed(3) + " s) · 점8분 딜레이 " + fmtMs(beat * 0.75) + " ms · 16분 " + fmtMs(beat * 0.25) + " ms";
    hint.textContent = "8분 " + fmtMs(beat * 0.5) + " ms · 8분 셋잇단 " + fmtMs(beat / 3) + " ms · 1박 주파수 " + (bpm / 60).toFixed(2) + " Hz. 점8분은 한 박의 3/4, 16분은 1/4입니다.";
  }
  function calcNote() {
    var midi = parseInt(document.getElementById("bpm-midi").value, 10);
    var out = document.getElementById("bpm-note-out");
    if (!(midi >= 0 && midi <= 127)) { out.textContent = "-"; return; }
    out.textContent = "음표 " + midiName(midi) + " · MIDI " + midi + " · " + midiHz(midi).toLocaleString("ko-KR", { minimumFractionDigits: 2, maximumFractionDigits: 2 }) + " Hz";
  }
  bpmNote.addEventListener("change", function () {
    document.getElementById("bpm-midi").value = bpmNote.value;
    calcNote();
  });
  document.getElementById("bpm-midi").addEventListener("input", function () {
    var midi = parseInt(this.value, 10);
    if (midi >= 0 && midi <= 127) bpmNote.value = String(midi);
    calcNote();
  });
  document.getElementById("bpm-tempo").addEventListener("input", calcBPM);
  calcBPM(); calcNote();

  var RF_FIELDS = ["rf-dbm", "rf-mw", "rf-vrms", "rf-vpp"];
  function rfSig(v, n) {
    if (!isFinite(v)) return "";
    if (v === 0) return "0";
    var a = Math.abs(v);
    if (a >= 1e-4 && a < 1e6) {
      var s = v.toPrecision(n);
      if (s.indexOf(".") >= 0) s = s.replace(/0+$/, "").replace(/\.$/, "");
      return s;
    }
    return v.toExponential(n - 1);
  }
  function rfVolt(v) {
    if (!(v > 0) || !isFinite(v)) return "-";
    if (v >= 0.99995) return v.toFixed(3) + " V";
    if (v >= 0.99995e-3) return (v * 1e3).toFixed(3) + " mV";
    return (v * 1e6).toFixed(2) + " µV";
  }
  function rfCurr(ma) {
    if (!(ma > 0) || !isFinite(ma)) return "-";
    if (ma >= 1) return ma.toFixed(2) + " mA";
    if (ma >= 1e-3) return (ma * 1e3).toFixed(1) + " µA";
    return (ma * 1e6).toFixed(1) + " nA";
  }
  function rfInvalid() {
    document.getElementById("rf-out").textContent = "-";
    document.getElementById("rf-hint").textContent = "-";
  }
  function rfCalc(source) {
    var R = parseFloat(document.getElementById("rf-r").value);
    if (!(R > 0 && isFinite(R))) { rfInvalid(); return; }
    var dbm;
    if (source === "rf-r") {
      dbm = parseFloat(document.getElementById("rf-dbm").value);
      if (!isFinite(dbm)) { rfInvalid(); return; }
    } else {
      var x = parseFloat(document.getElementById(source).value);
      if (!isFinite(x)) { rfInvalid(); return; }
      if (source === "rf-dbm") {
        dbm = x;
      } else {
        if (!(x > 0)) { rfInvalid(); return; }
        if (source === "rf-mw") dbm = 10 * Math.log10(x);
        else if (source === "rf-vrms") dbm = 10 * Math.log10((x * x / R) * 1000);
        else dbm = 10 * Math.log10((x / (2 * Math.SQRT2) * (x / (2 * Math.SQRT2)) / R) * 1000);
      }
    }
    var w = Math.pow(10, dbm / 10) / 1000;
    if (!(w > 0 && isFinite(w))) { rfInvalid(); return; }
    var vrms = Math.sqrt(w * R);
    var vpp = 2 * Math.SQRT2 * vrms;
    var vals = {
      "rf-dbm": rfSig(dbm, 5),
      "rf-mw": rfSig(w * 1000, 5),
      "rf-vrms": rfSig(vrms, 5),
      "rf-vpp": rfSig(vpp, 5)
    };
    RF_FIELDS.forEach(function (id) {
      if (id !== source) document.getElementById(id).value = vals[id];
    });
    var dbv = 20 * Math.log10(vrms);
    var dbu = dbv + 120;
    var vpeak = Math.SQRT2 * vrms;
    var irmsMa = (vrms / R) * 1000;
    document.getElementById("rf-out").textContent =
      "dBV " + dbv.toFixed(2) + " dBV · dBµV " + dbu.toFixed(2) + " dBµV · Vpeak " + rfVolt(vpeak) + " · 부하 전류 " + rfCurr(irmsMa) + " RMS";
    var offDbv = 30 - 10 * Math.log10(R);
    var offDbu = 90 + 10 * Math.log10(R);
    document.getElementById("rf-hint").textContent =
      "이 임피던스(" + rfSig(R, 4) + " Ω)에서 dBm = dBV + " + offDbv.toFixed(2) + " · dBµV = dBm + " + offDbu.toFixed(2) + " (50Ω이면 +13.01 · +106.99).";
  }
  RF_FIELDS.forEach(function (id) {
    document.getElementById(id).addEventListener("input", function () { rfCalc(id); });
  });
  document.getElementById("rf-r").addEventListener("input", function () { rfCalc("rf-r"); });
  rfCalc("rf-dbm");

  var ipcOz = document.getElementById("ipc-oz");
  var ipcUm = document.getElementById("ipc-um");
  function ipcNum(v, d) {
    return v.toLocaleString("ko-KR", { minimumFractionDigits: d, maximumFractionDigits: d });
  }
  function calcIPC() {
    var k = parseFloat(document.getElementById("ipc-layer").value);
    var I = parseFloat(document.getElementById("ipc-i").value);
    var dt = parseFloat(document.getElementById("ipc-dt").value);
    var um = parseFloat(ipcUm.value);
    var L = parseFloat(document.getElementById("ipc-l").value);
    var out = document.getElementById("ipc-out");
    var hint = document.getElementById("ipc-hint");
    if (!(k > 0 && I > 0 && dt > 0 && um > 0 && L >= 0 && isFinite(L))) {
      out.textContent = "-"; hint.textContent = "-"; return;
    }
    var areaMil2 = Math.pow(I / (k * Math.pow(dt, 0.44)), 1 / 0.725);
    var tMil = um / 25.4;
    var wMil = areaMil2 / tMil;
    var wMm = wMil * 0.0254;
    var areaMm2 = areaMil2 * 0.00064516;
    var rho = 1.724e-8 * (1 + 0.00393 * dt);
    var R = rho * (L / 1000) / (areaMm2 * 1e-6);
    var rMohm = R * 1000;
    var vDropMv = I * R * 1000;
    var pMw = I * I * R * 1000;
    var tempC = 20 + dt;
    out.textContent =
      "필요 단면적 " + ipcNum(areaMil2, areaMil2 >= 100 ? 0 : 1) + " mil² (" + areaMm2.toFixed(areaMm2 >= 1 ? 2 : 3) + " mm²)" +
      "  ·  권장 선폭 " + wMm.toFixed(2) + " mm (" + wMil.toFixed(1) + " mil)" +
      "  ·  저항 " + ipcNum(rMohm, rMohm >= 100 ? 0 : 1) + " mΩ (" + tempC + " °C)" +
      "  ·  전압강하 " + ipcNum(vDropMv, vDropMv >= 100 ? 0 : 1) + " mV" +
      "  ·  손실 " + ipcNum(pMw, pMw >= 100 ? 0 : 1) + " mW";
    var warns = [];
    if (vDropMv >= 250) warns.push("전압강하 " + Math.round(vDropMv) + " mV — 길이를 줄이거나 선폭·동박을 늘리세요");
    if (wMm > 5) warns.push("권장 선폭이 5 mm를 넘음 — 외층이나 구리 평면을 고려하세요");
    if (wMm < 0.15) warns.push("권장 선폭 0.15 mm 미만 — 제조 최소 선폭과 넥다운 구간을 확인하세요");
    if (dt > 50) warns.push("ΔT " + dt + " °C는 일반적인 설계 범위 밖입니다");
    hint.textContent = warns.length ? "주의: " + warns.join(" · ") : "열 기준으로는 이 폭이면 됩니다. 비아·넥다운·주변 발열 부품은 따로 확인하세요.";
  }
  ipcOz.addEventListener("change", function () {
    var v = parseFloat(ipcOz.value);
    if (v > 0) ipcUm.value = v;
    calcIPC();
  });
  ipcUm.addEventListener("input", function () {
    var v = parseFloat(ipcUm.value);
    var match = "0";
    if (v === 17.5) match = "17.5";
    else if (v === 35) match = "35";
    else if (v === 70) match = "70";
    ipcOz.value = match;
    calcIPC();
  });
  ["ipc-layer", "ipc-i", "ipc-dt", "ipc-l"].forEach(function (id) {
    document.getElementById(id).addEventListener("input", calcIPC);
  });
  document.getElementById("ipc-layer").addEventListener("change", calcIPC);
  calcIPC();

  var ledColor = document.getElementById("led-color");
  var ledVf = document.getElementById("led-vf");
  var E12_BASE = [1.0, 1.2, 1.5, 1.8, 2.2, 2.7, 3.3, 3.9, 4.7, 5.6, 6.8, 8.2];
  var E24_BASE = [1.0, 1.1, 1.2, 1.3, 1.5, 1.6, 1.8, 2.0, 2.2, 2.4, 2.7, 3.0, 3.3, 3.6, 3.9, 4.3, 4.7, 5.1, 5.6, 6.2, 6.8, 7.5, 8.2, 9.1];
  function ledRound(v) { return Math.round(v * 1e6) / 1e6; }
  function ledBuild(base) {
    var arr = [];
    for (var d = 0; d <= 7; d++) {
      for (var i = 0; i < base.length; i++) arr.push(ledRound(base[i] * Math.pow(10, d)));
    }
    return arr;
  }
  var E12_VALS = ledBuild(E12_BASE);
  var E24_VALS = ledBuild(E24_BASE);
  function ledSeriesUp(R, series) {
    for (var i = 0; i < series.length; i++) {
      if (series[i] >= R * (1 - 1e-9)) return series[i];
    }
    return null;
  }
  function ledNum(v, d) {
    return v.toLocaleString("ko-KR", { minimumFractionDigits: d, maximumFractionDigits: d });
  }
  function ledOhm(v) {
    if (!isFinite(v) || !(v > 0)) return "-";
    if (v >= 1e6) return (v / 1e6).toFixed(2).replace(/\.?0+$/, "") + " MΩ";
    if (v >= 1e3) return (v / 1e3).toFixed(2).replace(/\.?0+$/, "") + " kΩ";
    return (Math.round(v * 100) / 100).toString() + " Ω";
  }
  function ledRating(P) {
    var need = P * 2;
    if (need <= 125) return { label: "1/8W", limit: 125 };
    if (need <= 250) return { label: "1/4W", limit: 250 };
    if (need <= 500) return { label: "1/2W", limit: 500 };
    if (need <= 1000) return { label: "1W", limit: 1000 };
    return { label: "1W 초과", limit: 0 };
  }
  function ledDur(h) {
    if (!isFinite(h) || !(h > 0)) return "-";
    if (h >= 24) return ledNum(h, 1) + "시간 (" + ledNum(h / 24, 1) + "일)";
    if (h >= 1) return ledNum(h, 1) + "시간";
    return Math.round(h * 60) + "분";
  }
  function calcLED() {
    var Vs = parseFloat(document.getElementById("led-vs").value);
    var N = parseInt(document.getElementById("led-n").value, 10);
    var Vf = parseFloat(ledVf.value);
    var If = parseFloat(document.getElementById("led-if").value);
    var C = parseFloat(document.getElementById("led-cap").value);
    var eta = parseFloat(document.getElementById("led-eta").value);
    var Iother = parseFloat(document.getElementById("led-other").value);
    var out = document.getElementById("led-out");
    var hint = document.getElementById("led-hint");
    if (!(isFinite(Vs) && Vs > 0 && N >= 1 && isFinite(Vf) && Vf > 0 && isFinite(If) && If > 0)) {
      out.textContent = "-"; hint.textContent = "-"; return;
    }
    if (!isFinite(Iother) || Iother < 0) Iother = 0;
    if (!isFinite(eta)) eta = 0.8;
    if (eta > 1) eta = 1;
    if (eta < 0.05) eta = 0.05;
    var hasCap = isFinite(C) && C > 0;
    var head = Vs - N * Vf;
    if (head <= 1e-9) {
      out.textContent = "전원 전압 부족: V_supply " + Vs + " V ≤ N × V_f = " + N + " × " + Vf + " = " + ledNum(N * Vf, 2) + " V — LED에 전류가 흐르지 않습니다.";
      if (hasCap && Iother > 0) {
        hint.textContent = "LED 계산 불가. 추가 부하 " + Iother + " mA만 볼 때 예상 사용시간 " + ledDur((C * eta) / Iother) + " (η " + eta + ").";
      } else {
        hint.textContent = "V_supply를 N × V_f보다 크게 올리거나 직렬 LED 개수를 줄이세요.";
      }
      return;
    }
    var Rth = head / (If / 1000);
    var r12 = ledSeriesUp(Rth, E12_VALS);
    var r24 = ledSeriesUp(Rth, E24_VALS);
    if (r12 === null || r24 === null) {
      out.textContent = "저항값이 표준 범위(91 MΩ)를 넘습니다"; hint.textContent = "-"; return;
    }
    var i12 = head / r12 * 1000;
    var i24 = head / r24 * 1000;
    var p12 = i12 * i12 / 1000 * r12;
    var p24 = i24 * i24 / 1000 * r24;
    var rt12 = ledRating(p12);
    var rt24 = ledRating(p24);
    out.textContent =
      "이론 R " + ledOhm(Rth) +
      "  ·  E12 " + ledOhm(r12) + " → " + ledNum(i12, 2) + " mA (P " + ledNum(p12, 1) + " mW, " + rt12.label + ")" +
      "  ·  E24 " + ledOhm(r24) + " → " + ledNum(i24, 2) + " mA (P " + ledNum(p24, 1) + " mW, " + rt24.label + ")";
    var parts = [];
    if (hasCap) {
      var itot = i12 + Iother;
      parts.push("E12 기준 배터리: (" + ledNum(C, 0) + " mAh × " + eta + ") ÷ (" + ledNum(i12, 2) + " + " + ledNum(Iother, 1) + ") mA ≈ " + ledDur((C * eta) / itot));
    }
    var warns = [];
    if (head < 0.5) warns.push("여유 전압 " + head.toFixed(2) + " V로 작아 V_f·온도·전원 변동에 전류가 크게 흔들립니다");
    if (rt12.limit === 0) warns.push("저항 소비전력 " + ledNum(p12, 0) + " mW — 1W 초과, 저항을 병렬·직렬로 나누세요");
    else if (p12 * 2 > rt12.limit * 0.8) warns.push("E12 소비전력이 " + rt12.label + " 50% 디레이팅 한계의 80%를 넘음 — 한 단계 위 정격 권장");
    if (Rth < 10) warns.push("저항이 " + ledOhm(Rth) + "로 작아 배선·접촉저항과 전원 변동에도 전류가 크게 바뀝니다");
    if (warns.length) hint.textContent = (parts.length ? parts.join(" · ") + "  ·  " : "") + "주의: " + warns.join(" · ");
    else hint.textContent = parts.length ? parts.join(" · ") : "배터리 용량을 넣으면 예상 사용시간을 계산합니다.";
  }
  ledColor.addEventListener("change", function () {
    var v = parseFloat(ledColor.value);
    if (v > 0) {
      ledVf.value = v.toFixed(1);
      calcLED();
    }
  });
  ledVf.addEventListener("input", function () {
    var v = parseFloat(ledVf.value);
    var match = "0";
    if (v === 2.0) match = "2.0";
    else if (v === 2.1) match = "2.1";
    else if (v === 2.8) match = "2.8";
    else if (v === 3.0) match = "3.0";
    ledColor.value = match;
    calcLED();
  });
  ["led-vs", "led-n", "led-if", "led-cap", "led-eta", "led-other"].forEach(function (id) {
    document.getElementById(id).addEventListener("input", calcLED);
  });
  calcLED();

  function tcpCore(bwMbps, rttMs, lossPct, mss) {
    var rttS = rttMs / 1000;
    var bdpBytes = bwMbps * 1e6 * rttS / 8;
    var bufRaw = Math.max(2 * bdpBytes, 262144);
    var bufBytes = Math.ceil(bufRaw / 4096) * 4096;
    var p = lossPct / 100;
    var mathisMbps = p > 0 ? (mss / rttS) * 1.22 / Math.sqrt(p) * 8 / 1e6 : null;
    var bufCapMbps = 212992 / rttS * 8 / 1e6;
    var singleCapMbps = mathisMbps === null ? bufCapMbps : Math.min(mathisMbps, bufCapMbps);
    return { bdpBytes: bdpBytes, bufBytes: bufBytes, mathisMbps: mathisMbps, bufCapMbps: bufCapMbps, singleCapMbps: singleCapMbps };
  }
  function tcpNum(v, d) {
    return v.toLocaleString("ko-KR", { minimumFractionDigits: d, maximumFractionDigits: d });
  }
  function tcpBytes(v) {
    if (v >= 1048576) return tcpNum(v / 1048576, 1) + " MiB";
    if (v >= 1024) return tcpNum(v / 1024, 1) + " KiB";
    return tcpNum(v, 0) + " B";
  }
  function tcpMbps(v) {
    if (v >= 100) return tcpNum(v, v >= 1000 ? 0 : 1) + " Mbps";
    if (v >= 1) return tcpNum(v, 2) + " Mbps";
    if (v >= 0.001) return tcpNum(v, 3) + " Mbps";
    return tcpNum(v * 1000, 1) + " kbps";
  }
  function calcTCP() {
    var bw = parseFloat(document.getElementById("tcp-bw").value);
    var rtt = parseFloat(document.getElementById("tcp-rtt").value);
    var loss = parseFloat(document.getElementById("tcp-loss").value);
    var mss = parseFloat(document.getElementById("tcp-mss").value);
    var out = document.getElementById("tcp-out");
    var hint = document.getElementById("tcp-hint");
    if (!(isFinite(bw) && bw > 0 && isFinite(rtt) && rtt > 0 && isFinite(loss) && loss >= 0 && loss <= 100 && isFinite(mss) && mss >= 64)) {
      out.textContent = "-"; hint.textContent = "-"; return;
    }
    var r = tcpCore(bw, rtt, loss, mss);
    var bwText = bw.toLocaleString("ko-KR", { maximumFractionDigits: 2 });
    var mathisText = r.mathisMbps === null ? "무제한 (로스 0% — 링크·버퍼가 상한)" : tcpMbps(r.mathisMbps);
    out.textContent =
      "BDP " + tcpNum(Math.round(r.bdpBytes), 0) + " B (" + tcpBytes(r.bdpBytes) + ")" +
      "  ·  권장 버퍼 " + tcpBytes(r.bufBytes) + " (" + tcpNum(r.bufBytes, 0) + " B)" +
      "  ·  Mathis 상한 " + mathisText +
      "  ·  기본 212 KB 버퍼 기준 상한 " + tcpMbps(r.bufCapMbps) +
      "  ·  단일 TCP 실효 상한 " + tcpMbps(r.singleCapMbps);
    var notes = ["sysctl: net.core.rmem_max=" + r.bufBytes + " net.core.wmem_max=" + r.bufBytes];
    if (r.mathisMbps !== null) {
      if (r.mathisMbps < bw) {
        notes.push("목표 " + bwText + " Mbps는 Mathis 상한(" + tcpMbps(r.mathisMbps) + ")의 " + tcpNum(bw / r.mathisMbps, 1) + "배 — 단일 TCP로는 못 닿는다");
      } else {
        notes.push("Mathis 상한이 목표 " + bwText + " Mbps 안쪽 — 버퍼와 혼잡제어만 맞으면 닿을 수 있다");
      }
      if (loss >= 5) notes.push("로스 " + tcpNum(loss, 1) + "% — CUBIC은 손실마다 cwnd가 2~7까지 붕괴해 Mathis 상한보다도 낮게 고정된다. BBR + fq · 병렬 연결 · 분할 전송(SplitHTTP) 검토");
      if (loss > 30) notes.push("로스 30% 초과 구간 — 계산기는 열어 두지만 실측 튜닝 범위 밖");
    } else {
      notes.push("로스 0% — 상한은 링크 대역폭과 버퍼(BDP)다");
    }
    if (r.bdpBytes > 212992) notes.push("BDP(" + tcpBytes(r.bdpBytes) + ")가 기본 212 KB 버퍼보다 커서 버퍼만으로도 단일 연결이 목표를 못 채운다");
    hint.textContent = notes.join("  ·  ");
  }
  ["tcp-bw", "tcp-rtt", "tcp-loss", "tcp-mss"].forEach(function (id) {
    document.getElementById(id).addEventListener("input", calcTCP);
  });
  calcTCP();

  var POLE_CX = 110, POLE_CY = 100, POLE_R = 84;
  function poleTok(v) {
    if (!isFinite(v)) return "∞";
    var d = v >= 1000 ? 0 : v >= 100 ? 1 : 2;
    var parts = v.toFixed(d).split(".");
    parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, ",");
    return parts.join(".");
  }
  function poleInt(v) {
    var s = String(Math.round(v));
    return s.replace(/\B(?=(\d{3})+(?!\d))/g, ",");
  }
  function poleMove(id, x, y) {
    var el = document.getElementById(id);
    el.setAttribute("cx", x.toFixed(2));
    el.setAttribute("cy", y.toFixed(2));
  }
  function poleReset() {
    document.getElementById("pole-out").textContent = "-";
    document.getElementById("pole-hint").textContent = "r은 0.01~0.9999, ω는 0~π rad/token, L은 1 이상 토큰으로 넣으세요.";
    document.getElementById("pole-line").setAttribute("x2", String(POLE_CX));
    document.getElementById("pole-line").setAttribute("y2", String(POLE_CY));
    poleMove("pole-dot", POLE_CX, POLE_CY);
    poleMove("pole-ref", POLE_CX, POLE_CY);
  }
  function calcPole() {
    var r = parseFloat(document.getElementById("pole-r").value);
    var w = parseFloat(document.getElementById("pole-w").value);
    var L = parseFloat(document.getElementById("pole-l").value);
    if (!(r > 0 && r < 1 && isFinite(w) && w >= 0 && w <= Math.PI + 0.001 && isFinite(L) && L >= 1)) {
      poleReset(); return;
    }
    if (w > Math.PI || Math.abs(w - Math.PI) <= 0.001) w = Math.PI;
    var out = document.getElementById("pole-out");
    var hint = document.getElementById("pole-hint");
    var db = 20 * Math.log10(r);
    var tHalf = -Math.LN2 / Math.log(r);
    var tOne = -Math.log(100) / Math.log(r);
    var dbTxt = (Math.abs(db) >= 1 ? db.toFixed(2) : db.toFixed(3)) + " dB";
    var parts = [];
    parts.push("1토큰 감쇠 " + dbTxt + " (20·log10 r, r = " + r.toFixed(4).replace(/0+$/, "").replace(/\.$/, "") + ")");
    parts.push("진폭 반감기 t½ " + poleTok(tHalf) + " 토큰");
    parts.push("1% 소멸 t₁% " + poleTok(tOne) + " 토큰");
    if (w > 0) {
      parts.push("부호 반전(π) " + poleTok(Math.PI / w) + " 토큰");
      parts.push("1주기 " + poleTok(2 * Math.PI / w) + " 토큰");
    } else {
      parts.push("부호 반전 불가 (ω = 0: 실수 지수 감쇠, 회전 없음)");
    }
    out.textContent = parts.join("  ·  ");

    var amp = Math.pow(r, L);
    var ampDb = 20 * Math.log10(amp);
    var wStr = String(parseFloat(w.toFixed(3)));
    var notes = [];
    notes.push("L=" + poleInt(L) + "토큰 뒤 진폭 r^L = " + amp.toPrecision(3) + " (" + ampDb.toFixed(2) + " dB)");
    if (w > 0) {
      var phase = L * w;
      var flips = Math.floor(phase / Math.PI + 1e-9);
      notes.push("위상 " + poleInt(L) + "×" + wStr + " = " + phase.toPrecision(4) + " rad = " + (phase / Math.PI).toFixed(2) + "π (부호 반전 " + flips + "회)");
      if (w < Math.PI) {
        var need = Math.ceil(Math.PI / w - 1e-9);
        notes.push("ω < π라 한 토큰에서 부호 반전은 안 되고, ⌈π/ω⌉ = " + need + "토큰이 걸림");
      } else {
        notes.push("ω = π면 1토큰마다 부호가 뒤집힘");
      }
    } else {
      notes.push("ω = 0이면 실수 감쇠뿐 — 위상이 돌지 않아 부호 반전이 불가능");
    }
    hint.textContent = notes.join("  ·  ");

    var px = POLE_CX + POLE_R * r * Math.cos(w);
    var py = POLE_CY - POLE_R * r * Math.sin(w);
    var rx = POLE_CX + POLE_R * Math.cos(w);
    var ry = POLE_CY - POLE_R * Math.sin(w);
    var line = document.getElementById("pole-line");
    line.setAttribute("x2", px.toFixed(2));
    line.setAttribute("y2", py.toFixed(2));
    poleMove("pole-dot", px, py);
    poleMove("pole-ref", rx, ry);
  }
  ["pole-r", "pole-w", "pole-l"].forEach(function (id) {
    document.getElementById(id).addEventListener("input", calcPole);
  });
  calcPole();

  function wdNum(v, d) {
    return v.toLocaleString("ko-KR", { minimumFractionDigits: d, maximumFractionDigits: d });
  }
  function wdBinomTail(n, k, p) {
    // P(X >= k), X ~ B(n, p)
    if (k <= 0) return 1;
    if (k > n) return 0;
    if (p <= 0) return 0;
    if (p >= 1) return 1;
    var logFact = [0];
    for (var i = 1; i <= n; i++) logFact[i] = logFact[i - 1] + Math.log(i);
    var sum = 0;
    for (var j = k; j <= n; j++) {
      var lp = logFact[n] - logFact[j] - logFact[n - j] + j * Math.log(p) + (n - j) * Math.log(1 - p);
      if (lp > -745) sum += Math.exp(lp);
    }
    return Math.min(1, Math.max(0, sum));
  }
  function wdDur(min) {
    if (!isFinite(min)) return "∞";
    if (min < 1) return wdNum(min * 60, 0) + "초";
    if (min < 60) return wdNum(min, min < 10 ? 1 : 0) + "분";
    if (min < 1440) return wdNum(min / 60, min < 600 ? 1 : 0) + "시간";
    return wdNum(min / 1440, min < 14400 ? 1 : 0) + "일";
  }
  function calcWD() {
    var sent = parseFloat(document.getElementById("wd-sent").value);
    var recv = parseFloat(document.getElementById("wd-recv").value);
    var win = parseFloat(document.getElementById("wd-win").value);
    var th = parseFloat(document.getElementById("wd-th").value);
    var every = parseFloat(document.getElementById("wd-every").value);
    var out = document.getElementById("wd-out");
    var hint = document.getElementById("wd-hint");
    if (!(isFinite(sent) && sent >= 1 && isFinite(recv) && recv >= 0 && recv <= sent && Math.floor(sent) === sent && Math.floor(recv) === recv && isFinite(win) && win >= 1 && win <= 1000 && Math.floor(win) === win && isFinite(th) && th >= 1 && th <= 100 && isFinite(every) && every > 0)) {
      out.textContent = "-";
      hint.textContent = "보낸 수·받은 수는 0 이상의 정수, 받은 수는 보낸 수 이하여야 합니다. 창 크기 1~1000발, 임계 손실 1~100%, 점검 주기는 0보다 커야 합니다.";
      return;
    }
    var loss = (sent - recv) / sent;
    var pPct = loss * 100;
    var k = Math.ceil(win * th / 100 - 1e-9);
    if (k < 1) k = 1;
    var P = wdBinomTail(win, k, loss);
    var windowsPerDay = 1440 / every;
    var daily = P >= 1 ? 1 : (P > 0 ? -Math.expm1(windowsPerDay * Math.log1p(-P)) : 0);
    var parts = [];
    parts.push("손실률 " + wdNum(pPct, 1) + "% (" + wdNum(sent - recv, 0) + "/" + wdNum(sent, 0) + "발)");
    parts.push("리셋 조건 " + wdNum(win, 0) + "발 중 " + wdNum(k, 0) + "발 이상 손실 (≥" + wdNum(th, 1) + "%)");
    if (P > 0) {
      parts.push("한 창 감지 확률 " + (P < 0.0001 ? "<0.01%" : wdNum(P * 100, 2) + "%") );
      parts.push("평균 " + wdDur(every / P) + " 뒤 리셋 (" + (1 / P >= 100 ? wdNum(1 / P, 0) : wdNum(1 / P, 1)) + "창)");
      parts.push("하루 안에 걸릴 확률 " + (daily > 0.9995 ? ">99.9%" : daily < 0.0001 ? "<0.01%" : wdNum(daily * 100, daily < 0.1 ? 2 : 1) + "%"));
    } else {
      parts.push("감지 확률 0% — 이 손실률로는 리셋 조건에 걸리지 않는다");
    }
    out.textContent = parts.join("  ·  ");

    var notes = [];
    if (pPct === 0) {
      notes.push("손실 0% — 정상 링크에서는 우연히 1~2발이 빠져도(" + wdNum(win, 0) + "발 중 " + wdNum(Math.max(1, Math.min(k - 1, 2)), 0) + "발) 리셋 조건 아래라 링크가 흔들리지 않는다");
    } else if (pPct >= th) {
      notes.push("관측 손실률이 이미 임계값 이상 — 첫 점검에서 " + wdNum(P * 100, 1) + "% 확률로 걸리고, 걸리면 곧바로 리셋된다");
    } else if (daily >= 0.5) {
      notes.push("한 창에서는 잘 안 걸리지만(P=" + wdNum(P * 100, 2) + "%) 점검을 반복하니 평균 " + wdDur(every / P) + " 안에 걸린다. 리셋은 2초 링크 다운이니 감수할 만한지 따져 볼 것");
    } else {
      notes.push("이 손실률이면 하루 안에 걸릴 확률은 " + (daily < 0.0001 ? "<0.01%" : wdNum(daily * 100, 2) + "%") + "(평균 " + wdDur(every / P) + ") — 이 워치독이 늦게 잡는다. 이런 완만한 손실은 TCP를 느리게 만들지만 리셋 신호가 약하니 임계값을 낮추거나 창을 늘리는 쪽을 검토");
    }
    notes.push("점검 창은 독립 가정 — 손실이 몰려 나오면 실제 감지는 더 빠를 수 있다");
    hint.textContent = notes.join("  ·  ");
  }
  ["wd-sent", "wd-recv", "wd-win", "wd-th", "wd-every"].forEach(function (id) {
    document.getElementById(id).addEventListener("input", calcWD);
  });
  calcWD();
})();
</script>
