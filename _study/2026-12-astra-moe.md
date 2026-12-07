---
title: "ASTRA-MoE: GPU-Augmenting In-Storage Acceleration for Long-Context Mixture-of-Expert Inference"
type: review
date: 2026-12-07
last_modified_at: 2026-12-07
---

## Problem: Support long-context MoE inference on GPU-alone system
- data offloading
  - expert pool을 CPU DRAM이나 NVMe SSD에 일부 저장하는 방식
  - PCIe bus를 통해서 expert weight를 이동하는 latency 비용이 존재함
- multi-GPU expert parallelism
  - distributes the static experts across a cluster's aggregate HBM
  - (+): avoids PCIe bottlenecks
  - (-): the expanding KV cache leads to OOM failures and severe workload imbalance (MoE stall) due to a small set of heavily-routed(hot) experts 

## Ideas: improving GPU efficiency by placing a small amount of compute placed inside the SSD
- Related Works (near-memory design): MoNDE, HD-MoE
- Built around a conventional NVMe SSD

## Appendix
- FTL (Flash Translation Layer, 플래시 변환 계층)
  - OS가 보내는 논리 주소 
