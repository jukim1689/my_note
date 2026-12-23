---
title: 세미나용 메모(12.22)
category: Flow Matching/Flow Matching Based Wireless Video Transmission With Late Information Integration
tags: []
status: 정리중
source: 
created: 2026-12-22T14:58:46.048Z
updated: 2026-12-23T16:59:51.182Z
---

3번 적을것

 ① 3.1, 3.2 간단하게 설명
 ② 3.3 Flow matching 과정에 관해서 간단하게 설명
 ③ 3.4 메모리 Mk에 관한 설명과 어텐션 식에 대한 설명
 ④ deadline에 대해서 간단하게만 설명

4번 적을것

① 4.1 복원 시작할지 결정 조건 설명
② 4.2 fig 4(a)와 함께 설명
③ 4.3 각 비용 및 조건 설명
④ 4.4 알고리즘 설명

5번 적을것

① 5.1 어텐션 식에서 바뀌는 변화 설명, replay의 궤적 오차 상한 설명


실제 slow나 deep fading에 의해 outage가 발생하면 오차가 5번에서 적은 것보다 훨씬 크게 발생. 결국 feedback이 필요하며, feedback에서의 채널 상태에 따라 전력 수준을 조정하는 정책 문제가 될 것 같음.


# Slow fading·deep fading 환경, 문제점, 해결 방향 정리

논문에 있는 내용과 새로 세운 가정·해석은 구분해서 표시함.

---

# 1. Slow fading과 deep fading이 생기는 환경

## 1-1. Deep fading의 두 가지 원인

deep fading은 채널 이득 $\lvert h\rvert^2$이 평균보다 크게(보통 10~20 dB 이상) 떨어진 상태이다.

| 원인 | 현상 | 특징 |
|---|---|---|
| 다중경로 페이딩 (small-scale) | 여러 경로로 온 신호의 위상이 서로 상쇄됨 | 평균 전력은 그대로이고 순간값만 떨어짐. 위상이 조금만 바뀌어도 풀리므로 비교적 짧음 |
| Shadowing, blockage (large-scale) | 건물, 차량, 사람 몸 등이 경로를 가림 | 평균 전력 자체가 떨어짐. mmWave에서는 사람 몸 하나로 20~30 dB. 장애물이 지나갈 때까지 수백 ms ~ 수 초 지속 |

Rayleigh 채널에서는 $\lvert h\rvert^2 \sim \mathrm{Exp}(1)$이므로

$$\Pr(\lvert h\rvert^2 < x) = 1 - e^{-x} \approx x$$

10 dB 이상 떨어질 확률은 약 9.5%, 20 dB 이상은 약 1%로 드물지 않다.

## 1-2. "여러 unit에 걸친" fade가 되는 조건: 시간 척도

채널이 거의 그대로 유지되는 시간은 coherence time $T_c$이고, 이동 속도 $v$와 반송파 주파수 $f_c$로 정해진다. 다중경로 fade가 문턱값 $\rho$(rms 대비 비율) 아래에 머무는 평균 시간도 계산할 수 있다.

$$f_D = \frac{v f_c}{c},\qquad T_c \approx \frac{0.423}{f_D},\qquad \bar{t}_{\text{fade}} = \frac{e^{\rho^2} - 1}{\rho f_D\sqrt{2\pi}} \approx \frac{\rho}{f_D\sqrt{2\pi}}$$

이를 video unit 길이 $q_k\Delta$(실험 설정 기준 1초 안팎)와 비교하면 세 경우로 나뉜다.

| 조건 | 결과 |
|---|---|
| $T_c \ll q_k\Delta$ (fast fading) | unit 안에서 채널이 여러 번 바뀜. interleaving하면 fade가 일부 심볼에만 걸림 |
| $T_c \gtrsim q_k\Delta$ (slow fading) | unit 전체가 같은 $h_k$를 겪음. 논문의 block fading 모델. deep fade면 unit 전체가 outage |
| $T_c$가 여러 unit보다 김 | 연속한 여러 unit이 함께 outage. 교수님이 지적한 상황 |

