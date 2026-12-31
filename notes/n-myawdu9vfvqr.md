---
title: 세미나 후 메모
category: Flow Matching/Flow Matching Based Wireless Video Transmission With Late Information Integration
tags: []
status: 정리중
source: 
created: 2026-12-31T01:41:04.771Z
updated: 2026-12-31T01:41:04.771Z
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
