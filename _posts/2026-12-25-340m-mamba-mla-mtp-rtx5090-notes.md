---
layout: post
title: "3.4억 하이브리드 LLM을 RTX 5090 한 장으로 학습하며 겪은 것들"
date: 2026-12-25 20:00:00 +0900
categories: [AI]
---

12월 25일 하루 종일 Vast.ai에서 RTX 5090 한 장($0.59/hr)을 빌려 작은 하이브리드 언어 모델을 처음부터 학습시켰다. 기록 삼아 실제 구조와 중간에 터진 문제, 실측 속도만 정리해 둔다.

## 모델 구조 (실측 339.9M)

처음엔 500M급이라고 불렀지만 실제 파라미터를 세어 보면 **339,889,024개(약 3.4억)**다.

| 구성 | 파라미터 | 비고 |
| --- | --- | --- |
| Embedding (tied) | 33.6M | 입력·출력 헤드 공유 |
| 11 hybrid stages | 273.5M | stage당 Mamba(d_state=16) + RoPE MLA(latent=256) + FFN |
| 3 MTP draft heads | 32.6M | 전체의 9.61%, 투기적 디코딩용 |

데이터는 한·영·코드 약 7.98억 토큰이고, 여기에 `〈생각〉`·`〈세부〉` 형식의 증류 데이터(`sft_think.npy`, 약 92만 토큰)를 섞었다.

## 중간에 터진 문제 4가지

1. **첫 번째 5090 호스트 GPU 사망**  
   실행하자마자 `No CUDA GPUs are available`가 떴다. `nvidia-smi`를 찍어 보니 GPU가 `ERR!` 상태였고, 결국 다른 한국 리전 머신으로 데이터를 옮겼다.
2. **non-contiguous stride 크래시**  
   `targets.view(-1)`에서 바로 `ValueError`로 죽었다. `.contiguous().view(-1)`로 고쳤다.
3. **MTP 로짓 FP32 변환 OOM (31.45GB)**  
   `micro_batch 32×768`에서 MTP 4개 로짓을 `.float()`로 올리며 VRAM 32GB를 넘겼다. 마이크로배치를 절반으로 줄이고 `grad_acc`를 2배로 올려 스텝당 토큰 수를 유지했다.
4. **Blackwell(sm_120) CUDA 커널 빌드**  
   순수 파이썬 `mambapy`는 너무 느렸다. `mamba-ssm 2.3.2.post1`과 `causal-conv1d 1.7.0`의 `-std=c++17`을 `-std=c++20`으로 바꿔 `sm_120`용으로 직접 빌드하니 `fastpath_conv`가 켜졌다.

## 적용한 최적화와 실측 속도

추가로 `LigerFusedLinearCrossEntropyLoss` + 약한 `Z-loss(1e-4)`, `WSD` LR 스케줄, Gradient Checkpointing, `TORCHINDUCTOR_CACHE_DIR` 캐시를 적용했다.

| 구간 | 스텝당 토큰 | 실측 속도 | VRAM / 전력 |
| --- | --- | --- | --- |
| Phase 1 (`Ctx 768`) | 49,152 (`768×16×4`) | **1.24 s/step** | 15.3 GB / ~600W |
| Ext (`Ctx 1536`) | 98,304 (`1536×8×8`) | **2.77 s/step** | 안정 동작 |

`Ctx 768`에서 `1536`으로 넘어가며 속도가 2.24배 느려진 건 GPU 문제가 아니라 스텝당 토큰 수 자체가 정확히 2배 늘어난 데다 MLA 어텐션 길이 비용(`+0.24x`)이 붙은 결과다.

오후 6시 17분 기준 `Step 12000/14000`까지 통과했고, `step12000.pt`(680MB)를 HuggingFace에 백업했다. `100`스텝마다 찍히는 로스는 이동평균이 아니라 배치 1개 생값이라 `3.23~3.55` 사이로 흔들리지만, 500스텝 평균 추세는 `3.44 → 3.35 → 3.34`로 내려가는 중이다.

## 남은 것

`Ext`와 `SFT`가 끝나면 BF16 원본을 먼저 보존하고, 후처리(`OPD → DPO → STaR/DAPO → 다단계 QAT`)를 붙일 계획이다. 최종 배포 타깃은 집 서버 RK3588(Mekotronics R58)의 3코어 NPU INT8 런너다.

이번에 계속 계산하게 된 남은 시간·비용 계산기도 [/tools/](/tools/) 페이지에 같이 추가해 두었다.