- slow fading이 되기 쉬운 환경: 정지하거나 천천히 움직이는 사용자(원격 모니터링, 실내 영상 통화), 높은 주파수에서의 사람·차량 blockage
- 참고: unit 하나가 통째로 outage가 되려면 fade가 unit 길이 이상 지속되어야 한다. 따라서 unit 단위로 관측되는 outage는 이미 느린 fade만 걸러진 것이다.

## 1-3. 논문 설정과의 차이

- Section VI의 기본 설정은 영상 전체에 $h$ 하나를 쓴다. 처음 뽑힌 $h$가 나쁘면 전체가 나쁘고, 좋으면 전체가 좋다.
- 교수님 코멘트를 반영해 Table II에서 $L_c = 2, 1$(2 unit 또는 매 unit마다 $h$를 새로 뽑음)을 추가했지만, late-info 이득이 유지되는지만 확인했다.
- 즉 영상 중간에 deep fade가 와서 일부 unit만 outage가 나고, 그것이 다음 unit들로 전파되는 상황은 다루지 않았다.

---

# 2. Deep fading이 생겼을 때의 문제

## 2-1. Outage와 자기 손실

$$R_k = \frac{N_0}{P_{tx}\lvert h_k\rvert^2} > R_{\max} \tag{5}$$

이면 수신기는 복원을 건너뛰고 decoding outage로 처리한다. 재생 측에서는 직전 프레임을 반복하므로 outage unit 자체의 품질이 떨어진다(자기 손실). 장면 움직임이 크고 outage가 길수록 커지며, 연속 outage에서는 영상이 멈춘 것처럼 보인다.

## 2-2. Cache를 통한 전파 손실 (핵심 문제)

causal 생성 수신기는 unit $k$를 복원할 때 이전 unit들의 cache $\mathcal{M}_k$를 조건으로 쓴다. outage unit $j$는 대체 latent로 채워진 채(concealed) cache에 들어가고, 손실이 다음과 같이 이어진다.

1. **Attention**: 현재 토큰이 concealed 토큰의 틀린 $K$, $V$를 참고한다. 식 (24)에서 내용 오차(value 항)와 가중치 오차(key 항)가 생기며, 둘 다 현재 unit이 그 unit에 주는 attention 비율 $A_{\mathcal{J}}$에 비례한다. 섭동이 크면 logit 변화의 부호에 따라 attention이 틀린 토큰으로 끌려가거나 멀어진다.
2. **Velocity**: cache는 30개 층 모두에 있으므로 오차가 층마다 주입되고 누적되어 memory 민감도 $b_{k,j}(u)$가 된다.
3. **Flow 끝점**: 틀린 memory로 flow 전체를 진행하므로
$$\lVert\hat{X}^c_k - \hat{X}_k\rVert \le (1 - \tau^\star_k)\,\bar{b}\,e^{(1-\tau^\star_k)\bar{L}}$$
4. **Unit 사이 전파**: unit $k$의 복원 오차가 다시 cache가 되어 다음 unit으로 이어진다. 전파 비율 $\rho = G\,s\,\kappa < 1$이면 감쇠한다. Table I을 MSE로 환산하면 손실은 대부분 바로 다음 unit에 집중되는 것으로 보인다(추정).
5. **디코더 상태 경로**: concealed unit의 디코더 상태 $\xi^D_j$도 틀린 값이 되어, attention과 별개로 픽셀 단계에서 오차를 만든다.

## 2-3. 논문의 late repair로는 고칠 수 없음

Algorithm 1은 $R_j \le R_{\max}$일 때만 repair를 시도한다. late arrival은 좋은 관측이 늦게 오는 것이라 고칠 수 있지만, outage는 관측 자체가 나빠서 기다려도 고칠 데이터가 오지 않는다.

## 2-4. 연속 outage의 문제

blockage가 길면 window 안의 unit들이 모두 concealed로 채워질 수 있다. 그러면 fade가 끝난 뒤 첫 정상 unit은 참고할 정상 context가 거의 없는 상태로 복원된다.

## 2-5. 송신기가 대응할 수단이 없음

논문 설정에서 수신기는 완벽한 CSI를 갖지만, 송신기는 CSI가 없고 피드백도 없어 전력이 고정되어 있다. 따라서 fade 상황에 맞춰 전력을 바꿀 수 없다.

---

# 3. 해결 방향

## 3-1. 기본 틀: 피드백 기반 전력 조절 (새 가정)

