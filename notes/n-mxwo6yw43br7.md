---
title: Comment 2. Impact of Deep Fading
category: Flow Matching/Flow Matching Based Wireless Video Transmission With Late Information Integration
tags: []
status: 정리중
source: 
created: 2026-12-21T02:43:00.772Z
updated: 2026-12-22T12:09:43.977Z
---

# 1. 간단한 정리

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

$\to$ outage 상황에 따라 전력을 조절할 필요성이 있음

그러나, 전력을 동적으로 조절하기 위해선 조건이 필요하며, 추가로 고려해야 할 것도 있음.

**1. 전제 조건: 송신기가 채널 상태를 알아야 함.**

우선 논문 설정에서는 송신기에 CSI가 없음. 이에 outage에 따라 전력을 바꾸려면 수신기가 "unit $j$ outage"와 같은 정보를 피드백해줘야 하고, 이는 slow fading일수록 쓸모가 있음(coherence time $T_{c}$가 피드백 지연보다 길어야 피드백을 받았을 때도 채널이 아직 같은 상태이기 때문). 피드백이 없으면 동적 조절은 불가능하고, 통계 기반의 고정된 보수적 전력($P_{out}\le\varepsilon$를 맞추는 값)만 쓸 수 있음.

**2. 전력이 하는 두 가지 역할**

- 예방: outage가 나기 전에 전력을 올려 $R_j \le R_{\max}$를 유지합니다. concealed cache가 애초에 생기지 않게 합니다.
- 완화: outage가 난 뒤에 다음 unit $k$의 전력을 올리는 것. $R_k$가 작아지면 $\tau^\star_k$가 1에 가까워지고, 틀린 memory로 진행하는 flow 구간 $[\tau^\star_k, 1]$이 짧아집니다. 앞에서 본 상한 $\int_{\tau^\star_k}^{1} \Phi_k(1,u)\, b_{k,j}(u)\, du$가 이 구간에 대한 적분이므로, 전파 손실도 줄어듦. 쉽게 말해 관측을 더 정확하게 보내서 잘못된 context에 덜 의존하게 만드는 것.

**3. 한계: 전력이 소용없는 경우**
blockage처럼 수십 dB가 빠지는 deep fade에서는 최대 전력으로도 $R_j \le R_{\max}$를 맞추지 못할 수 있음. 또 $L_c$가 길면 그 상태가 여러 unit 동안 이어짐. 이때 전력을 올리면 소모만 커지고 효과는 없음. 그래서 최적 정책은 "outage면 무조건 올린다"가 아니라, 다음처럼 구간을 나누는 형태가 될 가능성이 높음.

- **회복 가능한 fade에서는 올림.**
- **회복 불가능한 blockage 중에는 아끼다가, 끝난 직후의 unit에 집중.**

전력 말고도 전파를 줄이는 수단은 있음. 예를 들어 수신기에서 concealed 토큰을 $\Gamma_{i\ell}$로 가려 attention이 참고하지 않게 하는 방법이나, 재전송하는 방법. 그래서 연구로는 "전력만으로 얼마나 줄일 수 있는가"를 이런 수단들과 비교하는 구도도 생각해볼 것.

----
# 2. Outage가 cache를 통해 전파되는 손실의 수학적 계산

### 1-1. Outage 사건

$$O_j = \{R_j > R_{\max}\} = \left\{\lvert h_j\rvert^2 < \frac{N_0}{P_j R_{\max}}\right\}$$

여기서 $P_j$는 unit $j$의 송신 전력. 나중에 6단계에서 최적화 변수가 됨.

### 1-2. Outage가 났을 때 memory에 들어가는 것

논문에 따르면 outage가 나면 복원을 건너뛰고, 대체 latent $\tilde{X}_j$를 concealed로 표시해 memory에 넣음. 그런데 $\tilde{X}_j$가 무엇인지는 논문에 정의되어 있지 않으므로 우리가 정해야 함.

(a) 직전 unit의 복원값 $\hat{X}_{j-1}$을 그대로 반복. 재생 쪽 fallback(직전 프레임 반복)과 일관적.
(b) 0 벡터 또는 평균 latent.

어느 쪽을 고르느냐에 따라 섭동(purterbation)의 크기가 달라짐.
$\to$(a) "$\hat{X}_{j-1}$을 그대로 반복" 선택.

### 1-3. 비교 기준(reference)

손실은 "outage가 없었다면"과 비교해야 함. 기준 memory $\mathcal{M}_k$를 만드는 $X_j$의 후보는 두 가지.

이상적 기준: 원본 $X_j$. 분석이 깔끔.
현실적 기준: $R_j \le R_{\max}$였을 때의 정상 복원값.

$\to$ "$R_j \le R_{\max}$였을 때의 정상 복원값" 선택

### 1-4. Cache 섭동

층 $b$, head별로 다음과 같이 둠.

$$\delta K_\ell = K^c_\ell - K_\ell,\qquad \delta V_\ell = V^c_\ell - V_\ell,\qquad \ell \in \mathcal{J}_j$$

