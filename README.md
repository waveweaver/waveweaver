<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Harsha Guntaka: Wireless Systems &amp; Software Engineer | Python, C++, SQL | 5G NR, Open RAN | AI/ML" width="100%" />
</picture>

## ✦ About

**Wireless Systems & Software Engineer | Python, C++, SQL | 5G NR, Open RAN | AI/ML**

I write **Python, C++ and SQL**, and my background is electronics and communication engineering, so most of my work sits where software meets **LTE, 5G NR and Open RAN**. That covers RAN scheduling and slicing, beam management, RF signal processing, KPI data pipelines, and ML models small enough to run in microseconds in C++. I also build LLM agents, RAG and model evaluations, along with the backend services around them. Every project reports results against a simple baseline, including the ones where the model does not win.

I have **4+ years** of professional experience building backend systems and AI products:

- At **Rakuten Symphony** I built Python REST APIs, asynchronous workers and PostgreSQL event histories. Fixing SQL queries and indexes cut p95 API latency from **800 ms to 310 ms**.
- At **Airspan Networks** I build LangGraph agents and RAG for network incident investigation. Evaluation-led fixes raised agent task completion from **82% to 94%**.

## ✦ Skills

| Area | Skills |
|------|--------|
| Programming and software engineering | **Python**, **C++20**, **SQL**, TypeScript, CMake, GoogleTest, pytest |
| Databases and data engineering | PostgreSQL, DuckDB, query and index tuning, SQLite, data modeling, data-layer authorisation, schema migration analysis, event ingestion pipelines, Redis, pgvector |
| LTE, 5G NR and Open RAN | LTE MAC scheduling, 5G NR link KPIs, O-RAN KPIs and RAN slicing, beam management, 3GPP specifications, Colosseum datasets |
| Wireless, RF and DSP | OFDM timing and frequency sync, EVM, IQ imbalance, CFAR detection, modulation classification, SigMF, PTP timing, ray-traced MIMO channels (DeepMIMO) |
| Applied AI/ML | PyTorch, scikit-learn, XGBoost, deep learning, reinforcement learning (PPO, DQN, bandits), Chronos-2 forecasting, LoRA, SHAP, leakage-safe evaluation |
| LLMs, RAG and agents | LangGraph, tool calling, RAG, hybrid retrieval (BM25 + vector), ChromaDB, Ollama, LLM evaluation and calibration |
| Embedded intelligence and inference | C++ inference kernels (AVX2/FMA, int8), memory planning, ONNX Runtime, llama.cpp / GGUF quantization, latency and memory benchmarking |
| Backend and full stack | FastAPI, REST APIs, asynchronous workers, Server-Sent Events, React, TypeScript |
| Linux, containers and CI/CD | Linux, Docker, GitHub Actions, CI/CD, AWS |
| Integration and test automation | Integration and regression tests, automated release checks, property-based tests, incident diagnostics, latency profiling |

## ✦ Professional experience

| Period | Role | Company | Highlights |
|--------|------|---------|------------|
| *Sep 2024 – Present* | Software Engineer, AI Product Engineering | Airspan Networks | Python/FastAPI services, PostgreSQL data models and LangGraph agents with RAG for network incident investigation. Weekly active usage went from **38% to 71%** and task completion from **82% to 94%**. Releases ship on AWS with Docker, GitHub Actions and regression tests. |
| *Dec 2021 – Aug 2023* | Member of Technical Staff, Backend Systems | Rakuten Symphony | Python REST APIs and asynchronous workers for infrastructure event ingestion, with restart-safe processing on PostgreSQL. SQL query and index fixes cut p95 API latency from **800 ms to 310 ms**. |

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
  <img src="https://skillicons.dev/icons?i=py,cpp,postgres,cmake,linux,docker,githubactions,pytorch,sklearn,tensorflow,fastapi,aws,ts,react,redis&theme=dark&perline=8" alt="Python, C++, PostgreSQL, CMake, Linux, Docker, GitHub Actions, PyTorch, scikit-learn, TensorFlow, FastAPI, AWS, TypeScript, React, Redis" />
</p>

<p align="center"><a href="mailto:harsha.guntaka31@gmail.com"><b>Email</b></a> &nbsp;·&nbsp; <a href="https://harshaguntaka.com"><b>Website</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/harshaguntaka/"><b>LinkedIn</b></a> &nbsp;·&nbsp; <a href="https://github.com/waveweaver"><b>GitHub</b></a></p>