의미 있는 전력 조절을 하려면 수신기에서 송신기로 가는 피드백이 필요하다. 논문에 없는 새 가정이며 다음을 명시해야 한다.

- 피드백 내용: outage 여부 1비트, $\lvert h_k\rvert^2$, 또는 필요 전력 $P^{\text{req}}_k$
- 피드백 지연: 몇 unit인지
- 비교 기준: 피드백이 없는 경우(논문과 같은 조건)

## 3-2. Fade의 판별: 회복 가능 여부로 정의

"채널이 얼마나 나쁜가"보다 최대 전력으로 outage를 막을 수 있는가로 나누는 것이 명확하다. 수신기는 $h_k$를 알므로 필요한 전력을 계산해 피드백할 수 있다.

$$P^{\text{req}}_k = \frac{N_0}{\lvert h_k\rvert^2 R_{\max}}$$

- $P^{\text{req}}_k \le P_{\max}$: 회복 가능한 fade
- $P^{\text{req}}_k > P_{\max}$: 회복 불가능한 fade (deep fade)

## 3-3. 상태별 정책

| 상태 (피드백 기준) | 송신 전력 | 수신 처리 | 근거 |
|---|---|---|---|
| 정상 | 기본 보수적 수준 | 정상 복원 | outage 예방 |
| 회복 가능한 fade | $P^{\text{req}}$에 여유를 더해 올림 | 정상 복원 | outage 예방 |
| 회복 불가능한 fade | 최소로 낮춤 (pilot만 유지) | concealment | 같은 $h$ 안에서 탈출이 매우 비쌈 |
| fade 종료 직후 첫 unit | 높임 | 정상 복원 | 전파 손실 완화 |

- 회복 불가능한 fade에서 전력을 낮추는 근거: 같은 $h$가 유지되는 동안 이미 outage가 났다는 것은 $\lvert h\rvert^2$이 작다는 정보이므로, 다음 unit의 outage 확률을 낮추기가 매우 어렵다.
$$\Pr(O_k \mid O_{k-1}) \approx \frac{P_{k-1}}{P_k}$$
outage 확률을 10%로 낮추려면 전력을 10배(10 dB) 올려야 한다.
- fade 종료 직후에 전력을 올리는 근거: 전파 손실은 $1 - \tau^\star_k = \sqrt{R_k}/(1 + \sqrt{R_k})$에 비례해 커진다. 전력을 올리면 $\tau^\star_k$가 1에 가까워지고, 틀린 memory로 진행하는 flow 구간이 짧아진다.
- pilot을 유지하는 이유: 낮은 전력이라도 매 unit pilot이 전달되므로, 수신기가 fade 종료를 확인해 알려 줄 수 있다. 그래서 fade 길이를 미리 추정할 필요가 없다.

## 3-4. 지속 시간을 모른다는 문제의 처리

fade가 시작된 순간에는 금방 끝날지 오래 갈지 알 수 없다. 이 불확실성은 다음처럼 다룬다.

1. **한 unit씩 결정**: "얼마나 갈까"가 아니라 "피드백 지연 동안 계속될까"만 판단한다. 틀렸을 때의 비용이 비대칭이다.
   - 낮췄는데 바로 끝난 경우: unit 하나(피드백 지연만큼)의 손실로 제한됨
   - 유지했는데 계속된 경우: 전력만 낭비되고 품질 손실은 없음
2. **지속될수록 종류를 추론**: fade를 "짧은 다중경로 fade"와 "긴 blockage"의 혼합으로 보면, 이미 $t$개 unit 동안 이어졌다는 사실로 blockage일 확률을 갱신할 수 있다.
$$\Pr(\text{blockage} \mid t) = \frac{\pi_B S_B(t)}{\pi_B S_B(t) + \pi_F S_F(t)}$$
따라서 처음 한두 unit은 전력을 유지하거나 중간 수준으로 두고, 지속되면 낮추는 정책이 자연스럽다.
3. **수신 신호로 단서 얻기**: 여러 pilot에 걸친 평균 전력이 떨어졌는지 보면 blockage(평균 하락)와 다중경로 fade(순간 하락)를 구분할 단서가 된다. 도플러 $f_D$를 알면 다중경로 fade의 예상 지속 시간도 계산할 수 있다.
4. **통계 학습**: outage 이력으로 Gilbert–Elliott 모델의 전이 확률을 센다. 평균 fade 길이는 $1/\hat{p}_{BG}$이다. 이 모델은 지속 시간과 무관하게 끝날 확률이 일정하다는 한계가 있으므로, 2번 효과까지 담으려면 3상태 모델이나 semi-Markov 모델로 확장한다.

