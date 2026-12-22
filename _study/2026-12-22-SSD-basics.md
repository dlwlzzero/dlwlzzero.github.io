---
title: "SSD의 동작 원리와 구조"
type: note
date: 2026-12-22
last_modified_at: 2026-12-22
---

## Components of SSD
- Flash Memory Array
  - (1) Flash Cell (MOS transistor)
    - Cell에 전하를 저장하는 방식
      - FGT (Floating Gate Transistor): 절연체로 감싸져 있는 Poly-Si 층에 전하를 저장하는 방식
        - FG에 저장되어 있는 전하의 양을 구별하여 MLC,TLC,QLC,PLC(2,3,4,5bits/cell)와 같이 여러 bit를 저장할 수 있음
      - Charge Trapping: 전하를 SiN(질화규소) 같은 절연체의 여러 트랩 지점에 나눠 가두는 방식
  - (2) Flash Array Structure
    - NAND Flash: 직렬로 연결된 구조
      - Page: 같은 WL(Wordline)을 공유하는 가로 셀들의 집합
      - String: 같은 BL(Bitline)을 공유하는 세로 셀들의 집합
      - Block: 하나의 substrate를 공유하는 셀들의 집합
    - NOR Flash: 병렬로 연결된 구조, NAND에 비해 각 셀마다 Source Line과 WL을 연결해야 하므로 집적도가 떨어짐
  - Flash operations
    - Read (Page granularity)
      - 목표 셀의 BL precharge 후, WL 활성화하여 sense amplifier를 사용하여 BL과 셀의 미세한 전압 차이를 증폭시켜 데이터를 확인함
    - Programming (Page granularity)
      - (Cell) FG에 전하가 있는 상태이며, Gate에 강한 (+) 전압을 가하여 FG로 전하를 이동시킴 (logically 1->0)
      - (Flash Array) 동일 Page에서 선택된 셀에서의 WL(V_pgm), BL(0V) / 선택되지 않은 셀에서의 WL(V_pass), BL(V_cc)
    - Erase (Block granularity)
      - (Cell) FG에 전하가 없는 상태이며, Substrate에 강한 (+) 전압을 가하여 FG로부터 전하를 이동시킴 (logically 0->1)
      - (Flash Array) 동일 Block에서 선택된 셀에서의 WL(-), Sub(+) / 선택되지 않은 셀에서의 WL(+), Sub(+)
- SSD Controllers
  - HIL(host-interface logic), FTL(flash translation layer), on-board DRAM, flash chip controllers로 구성됨
  - flash chip controllers에서는 SSD firmware algorithm이 동작함
    - Address mapping (host logical address <-> physical data location)
      - Block mapping, Page mapping, Hybrid mapping 방식이 존재함
    - Garbage Collection (용량이 부족해지면, 유효하지 않은 데이터를 찾아 정리하는 작업을 의미함)
      - greedy algorithm이 주로 사용됨
    - Wear Leveling (특정 block만 사용되지 않도록 P/E 횟수를 블록들 사이에 고르게 나누는 기)
      - Dynamic wear leveling 방식과 Static wear leveling 방식이 존재함
    - Error Correction Codes (데이터에 parity 정보를 덧붙여 읽기 중 발생한 비트 오류를 검출하고 정정하는 기술)
      - BCH(Bose-Chaudhuri-Hocquenghem)와 LDPC(low-density parity-check) 알고리즘이 존재함
    - Bad block management (고장 난 block을 검출하고, 격리하고, 교체함으로써 SSD의 가용성을 보장하는 방식)
  - DRAM Cache and Data Buffer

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
