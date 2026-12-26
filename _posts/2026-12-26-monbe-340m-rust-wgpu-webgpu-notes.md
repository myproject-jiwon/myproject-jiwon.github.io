---
layout: post
title: "3.4억 하이브리드 LLM을 Rust+wgpu와 브라우저 WebGPU로 띄우며 잡은 버그들"
date: 2026-12-26 20:00:00 +0900
categories: [AI]
---

어제 글에서 Vast.ai RTX 5090 한 장으로 3.4억 하이브리드 모델 `monbe-340m`을 학습하고 후처리까지 끝냈다. 남은 건 이 모델을 실제로 돌리는 쪽이었다. Windows의 RX 7800 XT에서 Rust + `wgpu` 추론 엔진을 짰고, 같은 WGSL 셰이더를 브라우저 WebGPU로 옮겨 HuggingFace Static Space에 올렸다. 서버 쪽 비용은 0원이다.

- 모델: [huggingface.co/jiwonl/monbe-340m](https://huggingface.co/jiwonl/monbe-340m)
- 브라우저 데모: [huggingface.co/spaces/jiwonl/ai](https://huggingface.co/spaces/jiwonl/ai)

## 모델과 최종 상태

`monbe-340m`은 **339.9M 파라미터**다. 11개 hybrid stage가 각각 `Mamba × 2 + MLA + SwiGLU FFN`이고, 여기에 투기적 디코딩용 MTP draft head가 3개 붙는다. 임베딩은 출력 헤드와 가중치를 공유한다. 누적 학습비는 **$19.33**이다.

| 구간 | 내용 | 결과 |
| --- | --- | --- |
| Pretrain | RTX 5090 → H100, 14,000 step, 약 0.86B 토큰 | raw loss `2.7958` |
| v1.0 SFT | Magicoder 8k + KoAlpaca 4k (코드 2 : 대화 1) | "안녕"에도 코드를 뱉는 코드 편향 |
| v1.5 교정 | 코드 0% 한·영 대화 4,131건으로 step 14000에서 재시작 ($0.89) | 10/10 EOS 토큰으로 정상 종료 |

v1.0은 대화 프롬프트에도 `print`나 코드 블록을 먼저 내놓는 쪽으로 쏠려 있었다. 그래서 v1.5는 파라미터를 늘리지 않고 데이터 구성만 바꿔 다시 SFT했다. 확인용 10문항은 전부 `<|endoftext|>`에서 끊겼다.

## Rust + wgpu: 4.9 → 95.5 tok/s

처음 버전은 연산 하나가 끝날 때마다 결과를 host 메모리로 readback해서 다음 연산 인자로 넘겼다. RX 7800 XT(Vulkan)에서 **4.9 tok/s**였다. 토큰 하나에 수백 번의 PCIe 왕복 대기가 끼고, SSM·어텐션 일부도 CPU 쪽에 남아 있었다.

v2는 전면 VRAM 상주다.

- 가중치(행렬은 f16 packing, RMSNorm·conv·`a_neg`·`D`는 f32), 활성·스크래치, 캐시를 전부 storage buffer에 한 번 올려 둔다. Mamba conv/SSM 상태가 22층, MLA K/V 캐시가 11 × 2048행으로 약 176MB다.
- 토큰 하나의 forward는 **단일 CommandEncoder · 단일 compute pass · 단일 submit**이다.
- host로 읽는 값은 마지막 logits 한 번(과 MTP용 마지막 hidden 행 4KB)뿐이다.
- 균일 상수는 256B 슬롯 아레나 하나에 dynamic offset으로 넘긴다.
- WGSL 커널 13종, prefill은 64토큰 chunk, MTP 검증은 8토큰 이하의 `all_logits`를 한 번에 읽는다.

| 버전 | 구조 | RX 7800 XT 실측 |
| --- | --- | --- |
| 초기 | 연산마다 readback, CPU 하이브리드 | 4.9 tok/s |
| v2 | 100% VRAM 상주, 토큰당 submit 1회 | **95.5 tok/s** (93.7~95.5) |

약 19.5배다. MTP d1 수용률은 38~80%, 전체 블록 수용률은 약 21.8%였다. 수치는 WGSL `exp` 근사 때문에 GPU 결과가 PyTorch 레퍼런스와 `max|diff| 1.1e-5` 안에서 일치하는 것을 확인한 뒤 쟀다.

## 브라우저 WebGPU: 서버 없이 650 MiB 가중치로

`jiwonl/ai`는 `sdk: static` Space다. 서버가 없고, 페이지가 브라우저 GPU로 전부 돌린다.

- 가중치는 HF 모델 리포의 `webgpu/monbe_340m_v1_5.dsk.part0..5`, f16 DSK1 6조각 합계 **681,848,832 B**(약 650 MiB)다.
- `ReadableStream`으로 진행률을 띄우며 16~21 MiB/s로 받아 **Cache Storage**에 영구 캐시한다. 두 번째 방문부터는 캐시에서 바로 올라간다.
- GPU 업로드는 616 MB · 343 텐서, 채팅 답변은 스트리밍으로 나온다.

### 셰이더 버그 1: `maxStorageBuffersPerShaderStage = 8`

`mamba_ssm.wgsl`을 그대로 옮기니 storage buffer가 9개였다(`xdb`, `dt_pre`, `xc`, `xz`, `a_neg`, `dvec`, `dt_b`, `state`, `y`). WebGPU 기본 한도는 셰이더 스테이지당 8개다. `requestDevice`의 `requiredLimits`로 한도를 올리는 방법도 있지만 기본값에서 돌아야 호환성이 좋다.

그래서 layer마다 있던 `a_neg`(ed × ds) · `dvec`(ed) · `dt_b`(ed)를 `small` 버퍼 하나로 묶고, uniform의 오프셋(`a_off`, `d_off`, `dtb_off`)으로 나눠 읽게 했다. 7 storage + 1 uniform, 수식과 인덱스는 원본 그대로다.

### 셰이더 버그 2: D3D12 컴파일러가 겹치는 복사를 재배열

`mamba_conv.wgsl`의 상태 시프트다. `d_conv = 4`라 `kprev = 3`이고, 원래 코드는 이랬다.

```wgsl
for (var k = 0u; k + 1u < 3u; k = k + 1u) {
    state[j * 3u + k] = state[j * 3u + k + 1u];
}
```

`[s0, s1, s2]`를 `[s1, s2, x]`로 한 칸 밀고 마지막에 새 입력 `x`를 넣는 의도인데, 이 기기의 Chrome D3D12(HLSL) 컴파일러가 겹치는 복사를 재배열해 `state`를 `[s1, s1, x]`로 밀었다. 위치 0, 1의 logits는 맞는데 2부터 어긋나서, 3토큰 prefix를 연산별로 대조하는 디버그 페이지와 상태 시프트만 떼어낸 테스트로 범위를 좁혔다.

고친 방법은 읽기를 먼저 끝내는 것이다.

```wgsl
let s0 = state[sbase];
let s1 = state[sbase + 1u];
let s2 = state[sbase + 2u];
...
state[sbase] = s1;
state[sbase + 1u] = s2;
state[sbase + 2u] = xj;
```

Rust(Vulkan) 쪽에서는 재현되지 않았고 D3D12에서만 났다. WGSL에 제자리 shift 루프를 쓸 때는 읽기와 쓰기 순서를 컴파일러가 지켜 준다고 믿지 않는 편이 낫다.

### 실기 확인

원격 Chrome의 WebGPU 어댑터 `intel · gen-9`(내장 iGPU)에서 4문항 모두 v1.5 greedy 출력과 글자까지 일치했다.

| 질문 | 출력 | 통계 |
| --- | --- | --- |
| 안녕 | 안녕하세요! 오늘도 반가워요. 무엇을 도와드릴까요? | 19 tok · 21.95 s · 1.0 tok/s · prefill 3.50 s |
| 대한민국의 수도는 어디야? | 대한민국의 수도는 서울입니다. | 8 tok · 14.81 s · 1.1 tok/s · prefill 7.28 s |
| Explain what a CPU is in one sentence. | A CPU (central processing unit) is the main chip in a computer that executes instructions and performs calculations. | 25 tok · 34.02 s · 1.1 tok/s · prefill 10.40 s |
| What is 2 + 2? | 2 + 2 is 4. | 8 tok · 15.44 s · 1.0 tok/s · prefill 7.52 s |

저속 iGPU 기준이라 1 tok/s 안팎이다. **RX 7800 XT 같은 dGPU로 브라우저에서 잰 속도는 아직 측정하지 않았다.**

## 남은 것

- 벤치마크는 없다. 10문항 greedy 확인이 전부다.
- 학습 토큰이 0.86B로 파라미터당 2.5토큰 남짓이라 아직 언더트레이닝이다. 다음은 750M급 v2다.

## 도구

이론 대역폭과 실측이 얼마나 벌어지는지 보라고 [/tools/](/tools/)에 **LLM 추론 대역폭 · 예상 tok/s 계산기**를 추가했다. `monbe-340m`를 FP16(0.68 GB)으로 놓고 RX 7800 XT(624 GB/s)에 대면 이론 상한이 918 tok/s, 효율 0.65를 곱하면 약 596 tok/s가 나온다. 실제 엔진은 95.5 tok/s였으니, Mamba 상태 갱신·MLA 캐시 읽기·커널 간 barrier처럼 대역폭 외에 토큰마다 붙는 비용이 그만큼 크다는 뜻이다.
