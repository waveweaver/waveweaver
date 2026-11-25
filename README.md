<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Harsha Guntaka: Software Engineer | Full Stack AI Products | Agentic AI" width="100%" />
</picture>

## ✦ About

I'm an AI software engineer. I build LLM agent workflows with LangGraph and tool calling, RAG pipelines with inspectable citations, and the evaluations that prove they work, then ship them end to end across React/TypeScript interfaces, Python/FastAPI services, PostgreSQL and AWS. Over **4+ years**, I've shipped AI incident-investigation tools, event processing pipelines, and diagnostic interfaces; on Airspan's investigation workspace, evaluation-led fixes raised agent task completion from **82% to 94%**.

## ✦ Selected work

| Project | What it does | Impact | Stack |
|---------|-------------|--------|-------|
| Network Investigation Workspace | AI product for incident investigation, evidence retrieval, and saved findings | Increased weekly active usage from **38% to 71%** of enabled users; improved task completion from **82% to 94%** through retrieval and validation improvements | React, TypeScript, Python, FastAPI, PostgreSQL, LangGraph, AWS, Docker |
| agentops-sentinel | Supervisor/critique agent framework for support-ticket triage with tool-using sub-agents and a bounded self-critique loop | Step, budget and timeout guardrails with OpenTelemetry traces; **84** tests at **96%** coverage | Python, OpenTelemetry, Anthropic/OpenAI |
| agentgate | Policy-and-budget gateway between LLM agents and internal REST APIs | Fail-closed tool policies, Redis rate limits and cost budgets, audit log with replay; **81** tests at **99%** coverage | Python, FastAPI, Redis, PostgreSQL |
| contextforge | Docs answer bot that cites its sources and abstains when retrieval confidence is low | **0%** hallucination and **80%** accuracy on a 30-case eval, enforced in CI | TypeScript, Next.js, pgvector |
| driftguard-llm | RAG service with embedding-drift detection and LLM-as-judge scoring on its hot path | Catches silent quality regressions and flags documents for re-embedding | Python, FastAPI, Prometheus, Grafana |
| replayagent | Temporal-style durable execution runtime for LLM agents | Crashed workflows resume without repeating finished work; **156** tests at **95%** branch coverage | Python, SQLite |
| Infrastructure Investigation Dashboard | Web product for event visibility, diagnostics, and investigation workflows | Reduced p95 API latency from **800ms to 310ms** by fixing inefficient queries and missing indexes | Python, FastAPI, PostgreSQL, React, TypeScript, pytest |
| ratevault | Motor insurance quote engine with bitemporal rate tables for exact historical repricing | Live browser demo | TypeScript, NestJS, PostgreSQL, Redis, Docker |
| gridboard | Real-time dispatch console that downsamples under backpressure and marks stale data explicitly | Prevents silent data loss on reconnection with Redis streams and WebSocket backpressure handling | TypeScript, Next.js, Fastify, TimescaleDB, Redis, WebSockets |
| resumable | Server-sent events library with bounded replay buffer and explicit GAP signals | Reconnecting clients never silently skip events with Last-Event-ID contract | TypeScript, Fastify, React, Redis |
| consentpath | Multi-site clinical trial enrolment app with PostgreSQL row-level security | Authorization proved by negative-authz test matrix over every role, resource, and action | TypeScript, Remix, PostgreSQL, SQL, FHIR |

<details>
<summary>Network Investigation Workspace, in depth</summary>

Increased weekly active usage from **38% to 71%** of enabled users. Improved task completion from **82% to 94%**.

</details>

<details>
<summary>Infrastructure Investigation Dashboard, in depth</summary>

Reduced p95 API latency from **800ms to 310ms**.

</details>

## ✦ Experience

| Period | Role | Company | Highlights |
|--------|------|---------|------------|
| *Sep 2024 – Present* | Software Engineer, AI Product Engineering | Airspan Networks | Increased weekly active usage from **38% to 71%** and task completion from **82% to 94%** on Network Investigation Workspace. |
| *Dec 2021 – Aug 2023* | Member of Technical Staff, Backend Systems | Rakuten Symphony | Reduced p95 API latency from **800ms to 310ms** on Infrastructure Investigation Dashboard. |

## ✦ Credentials

### Education
- **M.S. Computer Science**, University of Bridgeport, CT – *August 2024*
- **B.Tech. Electronics & Communication Engineering**, Amity University, India – *2021*

### Certifications
- **Advanced Certificate in Data Science**, IIIT Bangalore – *2022–2023*

## ✦ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,html,css,react,fastapi,postgres,redis,aws,docker,githubactions&theme=dark&perline=8" alt="py, ts, js, html, css, react, fastapi, postgres, redis, aws, docker, githubactions" />
</p>

<p align="center"><a href="mailto:harsha.guntaka31@gmail.com"><b>Email</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/harshaguntaka/"><b>LinkedIn</b></a> &nbsp;·&nbsp; <a href="https://github.com/waveweaver"><b>GitHub</b></a></p>

## ✦ Projects

**AI agents and RAG**

- [agentops-sentinel](https://github.com/waveweaver/agentops-sentinel) — A supervisor/critique agent framework for support-ticket triage: bounded, observable and self-correcting.
- [agentgate](https://github.com/waveweaver/agentgate) — A policy-and-budget-enforcing gateway between LLM agents and your internal REST APIs.
- [contextforge](https://github.com/waveweaver/contextforge) — A self-hostable docs answer bot that cites its sources and abstains when it isn't sure.
- [driftguard-llm](https://github.com/waveweaver/driftguard-llm) — Catch silent RAG/LLM quality regressions before your users do.
- [replayagent](https://github.com/waveweaver/replayagent) — A single-node durable execution runtime for LLM agents, in the style of Temporal.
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
