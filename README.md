# Nathan Roth

**Backend & Full-Stack Software Engineer** · Pittsburgh, PA (US Remote)  
[primallogic.dev](https://primallogic.dev) · [LinkedIn](https://www.linkedin.com/in/nathan-roth-93b392228/)

7+ years of production backend software engineering (12+ years in Linux web infrastructure and technical support leadership), building multi-tenant Linux hosting control-panel systems (PHP/SQL/Linux)—including automated SSL/TLS provisioning, mail infrastructure, third-party security integrations, and escalated production root-cause resolution.

Independently designs and ships cross-platform web, mobile, cloud, and applied-AI software across **TypeScript, Python, Swift, Kotlin, Rust, Next.js, Cloudflare Workers & Pages, and PostgreSQL/Supabase**.

---

## Featured Open Source

| Repository | Stack | What it does |
| :--- | :--- | :--- |
| [**gameplan**](https://github.com/nathan1313/gameplan) | Python · TypeScript/React · Rust/Tauri · SQLite | Modular multi-agent workflow orchestrator with swappable model profiles, a local SQLite run-state DB, Hive manager/worker delegation, and a visual Tauri v2 DAG plan editor. |
| [**hermes-chrome-bridge**](https://github.com/nathan1313/hermes-chrome-bridge) | JavaScript (Chrome MV3) · Python · WebSockets · MCP | Local Chrome MV3 extension, WebSocket relay, pure-Python PDF extractor, site adapters, and MCP server for automating your existing Chrome session. |
| [**openspec-model-router**](https://github.com/nathan1313/openspec-model-router) | Python · MCP · CLI | Per-task LLM model router with 9 MCP tools, 5 closed outcome-learning feedback loops (Wilson lower-bound empirical scoring, time-decay calibration), and append-only JSONL audit logs. |
| [**cross-platform-e2ee-relay**](https://github.com/nathan1313/cross-platform-e2ee-relay) | Swift (CryptoKit) · TypeScript (WebCrypto) · Kotlin (JCA) | Zero-dependency E2EE sealed envelopes (ECDH P-256 + HKDF-SHA256 + AES-256-GCM), 60-digit safety numbers, and ECDSA P-256 signatures verified byte-for-byte across iOS, Android, and Cloudflare Workers via shared deterministic test vectors. |
| [**tiny-closed-vocab-lm**](https://github.com/nathan1313/tiny-closed-vocab-lm) | PyTorch · NumPy · Swift (`vDSP`) · Kotlin | 2.96 MB int8-quantized 4-layer causal Transformer (`SwiGLU`, `RoPE`) trained via 2-teacher distillation + Orthogonal Procrustes alignment + STE int8 QAT, paired with KV-cached on-device iOS and Android runtimes. |
| [**cf-worker-ai-proxy**](https://github.com/nathan1313/cf-worker-ai-proxy) | TypeScript · Cloudflare Workers · Durable Objects | Hardened LLM API gateway with constant-time secret auth, remote JWKS JWT verification, per-user SQLite Durable Object rate limiting, PII redaction, and multi-vendor failover. |
| [**multi-site-cloudflare-nextjs-starter**](https://github.com/nathan1313/multi-site-cloudflare-nextjs-starter) | Next.js 16 · TypeScript · Turborepo · Cloudflare Pages · Supabase | Config-driven multi-site monorepo starter with Zod brand schemas, WCAG 2.2 AA light/dark CSS skin compilation, MDX content loaders, and isolated per-site Supabase clients. |
| [**gmail-sorter**](https://github.com/nathan1313/gmail-sorter) | Python · Gmail API · Local GGUF | Local-first System 1 Gmail triage CLI powered by a local GGUF classifier (`laya-GGUF` / `ggmlc`) with opt-in RFC 8058 `List-Unsubscribe` automation. |
| [**reddit-monitor**](https://github.com/nathan1313/reddit-monitor) | Python · SQLite · HTML/JS | Lightweight Reddit keyword and intent monitor with SQLite deduplication, configurable LLM draft generation, and a local review dashboard. |

---

## Shipped Independent Products ([Primal Logic LLC](https://primallogic.dev))

- **ExamReady ([examreadycna.com](https://examreadycna.com) + 3 sibling apps):** Config-driven Next.js / TypeScript Turborepo monorepo on Cloudflare Pages with isolated Supabase/PostgreSQL + Stripe backends and Android apps on Google Play across four certification exams.
- **Resale Record ([resalerecord.com](https://resalerecord.com)):** Cross-platform reseller bookkeeping app (SwiftUI, Jetpack Compose, Supabase, Cloudflare Workers) with GPS mileage tracking, optional eBay API sync, receipt OCR, and Schedule C export.
- **Waystone AAC ([waystoneaac.com](https://waystoneaac.com)):** Tablet-only 12×7 motor-planning AAC communicator (iPad TestFlight & Google Play public beta) with 3,800+ symbols, a 2.96 MB offline on-device neural prediction engine, bilingual EN/ES, and zero-cloud privacy architecture.
- **Nicely ([hellonicely.com](https://hellonicely.com)):** Co-parenting communication app (SwiftUI, Jetpack Compose, Cloudflare Workers) combining on-device Apple Foundation Models, cross-platform E2EE messaging, and optional Twilio SMS relay.

---

## Core Stack

- **Backend & Systems:** Linux, PHP, Python, TypeScript, SQL / PostgreSQL, Bash, Cloudflare Workers & Pages, Supabase, Stripe, Twilio, SSL/TLS & Mail Infrastructure
- **Web, Desktop & Mobile:** React, Next.js, Turborepo, Rust / Tauri, Swift (Swift 6 / SwiftUI / CryptoKit / Accelerate), Kotlin (Jetpack Compose)
- **Applied AI & Security:** On-device quantized inference, MCP servers & agent orchestration, end-to-end encrypted messaging
