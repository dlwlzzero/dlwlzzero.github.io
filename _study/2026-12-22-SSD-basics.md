---
title: "SSD의 동작 원리와 구조"
type: note
date: 2026-12-22
last_modified_at: 2026-12-22
---

## Components of SSD
- Cell (MOS transistor)
  - Cell에 전하를 저장하는 방식
    - FGT (Floating Gate Transistor): 절연체로 감싸져 있는 Poly-Si 층에 전하를 저장하는 방식
    - Charge Trapping: 전하를 질화규소 같은 절연체의 여러 트랩 지점에 나눠 가두는 방식
  - SLC(1bit/cell)에서 MLC,TLC,QLC,PLC(5bits/cell)로 하나의 cell당 저장할 수 있는 bit의 수가 증가함
- Flash Structure
  - NAND Flash: 직렬로 연결된 구조
    - Page: 같은 WL(Wordline)을 공유하는 가로 셀들의 집합
    - String: 같은 BL(Bitline)을 공유하는 세로 셀들의 집합
  - NOR Flash: 병렬로 연결된 구조, NAND에 비해 각 셀마다 Source Line과 WL을 연결해야 하므로 집적도가 떨어짐
- Basic flash operations
  - Read (Page granularity)
    - 
  - Programming (Page granularity)    
  - Erase (Block granularity)

## Host interface protocols
- SATA (Serial ATA)
- NVMe (Nono-Volatile Memory Express)

## Challenges
- reliability degradation
- endurance limitations
- latency variations
- security threats

## Optimization Techniques
- Error Correction mechanism
  -LDPC(low-density parity-check) code
- FTL(flash translation layer) enhancements
  - BER/GuardedErase
- new SSD architecture
- ZNS(zoned namespace)/FDP(flexible data placement)

## References
- [Survey Paper, DONE] https://arxiv.org/pdf/2507.10573
