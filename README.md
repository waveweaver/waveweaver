<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Harsha Guntaka: AI/ML Engineer | On-device ML, LLMs and wireless AI" width="100%" />
</picture>

## ✦ About

I'm an AI/ML engineer with a background in wireless networks. I train, compress and deploy ML models that predict how 5G and Open RAN networks behave: forecasting with time series foundation models, reinforcement learning for RAN slicing, beam prediction, and small models that run on a phone in microseconds. I quantize and benchmark LLMs for on-device inference, and build LLM agents and RAG pipelines with the evaluations that prove they work. Every project reports results against simple baselines, including the ones where the model does not win.

At Airspan Networks I build AI products for network incident investigation with LangGraph agents and RAG; evaluation-led fixes raised agent task completion from **82% to 94%**. Over **4+ years** I've shipped AI tools, event pipelines and diagnostic interfaces across Python, TypeScript, PostgreSQL and AWS.

## ✦ Selected AI/ML work

| Project | What it does | Result | Stack |
|---------|-------------|--------|-------|
| [on-device-llm](https://github.com/waveweaver/on-device-llm) | 18 llama.cpp quantizations of Qwen2.5-0.5B scored by KL divergence from fp16, throughput, time to first token and memory | Importance matrix cuts KL divergence by **13-30%**; Q4_K_M + imatrix: **469 MiB**, **45 tok/s** on 4 CPU threads, KLD **0.027** | llama.cpp, GGUF, Python |
| [on-device-wireless-intelligence](https://github.com/waveweaver/on-device-wireless-intelligence) | Phone-side 5G link prediction from radio KPIs: next-5 s throughput, drop warning, driving vs static | **-22%** MAE vs last value; drop-warning PR-AUC **0.42 vs 0.22**; MLP runs in **3.8 µs** in a header-only C++ runtime | PyTorch, scikit-learn, ONNX, C++ |
| [telecom-timeseries-forecasting](https://github.com/waveweaver/telecom-timeseries-forecasting) | 5G testbed KPI forecasting with Chronos-2 (zero-shot, covariates, LoRA) vs baselines; reproduction of the TelecomTS benchmark | LoRA-tuned Chronos-2 **-27%** MASE on traffic volume; found the upstream split leaks time (**84%** of test chunks adjacent to training) | PyTorch, Chronos-2, LoRA |
| [oran-rl-optimization](https://github.com/waveweaver/oran-rl-optimization) | RAN slicing control on replayed Colosseum data: reproduction of the released COMMAG DRL agents, then PPO/DQN vs bandits | Found **2 input bugs** in the released agents; Thompson sampling regret **241** vs PPO 1,251 and DQN 3,609 | Stable-Baselines3, TensorFlow, Python |
| [cpp-ml-inference-runtime](https://github.com/waveweaver/cpp-ml-inference-runtime) | C++20 CPU inference runtime: AVX2/FMA and int8 GEMM kernels, graph executor with memory planner, ONNX converter | **137.6 GFLOP/s** GEMM on 4 threads; int8 **2.5x** faster on a memory-bound MLP; planner saves **67%** of activation memory | C++20, AVX2, ONNX Runtime |
| [wireless-beam-prediction](https://github.com/waveweaver/wireless-beam-prediction) | Beam selection for a 32-antenna base station from ray-traced DeepMIMO channels, evaluated on unseen map tiles | Beam sweep cut from **64 to 11** measurements for about **1 dB** of loss | scikit-learn, DeepMIMO |
| [ran-ml-prediction](https://github.com/waveweaver/ran-ml-prediction) | Throughput forecasting, traffic classification and anomaly detection on Open RAN KPIs with leakage-safe splits | XGBoost **-24%** MAE vs persistence, explained with SHAP | XGBoost, scikit-learn, SHAP |
| Network Investigation Workspace (Airspan) | AI product for incident investigation, evidence retrieval and saved findings | Weekly active usage **38% to 71%**; task completion **82% to 94%** | LangGraph, RAG, Python, FastAPI, React, AWS |

<details>
<summary>More ML and systems for wireless</summary>

- [cpp-intelligent-scheduler](https://github.com/waveweaver/cpp-intelligent-scheduler): C++20 5G MAC scheduler simulator with a learned 161-parameter policy trained by the cross-entropy method; fused fp32 inference is **2.5x** faster than the naive path.
- [oran-kpi-analytics](https://github.com/waveweaver/oran-kpi-analytics): **65.3 million** O-RAN KPI reports ingested with DuckDB, data-quality checks, and paired statistical tests of scheduling policies.
- [sdr-rf-intelligence-toolkit](https://github.com/waveweaver/sdr-rf-intelligence-toolkit): OFDM sync and EVM, CFAR detection, cumulant modulation classification, SigMF I/O and PTP timing analysis, validated on synthetic signals with known impairments.

</details>

## ✦ Experience

| Period | Role | Company | Highlights |
|--------|------|---------|------------|
| *Sep 2024 – Present* | Software Engineer, AI Product Engineering | Airspan Networks | Built LangGraph agents and RAG for network incident investigation; weekly active usage **38% to 71%**, task completion **82% to 94%**. |
| *Dec 2021 – Aug 2023* | Member of Technical Staff, Backend Systems | Rakuten Symphony | Reduced p95 API latency from **800ms to 310ms** on Infrastructure Investigation Dashboard. |

## ✦ Credentials

### Education
- **M.S. Computer Science**, University of Bridgeport, CT – *August 2024*
- **B.Tech. Electronics & Communication Engineering**, Amity University, India – *2021*

### Certifications
- **Advanced Certificate in Data Science**, IIIT Bangalore – *2022–2023*

## ✦ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,cpp,ts,react,fastapi,postgres,redis,aws,docker,githubactions&theme=dark&perline=8" alt="py, pytorch, tensorflow, sklearn, cpp, ts, react, fastapi, postgres, redis, aws, docker, githubactions" />
</p>

<p align="center"><a href="mailto:harsha.guntaka31@gmail.com"><b>Email</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/harshaguntaka/"><b>LinkedIn</b></a> &nbsp;·&nbsp; <a href="https://github.com/waveweaver"><b>GitHub</b></a></p>

## ✦ Projects

**On-device ML and LLMs**

- [on-device-llm](https://github.com/waveweaver/on-device-llm) — Small LLM on a laptop CPU with llama.cpp: 18 quantizations of Qwen2.5-0.5B scored by KL divergence, throughput, time to first token and memory.
- [on-device-wireless-intelligence](https://github.com/waveweaver/on-device-wireless-intelligence) — On-device 5G link prediction from phone KPIs, with ONNX int8 export and a 4 µs header-only C++ runtime.
- [cpp-ml-inference-runtime](https://github.com/waveweaver/cpp-ml-inference-runtime) — C++20 CPU inference runtime: AVX2/FMA and int8 GEMM kernels, memory planner, ONNX converter, benchmarked against ONNX Runtime.

**ML for wireless and Open RAN**

- [telecom-timeseries-forecasting](https://github.com/waveweaver/telecom-timeseries-forecasting) — Forecasting 5G testbed KPIs with Chronos-2 foundation models (zero-shot, covariates, LoRA) vs baselines.
- [oran-rl-optimization](https://github.com/waveweaver/oran-rl-optimization) — RAN slicing control: reproduction of the COMMAG DRL agents and an RL vs bandit comparison.
- [wireless-beam-prediction](https://github.com/waveweaver/wireless-beam-prediction) — Position-aided beam prediction and shorter beam sweeps on DeepMIMO ray-traced channels.
- [ran-ml-prediction](https://github.com/waveweaver/ran-ml-prediction) — Throughput forecasting, traffic classification and anomaly detection on O-RAN KPIs.
- [cpp-intelligent-scheduler](https://github.com/waveweaver/cpp-intelligent-scheduler) — C++20 5G MAC scheduler simulator with a learned MLP policy and fp32/int8 inference.
- [oran-kpi-analytics](https://github.com/waveweaver/oran-kpi-analytics) — Open RAN slice KPI analytics on 65M Colosseum reports with DuckDB and paired statistical tests.
- [sdr-rf-intelligence-toolkit](https://github.com/waveweaver/sdr-rf-intelligence-toolkit) — SDR and RF signal analysis: OFDM sync and EVM, CFAR, modulation classification, SigMF, PTP timing.

**AI agents and RAG**

- [3gpp-rag](https://github.com/waveweaver/3gpp-rag) — Standards Q&A over 3GPP specifications with hybrid BM25 + ChromaDB retrieval fused by Reciprocal Rank Fusion and a local LLM.
- [rag-fundamentals-lab](https://github.com/waveweaver/rag-fundamentals-lab) — Parsers, chunkers, vector stores and end-to-end RAG demos covering each stage of a retrieval-augmented generation pipeline.
- [supportiq-analytics](https://github.com/waveweaver/supportiq-analytics) — AI-Powered Customer Support Analytics That Reduces Support Costs by 30%

**Backend and systems**

- [ratevault](https://github.com/waveweaver/ratevault) — A motor insurance quote engine with bitemporal rate tables, so any past quote reprices exactly using the rates and rules in force at the time, with a live…
- [gridboard](https://github.com/waveweaver/gridboard) — A real-time dispatch console for a grid operator that downsamples under backpressure and marks panels STALE instead of showing old data as live.
- [resumable](https://github.com/waveweaver/resumable) — Server-sent events with a real Last-Event-ID contract over a bounded replay buffer and an explicit GAP signal, so reconnecting clients never silently skip…
- [consentpath](https://github.com/waveweaver/consentpath) — A multi-site clinical trial enrolment app where authorisation lives in PostgreSQL row-level security policies, proved by a negative-authz test matrix over…
- [locksmith](https://github.com/waveweaver/locksmith) — A migration linter that parses PostgreSQL migration SQL and predicts how long each statement blocks writes, using the lock matrix for the target server version…
- [onespec](https://github.com/waveweaver/onespec) — One JSON Schema compiles into TypeScript types, client and server validators and PostgreSQL check constraints, with property-based tests proving all three…
- [lastknowngood](https://github.com/waveweaver/lastknowngood) — A backup recovery drill harness that measures real RTO and RPO by running restores and tests backup immutability by attempting deletion in a sealed lab.
- [blastgraph](https://github.com/waveweaver/blastgraph) — Cloud IAM analysis that builds a privilege graph and finds multi-hop escalation paths to crown-jewel resources, instead of listing over-permissive policies one…
- [erasure](https://github.com/waveweaver/erasure) — GDPR erasure driven by column-level lineage across multiple data stores, verified by an adversary that tries to re-identify the person who was just deleted.

**Forked projects** (forks of MIT-licensed [SlateGitOrg](https://github.com/SlateGitOrg) projects; the original authors are credited in each repository)

- [quantfrontier](https://github.com/waveweaver/quantfrontier) — Quality and latency trade-off of quantised models on downstream tasks.
- [modelcanary](https://github.com/waveweaver/modelcanary) — Shadow and canary rollout of ONNX models with sequential promote/rollback tests.
- [receiptlens](https://github.com/waveweaver/receiptlens) — Flutter receipt scanner with on-device OCR and TFLite categorisation.
- [judgeaudit](https://github.com/waveweaver/judgeaudit) — Bias and agreement audit of an LLM-as-judge, with bootstrap CIs.
- [labelbudget](https://github.com/waveweaver/labelbudget) — Active-learning benchmark: labels needed to reach a target accuracy vs random.
- [dagcache](https://github.com/waveweaver/dagcache) — Content-addressed, cached, parallel pipeline runner for reproducible ML workflows.
- [hierforecast](https://github.com/waveweaver/hierforecast) — Hierarchically reconciled energy demand forecasts scored on pinball loss.
- [asofrag](https://github.com/waveweaver/asofrag) — Date-aware RAG over versioned policy clauses, with a citation-validity eval.
- [falsehit](https://github.com/waveweaver/falsehit) — Semantic cache for LLM calls with a threshold fitted to bound false hits.
- [routeset](https://github.com/waveweaver/routeset) — LLM complaint routing with conformal prediction sets and per-class calibration.
