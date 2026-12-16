<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Harsha Guntaka: Wireless Systems &amp; Software Engineer | Python, C++, SQL | 5G NR, Open RAN | AI/ML" width="100%" />
</picture>

## ✦ About

**Wireless Systems & Software Engineer | Python, C++, SQL | 5G NR, Open RAN | AI/ML**

I build **C and C++ protocol software** for **LTE, 5G NR and Open RAN**: MAC scheduling and HARQ, RLC and PDCP data paths, RRC and NGAP procedures, and real-time debugging on Linux. I have also integrated Qualcomm modems and tested them over emulated satellite (NTN) channels.

I have **4 years** of professional experience:

- At **Airspan Networks** I work on LTE and 5G RAN software. MAC scheduler work cut p95 queueing delay from **38 to 24 ms** at 80% sector load.
- At **Cloud Data Technologies** I integrated Qualcomm modems for LTE, 5G NR and NTN connectivity.
- At **Altiostar Networks (Rakuten Symphony)** I developed Open RAN L2/L3 software. A scheduler rewrite cut p99 UE selection time on ARM from **112 to 69 µs**.

Alongside C++, I use **Python and SQL** for KPI analysis and test automation. The projects below extend that into applied AI/ML, RAG over 3GPP specifications, databases and backend services.

## ✦ Skills

| Area | Skills |
|------|--------|
| Programming and real-time systems | **C**, **C++17/20**, **Python**, **SQL**, Bash, TypeScript, Linux, POSIX threads, multithreading, memory management, PREEMPT_RT |
| LTE, 5G NR and Open RAN | MAC scheduling, HARQ, RLC AM/UM, PDCP, RRC, NGAP, F1AP, QoS and DRBs, handover, CU/DU integration, RAN slicing and KPIs, 3GPP specifications |
| Modem, NTN and protocol debugging | Qualcomm modem integration, LEO/MEO/GEO channel emulation, AT commands, QXDM, Wireshark, TShark, GDB, perf, ftrace, VIAVI TM500 |
| RF and DSP | OFDM timing and frequency sync, EVM, IQ imbalance, CFAR detection, modulation classification, SigMF, PTP timing, ray-traced MIMO channels (DeepMIMO) |
| Embedded AI and inference | NVIDIA Jetson, Xilinx Zynq RFSoC, quantization, C++ inference kernels (AVX2/FMA, int8), ONNX Runtime, llama.cpp, latency and memory benchmarking |
| Applied AI/ML | PyTorch, scikit-learn, XGBoost, reinforcement learning (PPO, DQN, bandits), Chronos-2 forecasting, LoRA, SHAP, leakage-safe evaluation |
| LLMs and RAG | RAG, hybrid retrieval (BM25 + vector), ChromaDB, Ollama, LLM evaluation and calibration |
| Databases and data engineering | PostgreSQL, DuckDB, SQLite, Redis, data modeling, KPI ingestion pipelines, data-layer authorisation, schema migration analysis |
| Backend and full stack | FastAPI, REST APIs, Server-Sent Events, React, TypeScript |
| Testing, CI/CD and tools | GoogleTest, pytest, regression and soak testing, Jenkins, GitHub Actions, Docker, CMake, Git, Gerrit |

## ✦ Professional experience

| Period | Role | Company | Highlights |
|--------|------|---------|------------|
| *May 2025 – Present* | 4G/5G RAN Software Engineer (Contract) | Airspan Networks | C++ LTE MAC scheduling that cut p95 queueing delay from **38 to 24 ms**; HARQ fixes with zero skipped-grant recurrences over **10,000** reconnect cycles; RRC, RLC and PDCP defect fixes; DeepSig wireless ML models integrated on an NVIDIA Jetson. |
| *Sep 2024 – May 2025* | Modem Software Engineer | Cloud Data Technologies | Qualcomm modem software integration and debugging for LTE and 5G NR; NTN connectivity validated over emulated LEO, MEO and GEO channels with delay, Doppler and fading. |
| *Dec 2021 – Aug 2023* | Software Engineer, Open RAN L2/L3 | Altiostar Networks (Rakuten Symphony) | Real-time C++ MAC scheduling, with p99 UE selection on ARM cut from **112 to 69 µs**; RLC, PDCP, RRC and NGAP procedures; DU Layer 2 integration with PHY and CU; Python KPI analysis tools. |

## ✦ Portfolio research and learning projects

