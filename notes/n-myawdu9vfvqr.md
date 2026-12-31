---
title: 세미나 후 메모
category: Flow Matching/Flow Matching Based Wireless Video Transmission With Late Information Integration
tags: []
status: 정리중
source: 
created: 2026-12-31T01:41:04.771Z
updated: 2026-12-31T05:54:07.022Z
---

일단 피드백을 활용하지 않고 내부 구조상으로 deep fading을 해결하는 방법을 먼저 생각.
- Progressive transmission
- Incermental ARQ

위 두개를 언급하심.

논문의 과정은 이전의 데이터들이 미래의 복원에 영향을 미치는 progressive한 과정이라고 볼 수 있음. 즉, fading이 예측 못하게 생겨나는 상황에서 어떻게 progessive하게 cash information을 활용한 것인가.
1. outage가 있는 상황에서는 이러한 progressive decoding이 어떻게 되어야 하는지
2. deep fading correlation coherence time이 어느 정도까지는 progressive decoding이 동작을 하는지, 성능은 얼마만큼 보이는지

일단 outage동안 memory만으로 복원하면 오차가 쌓이고, 그 오차가 허용치를 넘기 전에 회복되어야 progressive decoding이 유지됨.

outage에서의 decoding의 경우 논문은 $R_{k}>R_{\max}$이면 복원을 건너뛰고 직전 프레임을 반복함.
$$\tau_k^\star = \frac{1}{1+\sqrt{R_k}} \;\to\; 0 \quad (R_k \to \infty)$$
위 식처럼 $R_{k}$가 커질수록 landing point는 0이랑 가까워져 이 경우 복원 시작 데이터는 gaussian noise 에 가까워지고, 메모리 $M_{k}$에 의존하는 비중이 커짐.

여기서 causal 구조에서 fading에 의한 memory를 컨트롤 할 방법을 고민.

fading 정보 $R_{k}$가 현재 unit에는 반영되지만, memory에는 반영되지 않ㅇ므. 과거 unit의 경우 모두 깨끗한 데이터로 취급되어 attention으로 들어감.
-> 신뢰도 기반 attention으로 식을 바꾸는 것 고려.
$$a_{i\ell} = \mathrm{softmax}_\ell\!\left(\frac{Q_i^\top K_\ell}{\sqrt{d_h}} + \Gamma_{i\ell} + \log w_{j}\right)$$
$w_{j}$값의 한 예시:       $w_j = \tau_j^\star + (1-\tau_j^\star)\,\eta\, w_{j-1}, \qquad 0<\eta<1$

$w_j=1$이면 기존 논문과 같고, $w_j \to 0$이면 그 unit을 참조하지 않음. 위 방법은 일단 하나의 고려 사항 정도. 수신기에서는 CSI를 알기 때문에 이를 통해 $R_{k}$값을 얻어 $w_{j}$를 정할 수 있음.

### Deep fading이 길어질 때

현재 신호가 손상됐지만 어느정도의 데이터가 남아있을 때는 memory를 참조하지 않고 복원하면 좋아질 수 있지만, 현재 신호의 상태가 매우 안좋을 때는 좋지 않은 memory라도 쓰는 편이 나을 수 있음.
이때 쓸 memory를 정해야 함.
1. 마지막으로 정상 수신된 unit
2. fading 중의 memory로 만든 unit

여기서 1번 같은 경우 시간 간격에 따라 복원해야 하는 데이터와 memory 간의 상관 정도가 크게 달라질테니 시간 간격에 따라 어떤 memory를 참조할 지 다르게 해서 비교해 보는 것도 방법이 될 수 있음.

-------------

# 총 정리
- 기준 논문: Flow-Matching-Based Wireless Video Transmission With Late-Information Integration (arXiv 2612.05718v1)
- 범위: 수신기 측 대응 (피드백 없음, 수신기 CSI는 완벽하다고 가정)
- 아래에서 논문 식 번호가 없는 수식은 우리가 제안하는 설계 예시이며, 실험으로 검증해야 함

## 1. Memory 신뢰도 $w_j$의 모델링 및 성능 분석

