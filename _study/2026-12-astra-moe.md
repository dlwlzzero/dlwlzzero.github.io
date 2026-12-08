---
title: "ASTRA-MoE: GPU-Augmenting In-Storage Acceleration for Long-Context Mixture-of-Expert Inference"
type: review
date: 2026-12-07
last_modified_at: 2026-12-07
---

## Problem: Support long-context MoE inference on current GPU-centric architectures
- Single-GPU (Data Offloading Bottleneck)
  - expert pool을 CPU DRAM이나 NVMe SSD에 일부 저장하는 방식
  - PCIe bus를 통해서 expert weight를 이동하는 latency 비용이 존재함
- Multi-GPU (Expert Parallelism Inefficiencies)
  - distributes the static experts across a cluster's aggregate HBM
  - (+): avoids PCIe bottlenecks
  - (-): the expanding KV cache leads to OOM failures and severe workload imbalance (MoE stall) due to a small set of heavily-routed(hot) experts 

## Ideas
- ASTRA-SSD: Augmenting a conventional SSD with only marginal structural changes and an edge-class Expert Processing Unit(EPU)
  - TEP(Tile-based Expert Processing)
- ASTRA-MoE: Orchestrating a hybrid execution model that keeps heavily-routed hot experts on the GPU and routes only the memory-bound cold tail to the SSD
  - THER(Temportal Hot-Expert Replacement)

## Appendix
- Related Works
  - MoNDE, HD-MoE (near-memory design + MoE)
  - MoE-Infinity (MoE decode speedup?)
- Terms
  - FTL (Flash Translation Layer, 플래시 변환 계층)
    - 파일 시스템과 SSD의 NAND Flash 사이에서 데이터를 읽고 쓸 수 있도록 논리 주소와 물리 영역의 주소를 Mapping 하는 역할을 수행하며, 내부적으로 STL, BML, LLD의 세 가지 요소
    - 파일 시스템(OS)는 섹터 단위인 반면, SSD는 페이지와 블록 단위의 주소를 가지는 것의 차이

## References
- https://performance.tistory.com/67
