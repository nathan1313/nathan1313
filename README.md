# Nathan Roth

**Backend & Full-Stack Software Engineer** · Pittsburgh, PA (US Remote)  
[primallogic.dev](https://primallogic.dev) · [LinkedIn](https://www.linkedin.com/in/nathan-roth-93b392228/)

Backend & Full-Stack Software Engineer with **7+ years of production software engineering** (**12+ years** in Linux web infrastructure and technical support leadership). Core engineer on the **InterWorx** Linux web-hosting control panel at **Nexcess**, and independent builder shipping cross-platform web, mobile, cloud, and applied-AI products across **TypeScript, Python, Swift, Kotlin, Rust, Next.js, Cloudflare Workers & Pages, and PostgreSQL/Supabase**.

---

## Experience

### Nexcess (Liquid Web) — Software Development Engineer II (InterWorx)
**Mar 2014 – Present** · Remote / Pittsburgh, PA  
*Progression: Linux Support Technician (2014) → Support Manager (2015) → Software Development Engineer I (2019) → Software Development Engineer II (2021)*

- Core engineer on a 5-person team building, maintaining, and shipping the **InterWorx** Linux web-hosting control panel (PHP/SQL/Linux) serving thousands of hosted sites.
- Designed, implemented, tested, and shipped major platform features end-to-end across the release lifecycle, including **AutoSSL** automated certificate provisioning, **Dovecot MSA** mail submission support, and multi-tenant **Mailman 2.x** support.
- Partnered with internal stakeholders and third-party vendors to scope technical requirements and deliver external security/platform integrations including **CloudLinux** and **Imunify**.
- Owned developer-level triage and root-cause resolution for escalated production issues across Linux internals, web-server and mail environments, and control-panel workflows.
- Mentored engineers on the InterWorx codebase and production troubleshooting; authored technical documentation for support teams, customers, and integrators.
- Previously promoted from front-line Linux Support Technician to **Support Manager (2015–2019)** within one year, leading hosting support operations and escalated systems troubleshooting before transitioning into core InterWorx engineering.

### Independent Software Engineering — [Primal Logic LLC](https://primallogic.dev)
**2026 – Present** · Pittsburgh, PA

- **ExamReady ([examreadycna.com](https://examreadycna.com) + 3 sibling apps):** Config-driven Next.js / TypeScript Turborepo monorepo on Cloudflare Pages with isolated Supabase/PostgreSQL + Stripe backends and Android apps on Google Play across four certification exams (CNA, CCMA, EPA 608, Phlebotomy).
- **Resale Record ([resalerecord.com](https://resalerecord.com)):** Cross-platform reseller bookkeeping app (SwiftUI, Kotlin/Jetpack Compose, Supabase, Cloudflare Workers) with GPS mileage tracking, optional eBay API sync, receipt OCR, Schedule C export, and StoreKit 2 / Google Play Billing subscriptions.
- **Waystone AAC ([waystoneaac.com](https://waystoneaac.com)):** Tablet-only 12×7 motor-planning AAC communicator (iPad TestFlight & Google Play public beta) with 3,800+ symbols, a 2.96 MB offline on-device neural prediction engine, bilingual EN/ES, and zero-cloud privacy architecture.
- **Nicely ([hellonicely.com](https://hellonicely.com)):** Pre-launch co-parenting app (SwiftUI, Jetpack Compose, Cloudflare Workers) using on-device Apple Foundation Models (with opt-in cloud fallback/safety screening), end-to-end encrypted messaging, and optional Twilio SMS relay.

---

## Featured Open Source

| Repository | Stack | What it does |
| :--- | :--- | :--- |
| [**gameplan**](https://github.com/nathan1313/gameplan) | Python · TypeScript/React · Rust/Tauri · SQLite | Modular multi-agent workflow orchestrator with swappable model profiles, a local SQLite run-state DB, Hive manager/worker delegation, and a visual Tauri v2 DAG plan editor. |
| [**hermes-chrome-bridge**](https://github.com/nathan1313/hermes-chrome-bridge) | JavaScript (Chrome MV3) · Python · WebSockets · MCP | Local Chrome MV3 extension, WebSocket relay, pure-Python PDF extractor, site adapters, and MCP server for automating your existing Chrome session. |
| [**cross-platform-e2ee-relay**](https://github.com/nathan1313/cross-platform-e2ee-relay) | Swift (CryptoKit) · TypeScript (WebCrypto) · Kotlin (JCA) | Zero-dependency E2EE sealed envelopes (ECDH P-256 + HKDF-SHA256 + AES-256-GCM), 60-digit safety numbers, and ECDSA P-256 signatures verified byte-for-byte across iOS, Android, and Cloudflare Workers via shared deterministic test vectors. |
| [**cf-worker-ai-proxy**](https://github.com/nathan1313/cf-worker-ai-proxy) | TypeScript · Cloudflare Workers · Durable Objects | Hardened LLM API gateway with constant-time secret auth, remote JWKS JWT verification, per-user SQLite Durable Object rate limiting, PII redaction, and multi-vendor failover. |
| [**tiny-closed-vocab-lm**](https://github.com/nathan1313/tiny-closed-vocab-lm) | PyTorch · NumPy · Swift (`vDSP`) · Kotlin | 2.96 MB int8-quantized 4-layer causal Transformer (`SwiGLU`, `RoPE`) trained via 2-teacher distillation + Orthogonal Procrustes alignment + STE int8 QAT, paired with KV-cached on-device iOS and Android runtimes. |
| [**multi-site-cloudflare-nextjs-starter**](https://github.com/nathan1313/multi-site-cloudflare-nextjs-starter) | Next.js 16 · TypeScript · Turborepo · Cloudflare Pages · Supabase | Config-driven multi-site monorepo starter with Zod brand schemas, WCAG 2.2 AA light/dark CSS skin compilation, MDX content loaders, and isolated per-site Supabase clients. |
| [**openspec-model-router**](https://github.com/nathan1313/openspec-model-router) | Python · MCP · CLI | Per-task LLM model router with 9 MCP tools, 5 closed outcome-learning feedback loops (Wilson lower-bound empirical scoring, time-decay calibration), and append-only JSONL audit logs. |
| [**gmail-sorter**](https://github.com/nathan1313/gmail-sorter) | Python · Gmail API · Local GGUF | Local-first System 1 Gmail triage CLI powered by a local GGUF classifier (`laya-GGUF` / `ggmlc`) with opt-in RFC 8058 `List-Unsubscribe` automation. |
| [**reddit-monitor**](https://github.com/nathan1313/reddit-monitor) | Python · SQLite · HTML/JS | Lightweight Reddit keyword and intent monitor with SQLite deduplication, configurable LLM draft generation, and a local review dashboard. |

---

## Technical Skills

- **Backend, Systems & Cloud:** PHP, Linux (production administration & internals), SQL / PostgreSQL, TypeScript, Python, Bash/Shell, Cloudflare Workers & Pages, Supabase, Stripe, Twilio, Dovecot, SSL/TLS automation, CloudLinux, Imunify, CI/CD
- **Web, Desktop & Mobile:** React, Next.js, Turborepo, Rust / Tauri, Swift (Swift 6, SwiftUI, CryptoKit, Accelerate), Kotlin (Jetpack Compose, Material 3), StoreKit 2, Google Play Billing
- **Applied AI & Security:** On-device quantized AI inference, Apple Foundation Models, vision/OCR pipelines, MCP servers & agent orchestration, LLM safety screening, end-to-end encrypted messaging
