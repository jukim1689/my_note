---
title: 논문 코멘트 2번(Impact of Deep Fading)
category: Flow Matching/Flow Matching Based Wireless Video Transmission With Late Information Integration
tags: []
status: 정리중
source: 
created: 2026-12-21T02:43:00.772Z
updated: 2026-12-21T07:37:03.833Z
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
