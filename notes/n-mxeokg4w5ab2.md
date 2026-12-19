---
title: 논문 코멘트
category: Flow Matching/Flow Matching Based Wireless Video Transmission With Late Information Integration
tags: []
status: 정리중
source: 
created: 2026-12-08T12:33:38.480Z
updated: 2026-12-19T08:29:03.838Z
---

# Flow Matching Video Paper: Prof. Kim 코멘트 정리

**논문:** Flow-matching Based Wireless Video Transmission With Late-information Integration (Video LTT)
**저자:** Jingwen Fu, Ming Xiao, Mikael Skoglund (KTH), Dong In Kim (SKKU)

---

# Flow Matching Video Paper: 메일 번역

## 3. Dong In Kim → Ming Xiao (2026-11-22, 일, 21:09)

Ming 교수님께,

이 논문을 매우 즐겁게 읽었습니다. 실시간 무선 비디오 전송을 위해 flow-matching LTT와 늦게 도착한 정보(late information)를 통합한 방식이 매우 우아합니다.

저의 관심사는 playback deadline과 처리 시간 제약 조건 아래에서 송신 전력 소모를 최소화하는 것입니다. 이 연구를 읽으면서 몇 가지 생각이 떠올랐습니다.

1. **송신 전력 최적화(Transmit Power Optimization):** 송신 전력을 높이면 landing time이 completion time에 가까워지므로 flow-matching step 수는 줄어들지만, 전력 소모는 늘어납니다. 이러한 제약 조건 아래에서 AWGN 채널과 Rayleigh fading 채널 각각에 대해 최적의 송신 전력을 구하는 것은 가치가 있을 것입니다.

2. **Deep fading의 영향(Impact of Deep Fading):** Section VI에서는 Rayleigh fading이 모든 video unit에 걸쳐 일정하게 유지됩니다. 실제로는 slow fading 채널에서 channel coherence time에 따라 여러 video unit에 걸친 deep fading으로 인해 outage가 발생합니다. 이러한 outage에 대응하려면 보수적인 전력 조정이 필요하며, 이는 흥미로운 과제가 될 것입니다.

두 번째 사항은 이 연구와 특히 관련이 깊습니다. 무선 채널에서 간헐적으로 발생하는 blockage가 deep fading을 일으켜 안정적인 비디오 전송을 방해하기 때문입니다.

이렇게 흥미로운 논문을 공유해 주셔서 정말 감사합니다.

감사합니다.

Dong In

---

## 4. Ming Xiao → Dong In Kim (2026-11-23, 월, 20:34)

Kim 교수님께,

귀중한 코멘트에 감사드립니다. 송신 전력의 역할을 명확히 하도록 원고를 수정했고, video unit 간 채널 변화에 대한 실험을 추가했습니다. 변경된 부분은 <u>파란색</u>으로 표시했습니다.

1. **송신 전력과 처리 시간:** playback 및 처리 제약 조건 아래에서 송신 전력을 최소화하는 것이 가치 있는 방향이라는 데 동의합니다. Section III-C에서, 주어진 채널 이득에 대해 송신 전력을 높이면 유효 잡음 분산이 줄어들고 landing coordinate가 clean endpoint에 더 가까워진다는 점을 명확히 했습니다. 그러나 실제 network evaluation 횟수는 solver 설정에 따라 달라집니다. 따라서 이러한 이동이 자동으로 flow step 수를 줄이지는 않습니다. 송신 전력과 solver 설정을 함께 적응시키는 것은 저희 수신기 설계의 자연스러운 확장이 될 것입니다.

2. **채널 변화와 deep fading:** 교수님의 제안에 따라, 기존의 영상 전체 constant-gain 설정과 함께, 독립적인 채널 이득을 2개 video unit마다 또는 매 unit마다 새로 뽑는 Rayleigh fading 실험을 추가했습니다. Table II에 보고한 바와 같이, cached-state repair 후 continuation은 late observation을 무시하는 경우 대비 현재 unit의 PSNR을 **1.47–1.72 dB** 향상시키고, repair 후 full restart는 **1.80–2.02 dB**를 달성합니다. 모든 fading realization은 결과에 포함되었습니다. 이 결과는 video unit 간에 채널 품질이 변하더라도 late-information integration이 여전히 유익함을 보여줍니다. blockage로 인한 outage는 outage-aware power adaptation에 대한 향후 연구의 동기가 되기도 합니다.

다시 한번 감사드립니다!

감사합니다.

/Ming

## 1. 메일 타임라인

| 날짜 | 발신 | 내용 |
|---|---|---|
| 2026-11-20 | Ming Xiao | 이전 image LTT 논문에 이어 video 논문 공동연구 제안, 원고 첨부 |
| 2026-11-20 | Dong In Kim | 참여 수락, 리뷰 후 코멘트 약속 |
| 2026-11-22 | Dong In Kim | 코멘트 2건 전달 (전력 최적화, deep fading) |
| 2026-11-23 | Ming Xiao | 수정본 회신 (변경 부분 파란색 표시) |
| 2026-11-23 | Dong In Kim | 수정 확인, future work로 blockage(outage)를 고려한 power adaptation 제안 |

