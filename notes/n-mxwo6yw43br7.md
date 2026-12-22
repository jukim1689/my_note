---
title: 논문 코멘트 2번(Impact of Deep Fading)
category: Flow Matching/Flow Matching Based Wireless Video Transmission With Late Information Integration
tags: []
status: 정리중
source: 
created: 2026-12-21T02:43:00.772Z
updated: 2026-12-22T01:41:22.641Z
---

실제 slow fading 채널에서는 coherence time에 따라 여러 video unit에 걸쳐 deep fading(blockage)가 생기고, 이것이 outage를 일으켜 보수적인 전력 조절이 필요함.

### Outage는 concealment의 또 다른 원인
deep fading이 오면 $\left|h_{j}\right|^2$이 작아지고, $R_{j}=\frac{N_0}{P_{tx}\left|h_{j}\right|^2}$가 $R_{\max}$를 넘어 decoding outage가 됨(논문 4.1에서 $R_{k}\leq R_{\max}$일 때만 복원)

하지만, 이러한 outage는 관측 자체가 안좋은 것이라 기다려도 고칠 데이터가 오지 않음.

### Deep fading

채널 이득 $\left|h\right|^2$이 평균보다 훨씬(10~20dB 이상) 작아지는 순간.

1. 다중경로 페이딩 (small-scale)
 송신 신호가 여러 경로로 반사되어 서로 다른 위상으로 수신기에 도착하는데, 이 때 위상이 맞으면 보강되고, 상쇄되면 신호가 사라지는 현상. LoS가 없으면 $h\sim\mathcal{CN}\left(0,1\right)$인 Rayleigh 채널.

2. Shadowing, blockage (large-scale)
건물, 차량, 사람 몸 같은 장애물이 경로를 가로막아 평균 수ㅡ신 전력 자체가 떨어지는 경우. 수백 ms에서 수 초 동안 지속되는 것이 일반적.

3. Coherence time
채널이 거의 그대로 유지되는 시간 $T_{c}$. 이동속도 $v$와 반송파 주파수 $f_{c}$로 대략 정해짐.

->$f_{D}=\frac{vf_{c}}{c}$,     $T_{c}\approx\frac{0.423}{f_{D}}$<-

- $T_c \ll q_k\Delta$ (fast fading): unit 하나 안에서 채널이 여러 번 바뀜. 심볼을 interleaving하면 deep fade가 일부 심볼에만 걸리므로 unit 전체가 망가지지는 않습니다.

- $T_c \gtrsim q_k\Delta$ (slow fading): unit 전체가 같은 $h_k$를 겪습니다. 논문의 block fading 모델이 이 경우. deep fade에 걸리면 unit 전체의 $R_k = N_0/(P_{tx}\lvert h_k\rvert^2)$가 커져 outage가 남.

- $T_c$가 unit 여러 개보다 길 때(정지한 사용자, 긴 blockage): 연속한 $L_c$개 unit이 함께 outage가 남. 교수님이 지적하신 "deep fading over video units"가 바로 이 상황.

------------------------(임시 메모)-------------------------
1. Outage 사건과 concealed memory 정의
unit $j$의 outage를 $O_j = \{R_j > R_{\max}\}$로 둡니다. 정상 memory $\mathcal{M}_k$와, $O_j$가 일어나 대체 latent로 채워진 memory $\mathcal{M}^c_k$를 구분합니다. 두 memory의 차이가 cache 섭동 $(\delta K_\ell, \delta V_\ell)$입니다.

2. 한 unit 안에서의 손실 (flow time)
식 (24)로 cache 섭동이 attention 출력에 주는 변화를 구하고, 이를 memory 민감도 $b_{k,j}(u)$로 연결합니다. 그다음 Theorem 1을 $\tau_r = \tau^\star_k$(flow 전체를 틀린 memory로 진행한 경우)로 적용해, unit $k$의 끝점 오차 상한을 얻습니다.

$$\lVert \hat{X}^c_k - \hat{X}_k \rVert \le \int_{\tau^\star_k}^{1} \Phi_k(1,u)\, b_{k,j}(u)\, du$$

3. Unit 사이의 전파 (video time)
unit $k$의 오차는 다시 unit $k+1$의 cache 섭동이 됩니다. 그래서 $e_k \le \rho\, e_{k-1} + c\,\mathbb{1}\{O_{k-1}\}$ 형태의 점화식을 세워, 거리 $k - j$에 따라 오차가 줄어드는 비율 $\rho$를 정의합니다. Table I(거리 1, 2, 4에서 2.079, 0.074, 0.023 dB)가 이 감쇠를 측정할 근거가 됩니다.

4. Latent 오차를 왜곡으로 변환
$\lVert \cdot \rVert$로 표현된 latent 오차를 MSE나 PSNR 손실로 연결합니다. 이 단계는 해석적으로 풀기보다 실험으로 보정하는 쪽이 현실적입니다.

5. 채널 통계 결합
Rayleigh에서 outage 확률은 $P_{out}(P_{tx}) = 1 - \exp\!\big(-N_0/(P_{tx}R_{\max})\big)$입니다. $L_c$개 unit이 같은 $h$를 공유하므로, outage가 연속으로 묶여서 일어나는 상관 구조를 반영합니다(block 모델 또는 Markov 모델).

6. 기대 손실과 전력 최적화
2~5를 합쳐 기대 왜곡을 $P_{tx}$와 $L_c$의 함수로 씁니다. 각 unit 자체의 손실에, 이전 unit들의 outage 확률과 전파 손실을 곱한 항을 더하는 구조입니다. 이것을 교수님 코멘트 1번(deadline과 처리시간 아래 전력 최소화)의 제약과 결합합니다.

미리 짚어 둘 위험
식 (24)와 Theorem 1은 작은 섭동과 Lipschitz 조건을 가정합니다. 그런데 outage로 인한 concealment는 cache가 통째로 바뀌는 큰 섭동입니다. 그래서 1차 근사가 맞지 않거나 상한이 지나치게 느슨할 수 있습니다. 2~3단계의 상수($b$, $\rho$)는 실험으로 측정해서 보정해야 할 가능성이 높습니다.