여기서 $\mathcal{J}_j$는 unit $j$의 cache 토큰 집합. 논문의 $\mathcal{J}_j$처럼 $j+1, \dots, k-1$의 의존 토큰까지 넣는 것은 3단계의 몫.

참고: frozen 모델에는 신뢰도 표시를 받는 입력이 없음. 그래서 concealed 토큰도 정상 토큰과 똑같이 attention을 받음. 대안으로 $\Gamma_{i\ell} = -\infty$로 아예 가리는 경우를 따로 비교할 수 있음. 이 경우 섭동은 "틀린 값"이 아니라 "토큰 제거"가 됨.


### Softmax 식 분석
식 (13): $$a_{i\ell} = \text{softmax}_\ell\left(\frac{Q_i^\top K_\ell}{\sqrt{d_h}} + \Gamma_{i\ell}\right), \quad H_i = \sum_\ell a_{i\ell}V_\ell \tag{13}$$

->$\downarrow$<-

$$g_\ell = \frac{Q_i^\top K_\ell}{\sqrt{d_h}} + \Gamma_{i\ell} \qquad \text{(logit: 토큰 } \ell \text{에 대한 점수)}$$
$$a_{i\ell} = \frac{e^{g_\ell}}{\sum_m e^{g_m}} \qquad \text{(softmax: 점수를 비율로 변환)}$$
$$H_i = \sum_\ell a_{i\ell}\,V_\ell \qquad \text{(비율대로 내용을 섞음)}$$

$g_{l}$ : attention logit 

| 구분 | 기호 | 이유 |
| --- | --- | --- |
|  고정  |  현재 상태 $z_{k}\left(\tau\right)$<br> flow 좌표 $\tau$  |    |
|  고정  |  $Q_i$, $\Gamma_{i\ell}$  | 현재 토큰에서 나오므로 cache와 무관, 미리 정해진 마스크    |
|  고정  |  현재 unit 토큰의 $K_\ell$, $V_\ell$  |  같은 $z_k(\tau)$에서 계산하므로 그대로  |
|  바뀜  | $\mathcal{J}_j$에 속한 cache 토큰의 $K_\ell$, $V_\ell$   |  unit $j$의 memory가 바뀌었기 때문  |


- 현재 상태 $z_k(\tau)$, flow 좌표 $\tau$, query $Q_i$, 마스크 $\Gamma_{i\ell}$은 고정.
- 바뀌는 것은 집합 $\mathcal{J}_j$에 속한 cache 토큰의 $K_\ell$, $V_\ell$뿐. $\mathcal{J}_j$는 unit $j$를 고치면 바뀌는 cache 토큰으로, $j+1, \dots, k-1$의 의존 토큰도 포함.
- 나머지 토큰의 $K$, $V$는 그대로.

### "현재 상태를 고정한다"는 가정의 의미
실제로는 memory가 바뀌면 flow 궤적 $z_k(\tau)$도 달라지고, 그러면 $Q_i$도 바뀜. 식 (24)는 이것을 일단 무시하고, 같은 입력에서 memory만 바꿨을 때 attention이 얼마나 바뀌는지만 봄. 궤적이 달라지는 효과는 나중에 Theorem 1이 Lipschitz 상수 $L_k$로 따로 처리함. 이렇게 "memory 효과"와 "궤적 효과"를 분리하는 것이 이 분석의 기본 구조.

여기서 현재 유닛 토큰의 $K_{\ell},V_{\ell}$은 구분하지 않음. 인덱스 $\ell$ 하나가 볼 수 있는 모든 토큰, 즉 cache 토큰 및 현재 unit 토큰을 모두 함께 훑음. 즉,

$$\ell \in \mathcal{C}_k \cup \mathcal{N}_k$$
- $\mathcal{C}_k$: cache 토큰 (이전 unit $j < k$, $\mathcal{M}_k$에 저장된  것)
- $\mathcal{N}_k$: 현재 unit $k$의 토큰
- $\mathcal{J}_j \subset \mathcal{C}_k$: cache 토큰 중 unit $j$ 때문에 값이 바뀌는 것

$$H_{i}+\delta H_{i}=\sum_{\ell}\left(a_{i\ell}+\delta a_{i\ell}\right)\left(V_{\ell}+\delta V_{\ell}\right)$$
$$\delta H_i = \underbrace{\sum_\ell a_{i\ell}\,\delta V_\ell}_{\text{(가) 내용 변화}} + \underbrace{\sum_\ell \delta a_{i\ell}\,V_\ell}_{\text{(나) 가중치 변화}} + \underbrace{\sum_\ell \delta a_{i\ell}\,\delta V_\ell}_{\text{(다) 둘의 곱}}$$

$Q_{i}$, $\Gamma_{i\ell}$은 고정이므로

$$
\delta g_{\ell}=\frac{Q_{i}^{\top}\delta K_{\ell}}{\sqrt{d_{h}}}
$$



---------------------------------------------------------
(임시 메모)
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

-------------------------------------------------
