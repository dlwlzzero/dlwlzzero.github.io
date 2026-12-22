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
      - FG에 저장되어 있는 전하의 양을 구별하여 MLC,TLC,QLC,PLC(2,3,4,5bits/cell)와 같이 여러 bit를 저장할 수 있음
    - Charge Trapping: 전하를 SiN(질화규소) 같은 절연체의 여러 트랩 지점에 나눠 가두는 방식
- Flash Structure
  - NAND Flash: 직렬로 연결된 구조
    - Page: 같은 WL(Wordline)을 공유하는 가로 셀들의 집합
    - String: 같은 BL(Bitline)을 공유하는 세로 셀들의 집합
    - Block: 하나의 substrate를 공유하는 셀들의 집합
  - NOR Flash: 병렬로 연결된 구조, NAND에 비해 각 셀마다 Source Line과 WL을 연결해야 하므로 집적도가 떨어짐
- Basic flash operations
  - Read (Page granularity)
    - 
  - Programming (Page granularity)
    - (Cell) FG에 전하가 있는 상태이며, Gate에 강한 (+) 전압을 가하여 FG로 전하를 이동시킴 (logically 1->0)
    - (Flash Array) 동일 Page에서 선택된 셀에서의 WL(V_pgm), BL(0V) / 선택되지 않은 셀에서의 WL(V_pass), BL(V_cc)
  - Erase (Block granularity)
    - (Cell) FG에 전하가 없는 상태이며, Substrate에 강한 (+) 전압을 가하여 FG로부터 전하를 이동시킴 (logically 0->1)
    - (Flash Array) 동일 Block에서 선택된 셀에서의 WL(-), Sub(+) / 선택되지 않은 셀에서의 WL(+), Sub(+)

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