### 문제
- 현재 unit에는 채널 상태 $R_k$가 $\tau_k^\star$로 반영됨 (식 11)
- 과거 unit은 채널 상태와 관계없이 모두 $\tau=1$로 취급됨
- 손상된 unit도 정상 unit처럼 참조되어 오차가 전파될 수 있음

### 모델링
- 채널 상태에서 landing 좌표 계산 (식 5, 11)

$$R_j = \frac{N_0}{P_{tx}\lvert h_j\rvert^2}, \qquad \tau_j^\star = \frac{1}{1+\sqrt{R_j}}$$

- 자신의 채널 상태와 참조한 memory의 신뢰도를 함께 반영

$$w_j = \tau_j^\star + (1-\tau_j^\star)\,\eta\,w_{j-1}, \qquad 0<\eta<1$$

- 논문의 attention (식 13)에 신뢰도 항 추가 (토큰 $\ell$이 과거 unit $j$에 속할 때)

$$a_{i\ell} = \mathrm{softmax}_\ell\!\left(\frac{Q_i^\top K_\ell}{\sqrt{d_h}} + \Gamma_{i\ell} + \log w_j\right)$$

### 이론 분석
- 연속 outage($\tau_j^\star \to 0$)에서 $w_n = \eta^{\,n} w_0$로 감소하는 특성
- $w_j$에 따른 오차 전파 감소량
- $w_j$의 적절한 형태와 $\eta$ 값

### 실험
- 비교 방식
  1. 모든 과거 unit을 동일하게 참조 ($w_j=1$)
  2. Outage unit을 완전히 제외 ($w_j \approx 0$)
  3. 신뢰도에 따라 연속 조절
- 측정: fading 중 성능과 회복 후 성능을 구분하여 PSNR, LPIPS 측정
- 예상: 현재 신호가 양호하고 과거가 손상된 회복 직후에 효과가 가장 큼

## 2. Deep fading이 길어질 때의 memory 선택

### 문제
- 긴 outage에서 모든 memory의 신뢰도를 낮추면 참조할 정보가 없어짐
- 남은 memory 중 무엇을 참조할지 선택해야 함
  - Anchor: 마지막 정상 수신 unit. 실제 정보가 있지만 시간이 지날수록 상관이 감소
  - 예측 unit: outage 중 memory로 만든 unit. 시간상 가깝지만 새 정보가 없고 오차가 누적

### 모델링
- 신뢰도와 시간 간격을 함께 반영한 점수

$$S_j = w_j\,\kappa^{\,k-j}, \qquad 0<\kappa<1$$

- 현재 채널 상태에 따른 참조 강도 (1번의 $\log w_j$를 $\log \tilde w_j$로 대체)

$$\tilde w_j = \tau_k^\star S_j + (1-\tau_k^\star)\frac{S_j}{\max_i S_i}$$

- 선택한 memory를 반영한 신뢰도 갱신 (1번의 $w_{j-1}$을 $\max_j S_j$로 확장)

$$w_k = \tau_k^\star + (1-\tau_k^\star)\,\eta\,\max_j S_j$$

### 이론 분석
- 시간 간격 $g$에 따른 latent 상관 $\rho(g)$의 감소 특성
- 정상 수신 데이터로 상관 감소 속도 $\hat G$를 추정하고 $\kappa$를 영상별로 결정 ($l$: latent 프레임 간격, unit 1개 = latent 프레임 3개)

$$\rho(l) \approx e^{-l/G}, \qquad \kappa = e^{-3/\hat G}$$

- Anchor가 예측 unit보다 유리한 최대 간격

$$g^\star = \max\{\,g : D_{\mathrm{anchor}}(g) \le D_{\mathrm{recent}}(g)\,\}$$

### 실험
- 상관 분석 (VAE latent만으로 가능)
  - 81프레임 영상 6개에서 $\rho(g)$ 측정
  - 처음 2개 unit으로 추정한 상관과 이후 실제 상관 비교
  - 영상별 $\kappa$와 고정 $\kappa$의 예측 오차 비교
- Memory 선택 비교 (간격 $g \ge 2$)
  1. 최근 예측 unit만 참조
  2. Anchor만 참조
  3. 둘 다 참조
- 기준선: 직전 프레임 반복 (논문의 outage 처리 방식)
- 확인 사항: 영상의 상관 특성에 따라 $g^\star$가 달라지는지 여부


