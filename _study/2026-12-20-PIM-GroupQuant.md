---
title: "Cost-Effective Extension of DRAM-PIM for Group-Wise LLM Quantization"
type: review
date: 2026-12-20
last_modified_at: 2026-12-20
---

## Problem
- 현재의 PIM 구조가 quantized weights를 처리하는 데 overhead가 존재함
- 

## Ideas
- zeroing zero-offsets
  - simplifies dequantization
- INT2FP converter
  - predefined scale 값을 사용해서 INT4를 FP16으로 변환하는 것
- scale cascading
  - INT2FP converter에서의 predefined scale 값으로 common scale을 사용하여 GWQ에서 group마다 scale conversion하는 overhead를 우회하고, 고정된 scale에 의한 오차는 나중에 scale cascading으로 해결함 (TODO. 수식 분석 한 번 더 해볼 것)
  - s'(common scale)은 1/2048로 experimental하게 결정된 것 같음(TODO. 한 번 확인해볼 것)


## Terms
- pCH(pseudo channel)
  - HBM의 channel(128-bit)를 HBM2부터 64-bit의 pseudo channel 2개로 쪼개면서 도입된 개념. 
  - cmd/addr bus는 공유하되 데이터 bus/bank는 반씩 나눠 갖는 방식
- sweet spot
  - 여러 요소가 서로 trade-off 관계에 있을 때 전체적으로 가장 균형이 좋은 지점(최적점)을 의미함

## References
- [Prior research, Optional] https://dtl.yonsei.ac.kr/docs/International_Journal/%5B2021%5D%5BIEEE_ESL%5D%5BQuant-PIMAn%20Energy-efficient%20Processing-in-memory%20Accelerator%20for%20Layer-wise%20Quantized%20Neural%20Networks%5D.pdf