---

## 2. Prof. Kim의 관심사

- playback deadline과 processing time 제약 아래 **송신 전력 소모 최소화**

---

## 3. 코멘트 1: Transmit Power Optimization

### 원 코멘트
- 송신 전력을 높이면 landing time이 completion time에 가까워짐
  → flow-matching step 수는 줄지만 전력 소모는 늘어남
- AWGN과 Rayleigh fading 채널 각각에서 주어진 제약 아래 **최적 송신 전력**을 구하는 것이 의미 있음

### 관련 수식 (논문)
- 유효 잡음 분산: $R_k = \dfrac{N_0}{P_{tx}|h_k|^2}$
- Rectified flow 착지 좌표: $\tau_k^\star = \dfrac{1}{1+\sqrt{R_k}}$
- $P_{tx}$를 높이면 $R_k$가 줄고, $\tau_k^\star$가 1에 가까워짐

### 저자 답변 (Section III-C 수정)
- 채널 이득이 주어지면, 송신 전력을 높일 때 유효 잡음 분산이 줄어 landing coordinate가 clean endpoint 쪽으로 이동한다는 점에는 동의
- 하지만 실제 network evaluation 횟수는 **solver 설정에 따라 결정**되므로, 착지점이 이동해도 flow step이 자동으로 줄지는 않음
  (논문은 $N_k = 1$ 또는 $4$로 고정)
- 송신 전력과 solver 설정의 **공동 적응(joint adaptation)**을 자연스러운 확장으로 언급

### 상태
- **미해결 (future work)**: 전력 최적화 문제 자체는 다루지 않음

---

## 4. 코멘트 2: Impact of Deep Fading

### 원 코멘트
- Section VI에서 Rayleigh fading이 모든 video unit에 걸쳐 **상수**로 유지됨
- 실제 slow fading 채널에서는 channel coherence time에 따라 여러 video unit에 걸친 **deep fading outage**가 발생
- outage에 대응하려면 **보수적인 전력 조정**이 필요하며, 이는 흥미로운 과제
- 특히 이 연구와 관련이 깊음: 무선 채널의 간헐적 **blockage**가 deep fading을 일으켜 안정적인 영상 전송을 방해

### 관련 포인트 (논문)
- $R_k > R_{\max}$이면 decoding outage, concealment 처리
- Algorithm 1의 조건 $R_j \le R_{\max}$ 때문에 deep fade를 맞은 unit은 늦게 도착해도 repair 불가
- Rayleigh outage 확률: $P_{\text{out}} = 1 - \exp\!\left(-\dfrac{N_0}{P_{tx}R_{\max}}\right)$
  → $P_{\text{out}} \le \epsilon$을 위해 AWGN 대비 약 $1/\epsilon$배 전력 필요 ($\epsilon = 1\%$일 때 약 20 dB 마진)

### 저자 답변 (실험 추가, Table II)
- 기존의 영상 전체 constant-gain 설정에 더해, 채널 이득을 **2 unit마다 / 매 unit마다 독립적으로 재추출**하는 Rayleigh 실험 추가
- 결과 (ignore 대비 current-unit PSNR 이득):
  - cached-state repair + continuation: **+1.47 ~ 1.72 dB**
  - repair + full restart: **+1.80 ~ 2.02 dB**
- 모든 fading realization 포함
- 결론: unit 간 채널 품질이 변해도 late-information integration은 유효
- blockage로 인한 outage는 **outage-aware power adaptation** future work의 동기로 언급

### 상태
- **부분 해결**: unit 간 채널 변화 실험은 추가됨
- **남은 한계**
  - i.i.d. 재추출은 시간적으로 **상관된** slow fading이나 **연속** blockage outage를 반영하지 못함
  - 전력 적응은 다루지 않음

---

## 5. Prof. Kim 최종 의견 (2026-11-23)

- 수정본이 주요 주장을 명확히 하고 연구의 강점을 잘 드러냄
- **Future work:** blockage(outage)를 고려한 power adaptation을 다루면 좋겠음

---

## 6. 남은 연구 과제 요약

| 구분 | 과제 | 비고 |
|---|---|---|
| Q1 | 송신 전력과 수신 연산(step 수) 공동 최적화 | $\Delta\tau$ 고정 solver 필요, step에 따른 품질 향상 여부를 먼저 검증 |
| Q1 | AWGN / Rayleigh에서 최소 전력 문제 정식화 | Rayleigh는 송신단 CSI 없음, outage 제약 형태 |
| Q2 | 상관된 fading 및 blockage 채널 모델 | Gauss–Markov, 2-state Markov (Gilbert–Elliott) |
| Q2 | 연속 outage에서 기존 Video LTT 성능 평가 | blockage 이후 품질 회복 곡선 |
| Q2 | Outage-aware power adaptation | 고정 margin → 지연 CSI 적응 → blockage 인지 + 재전송 연계 |
| Q2 | 재전송 데이터를 late observation으로 활용 | Proposition 1(timely-correction 확률) 확장 |
