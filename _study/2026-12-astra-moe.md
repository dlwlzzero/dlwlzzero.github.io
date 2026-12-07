---
title: "ASTRA-MoE: GPU-Augmenting In-Storage Acceleration for Long-Context Mixture-of-Expert Inference"
type: review
date: 2026-12-07
last_modified_at: 2026-12-07
---

## Problem
1. GPU-alone system에서 MoE 지원
   - data offloading
     - expert pool을 CPU DRAM이나 NVMe SSD에 일부 저장하는 방식
     - PCIe bus를 통해서 expert weight를 이동하는 latency 비용이 존재함
   - multi-GPU expert parallelism
     - 
3. 

## Ideas