## 3-5. 수신 측 보완

- **대체 latent 선택**: 직전 unit 반복은 그럴듯하지만 틀린 context가 되어 attention을 끌어당길 수 있다. 0이나 평균 latent는 내용 오차는 크지만 attention이 멀어질 수 있다. 어느 쪽이 나은지는 측정해야 한다.
- **Concealed 토큰 가리기**: $\Gamma_{i\ell} = -\infty$로 가리면 손실은 $A_{\mathcal{J}}(\bar{H}^{\text{rest}}_i - \bar{H}^{\mathcal{J}}_i)$가 된다. 틀린 정보를 막는 대신 맞는 정보도 잃는다. frozen 모델이 이런 입력을 학습 중에 보지 못했을 수 있다는 위험이 있다.

## 3-6. 논문 방법과의 결합: 미뤘다가 보내기

회복 불가능한 fade 동안의 unit 데이터를 버리지 않고 버퍼에 두었다가 fade가 끝난 뒤 보내면, 수신기 입장에서는 late information이 된다. 그러면 Algorithm 1로 concealed cache를 repair할 수 있어, "outage는 고칠 수 없다"는 한계를 송신 전략으로 우회한다.

## 3-7. 피드백 지연과 deadline

- **현재 unit의 deadline에는 직접 영향 없음**: 수신기는 피드백을 기다리지 않고 복원하므로 식 (16)~(18)은 그대로이다.
- **정보가 낡는 문제**: 직전 unit 정보를 쓰려면 $A_{k-1} + T_{fb} \le r_k$가 필요하다. 안 되면 $D$ unit 전 정보로 결정하게 되고, 그 사이 fade가 계속될 확률은 $(1 - p_{BG})^D$이다. 논문 Fig. 8의 평균 지연이 0.5~6초인 것을 보면 여러 unit 지연도 가능하다.
- **버퍼링은 deadline에 직접 영향**: 미룬 데이터가 쓸모 있으려면 식 (22)를 만족해야 하고, 그동안 뒤쪽 unit의 전송이 밀려 $A_k$가 늦어질 수 있다.
$$s + C_{hist}(j,k) + C_{active}(\tau_r) \le d^{play}_k \tag{22}$$

## 3-8. 최적화 문제로의 연결

교수님 코멘트 1번(전력 최소화)과 2번(outage 대응)을 하나로 묶으면

$$\min_{\{P_k\}}\ \sum_k n_k P_k \quad \text{s.t.}\quad \frac{1}{K}\sum_k \mathbb{E}[D_k] \le D_{\text{target}},\qquad f_k \le d^{play}_k$$

- 피드백이 없으면: 모든 unit에 같은 전력을 쓰는 1차원 문제. 전파 손실은 fade 경계에서만 생기므로 $1/L_c$에 비례한다.
- 피드백이 있으면: 상태(정상, 회복 가능, 회복 불가능, 종료 직후)에 따라 전력을 정하는 작은 Markov 결정 문제. 3-3의 표가 그 정책의 예상 구조이다.
- step 수 $N_k$를 함께 변수로 넣으면, 전력을 올린 만큼 step을 줄여 처리시간을 아낄 수 있어 deadline과도 연결된다.

---

# 4. 연구 설정으로 정해야 할 것

1. **채널 모델**: Jakes 상관($f_D$)을 따르는 fading과 Markov blockage, 또는 논문과 같은 block 모델($L_c$)
2. **송신기 정보**: 피드백 없음 / outage 1비트 / $P^{\text{req}}$ 피드백, 그리고 피드백 지연 $D$
3. **수신 처리**: 대체 latent 방식, 가리기 여부
4. **버퍼링 여부**: 미룬 데이터를 late repair에 쓸지
5. **비교 대상**: 고정 전력(논문), 단순 보수적 전력, 가리기, late repair
