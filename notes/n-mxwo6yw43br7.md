---
title: 논문 코멘트 2번(Impact of Deep Fading)
category: Flow Matching/Flow Matching Based Wireless Video Transmission With Late Information Integration
tags: []
status: 정리중
source: 
created: 2026-12-21T02:43:00.772Z
updated: 2026-12-21T02:52:31.333Z
---

실제 slow fading 채널에서는 coherence time에 따라 여러 video unit에 걸쳐 deep fading(blockage)가 생기고, 이것이 outage를 일으켜 보수적인 전력 조절이 필요함.

### 1. Outage는 concealment의 또 다른 원인
deep fading이 오면 $\left|h_{j}\right|^2$이 작아지고, $R_{j}=\frac{N_0}{P_{tx}\left|h_{j}\right|^2}$가 $R_{\max}$를 넘어 decoding outage가 됨(논문 4.1에서 $R_{k}\leq R_{\max}$일 때만 복원)

하지만, 이러한 outage는 관측 자체가 안좋은 것이라 기다려도 고칠 데이터가 오지 않음.