These are personal research and learning projects, separate from the professional work above. Each one reports its results against a baseline, and upstream code and data are credited in its ATTRIBUTION.md.

### Featured

| Project | What it does | Result | Stack |
|---------|-------------|--------|-------|
| [cpp-ml-inference-runtime](https://github.com/waveweaver/cpp-ml-inference-runtime) | C++20 CPU inference runtime: AVX2/FMA and int8 GEMM kernels, a graph executor with a memory planner, and an ONNX converter | **137.6 GFLOP/s** GEMM on 4 threads; int8 is **2.5x** faster on a memory-bound MLP; the planner saves **67%** of activation memory | C++20, AVX2, CMake, ONNX Runtime |
| [sdr-rf-intelligence-toolkit](https://github.com/waveweaver/sdr-rf-intelligence-toolkit) | IQ signal analysis: OFDM sync, EVM, IQ imbalance, CFAR interference detection, modulation classification, SigMF I/O and PTP timing | Averaging before CFAR detects tones **10-15 dB** weaker; measured false-alarm rates match the design within 95% intervals | Python, NumPy, DSP |
| [cpp-intelligent-scheduler](https://github.com/waveweaver/cpp-intelligent-scheduler) | C++20 MAC scheduler simulator (LTE numerology) with a learned 161-parameter policy | Fused fp32 inference runs **2.5x** faster than the naive path | C++20, CMake, GoogleTest |
| [wireless-beam-prediction](https://github.com/waveweaver/wireless-beam-prediction) | Beam selection for a 32-antenna base station from ray-traced DeepMIMO channels, evaluated on unseen map tiles | Beam sweep cut from **64 to 11** measurements for about **1 dB** of loss | Python, scikit-learn, DeepMIMO |
| [oran-rl-optimization](https://github.com/waveweaver/oran-rl-optimization) | RAN slicing control on replayed Colosseum data: a reproduction of the released COMMAG DRL agents, then PPO/DQN vs bandits | Found **2 input bugs** in the released agents; Thompson sampling regret **241** vs PPO 1,251 | Python, Stable-Baselines3, TensorFlow |
| [oran-kpi-analytics](https://github.com/waveweaver/oran-kpi-analytics) | Open RAN slice KPI analytics with SQL, data-quality checks and paired statistical tests of scheduling policies | **65.3 million** KPI reports ingested and queried | SQL, DuckDB, Python |
| [on-device-wireless-intelligence](https://github.com/waveweaver/on-device-wireless-intelligence) | 5G link prediction from phone-logged radio KPIs (offline replay on a PC): next-5 s throughput and drop warning | **-22%** MAE vs last value; the MLP runs in **3.8 µs** in a header-only C++ runtime | PyTorch, ONNX, C++ |
| [3gpp-rag](https://github.com/waveweaver/3gpp-rag) | Standards Q&A over 3GPP specifications with hybrid BM25 + vector retrieval and a local LLM | OTel-Embedding-600M beats BM25 at clause retrieval (MRR@10 **0.735 vs 0.516**) | Python, ChromaDB, Ollama |

### Wireless, RAN and RF systems

- [wireless-beam-prediction](https://github.com/waveweaver/wireless-beam-prediction): position-aided beam prediction and shorter beam sweeps on DeepMIMO ray-traced channels.
- [sdr-rf-intelligence-toolkit](https://github.com/waveweaver/sdr-rf-intelligence-toolkit): SDR and RF signal analysis covering OFDM sync and EVM, CFAR, modulation classification, SigMF and PTP timing.
- [cpp-intelligent-scheduler](https://github.com/waveweaver/cpp-intelligent-scheduler): C++20 MAC scheduler simulator (LTE numerology) with a learned MLP policy and fp32/int8 inference.
- [oran-rl-optimization](https://github.com/waveweaver/oran-rl-optimization): RAN slicing control, with a reproduction of the COMMAG DRL agents and an RL vs bandit comparison.
- [oran-kpi-analytics](https://github.com/waveweaver/oran-kpi-analytics): Open RAN slice KPI analytics on 65M Colosseum reports with DuckDB and paired statistical tests.

### C++ and embedded inference

- [cpp-ml-inference-runtime](https://github.com/waveweaver/cpp-ml-inference-runtime): C++20 CPU inference runtime with AVX2/FMA and int8 GEMM kernels, a memory planner and an ONNX converter, benchmarked against ONNX Runtime.
- [on-device-llm](https://github.com/waveweaver/on-device-llm): a small LLM on a laptop CPU with llama.cpp. 18 quantizations of Qwen2.5-0.5B are scored by KL divergence, throughput, time to first token and memory.

### Applied ML for networks

- [on-device-wireless-intelligence](https://github.com/waveweaver/on-device-wireless-intelligence): 5G link prediction from phone-logged KPIs, replayed offline on a PC, with int8 ONNX export and a 4 µs (laptop CPU) header-only C++ runtime.
- [telecom-timeseries-forecasting](https://github.com/waveweaver/telecom-timeseries-forecasting): forecasting 5G testbed KPIs with Chronos-2 foundation models (zero-shot, covariates, LoRA) against baselines.
- [ran-ml-prediction](https://github.com/waveweaver/ran-ml-prediction): throughput forecasting, traffic classification and anomaly detection on O-RAN KPIs.

### LLMs, RAG and evaluation

- [3gpp-rag](https://github.com/waveweaver/3gpp-rag): standards Q&A over 3GPP specifications with hybrid BM25 + ChromaDB retrieval and a local LLM. In a clause-level benchmark, OTel-Embedding-600M beats BM25 (MRR@10 0.735 vs 0.516), and release filtering removes all wrong-release hits.
- [telecom-llm-evaluation](https://github.com/waveweaver/telecom-llm-evaluation): six small LLMs on 3,096 GSMA Open Telco questions, with paired tests and calibration. The telecom-tuned Llama-3.2-1B scores 15–24 points below its parent, and Qwen2.5-1.5B is best on every benchmark.
- [rag-fundamentals-lab](https://github.com/waveweaver/rag-fundamentals-lab): parsers, chunkers, vector stores and end-to-end RAG demos covering each stage of a retrieval-augmented generation pipeline.

### Databases and data systems

- [locksmith](https://github.com/waveweaver/locksmith): a migration linter that parses PostgreSQL migration SQL and predicts how long each statement blocks writes.
- [consentpath](https://github.com/waveweaver/consentpath): clinical-trial enrolment where the data layer enforces authorisation through security views keyed on session claims, proved by a negative-authz test matrix.
- [onespec](https://github.com/waveweaver/onespec): one JSON Schema compiled into TypeScript types, validators and SQL CHECK constraints, with property-based parity tests.
- [ratevault](https://github.com/waveweaver/ratevault): a quote engine with bitemporal rate tables, so any past quote reprices exactly.
- [erasure](https://github.com/waveweaver/erasure): GDPR erasure driven by column-level lineage across data stores, verified by a re-identification attack.
- [lastknowngood](https://github.com/waveweaver/lastknowngood): backup recovery drills that measure real RTO and RPO and test backup immutability.

### Backend and full stack

- [resumable](https://github.com/waveweaver/resumable): server-sent events with a Last-Event-ID contract over a bounded replay buffer and an explicit gap signal.
- [gridboard](https://github.com/waveweaver/gridboard): a real-time dispatch console that downsamples under backpressure and marks stale panels.
- [blastgraph](https://github.com/waveweaver/blastgraph): cloud IAM analysis that builds a privilege graph and finds multi-hop escalation paths.
- [supportiq-analytics](https://github.com/waveweaver/supportiq-analytics): support ticket analytics with AI-assisted categorisation, sentiment tracking and a volume forecast.

## ✦ Credentials

### Education
- **M.S. Computer Science**, University of Bridgeport, CT – *August 2024*
- **B.Tech. Electronics & Communication Engineering**, Amity University, India – *2021*

### Certifications
- **Advanced Certificate in Data Science**, IIIT Bangalore – *2022–2023*

## ✦ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,c,py,linux,bash,cmake,jenkins,docker,githubactions,pytorch,sklearn,tensorflow,postgres,fastapi,redis,react&theme=dark&perline=8" alt="C++, C, Python, Linux, Bash, CMake, Jenkins, Docker, GitHub Actions, PyTorch, scikit-learn, TensorFlow, PostgreSQL, FastAPI, Redis, React" />
</p>

<p align="center"><a href="mailto:harsha.guntaka31@gmail.com"><b>Email</b></a> &nbsp;·&nbsp; <a href="https://harshaguntaka.com"><b>Website</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/harshaguntaka/"><b>LinkedIn</b></a> &nbsp;·&nbsp; <a href="https://github.com/waveweaver"><b>GitHub</b></a></p>
