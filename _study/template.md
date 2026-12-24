https://dl.acm.org/doi/pdf/10.1145/3779212.3790119

3줄 요약:
What? On-device에서 long-context LLM을 처리할 때, attention에 해당하는 부분을 SSD 외부의 NSP로 처리하겠다. 
Why? Long-context LLM을 offline inference하기에 memory-constraint  & offloading-based batched inference 시 KV cache memory-bound
How?  기성품(SmartSSD)의 FPGA에 custom 가속기를 구현하여 KV cache 관련 연산들을 수행할 수 있도록 구현
Motivation
i) Limitation of offline inference:

→ Long-context inference에서 KV cache가 전체 system memory에서 차지하는 비중이 압도적임

    → 일반적인 host memory 용량을 초과함

ii) Limitation of offloading-based batched inference:

→ Long-context inference에서 KV cache 전송 시간이 전체 실행시간의 60% 이상 차지함

    → 가중치 전송이 차지하는 비중이 줄어들어 기존 배칭(batching) 전략의 이점을 감소시킴

iii) Challenges of ANS(Attention Near Storage):

→ performance 병목이 SSD↔host 간의 I/O에서 SSD↔FPGA 간의 I/O로 이동함

→ host(CPU/GPU)는 QKV projection과 MLP 연산만 수행하므로 severely underutilized됨 

Proposed Methodology: HILOS
i) Full System Integration: 

→ User-level Design Flow (accelerator customization)

    → HLS(high-level synthesis)를 사용하여 accelerator FPGA design

    → lm-evaluation-harness를 사용해서 design된 accelerator에 대해 LLM benchmark를 수행 가능

→ Middleware Layer (HILOS)

→ Hardware Testbed:16개의 (SmartSSD + accelerator)로 구성되어 있음

ii) Cooperative X-Cache:

→ input activation X를 GPU쪽에 𝛼만큼만 caching해두고, 1-𝛼 부분은 SSD에 KV caching함 (𝛼: the fraction of batches)

    → 이렇게 하면 attention을 NSP와 GPU에서 분할 수행하여 GPU utilization을 높일 수 있음

→ 𝛼은 I/O Analysis에 의해 2𝐵PCI/(𝐵SSD +𝐵PCI)로 근사할 수 있음

    → X-cache가 도입되면서, (1) NSP→GPU로 X cache transferring time (2) GPU KV cache recompute time (3) Read X & KV cache from SSD 항목이 고려가 되어야 함

iii) Delayed KV Cache Writeback:

→ host memory에 buffer를 배치하여 accelerator의 off-chip memory에 directly write함

    → SSD를 경유하지 않아, KV cache의 write latency를 줄일 수 있음 

→ QK^T 연산을 미리 host에서 진행하여 result와 V만 accelerator에 내려보냄으로써 전송량을 줄임

    → KV cache들은 spill interval 이후에 SSD에 저장됨 (spill interval = 4KiB/256 bytes = 4096/256 = 16)

    → decode phase에서 SSD로 저장되는 KV cache의 size가 4KiB(SSD access granularity)보다 작으므로 비효율적

iv) Attention Accelerator Architecture:

→ temporal architecture (같은 연산 유닛을 반복해서 재사용하는 구조)

    → Two-pass softmax: local minimum 찾는 로직과 normalization 로직을 분리함

    → GEMV with Online Transpose: in-place transposition of K

    → Native Support for Attention Variants: GQA와 같은 attention variants를 지원함

Evaluation Setup
i) Workloads:

ii) Baseline:
iii) System Config:

iv) Baseline:
Results
