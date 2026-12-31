# Hi, I'm Nathan 👋

I'm a backend and full-stack software engineer in **Pittsburgh, PA** (working US remote).

I've spent the last **12+ years** working around Linux web infrastructure—starting out on the front lines of Linux hosting support, moving into managing a support team, and spending the last **7+ years** as a core engineer on the **InterWorx** control panel at **Nexcess**. I love digging into tricky production bugs, designing clean backend systems, and shipping practical software people actually use.

Outside of my day job, I build cross-platform web, mobile, cloud, and applied-AI apps under **Primal Logic LLC** ([primallogic.dev](https://primallogic.dev)).

---

## Experience

### Nexcess (Liquid Web) — Software Development Engineer II (InterWorx)
**Mar 2014 – Present** · Remote / Pittsburgh, PA  
*Linux Support Technician (2014) → Support Manager (2015) → SDE I (2019) → SDE II (2021)*

- Core engineer on a 5-person team building and maintaining the **InterWorx** Linux web-hosting control panel (PHP/SQL/Linux) powering thousands of hosted sites.
- Built and shipped major features end-to-end across the release cycle, including **AutoSSL** automated certificate provisioning, **Dovecot MSA** mail submission, and multi-tenant **Mailman 2.x** support.
- Worked with internal teams and third-party vendors to scope and integrate external security and platform tooling like **CloudLinux** and **Imunify**.
- Owned developer-level triage and root-cause analysis for tough escalated production incidents across Linux internals, web/mail stacks, and control-panel workflows.
- Mentored new teammates on the InterWorx codebase and wrote technical docs used by support teams, customers, and integrators.
- Earlier on, moved from front-line Linux support to **Support Manager (2015–2019)** within my first year, leading hosting support operations before making the jump into core engineering.

### Independent Software — [Primal Logic LLC](https://primallogic.dev)
**2026 – Present** · Pittsburgh, PA

A few products I've architected and shipped end-to-end on my own:

- **ExamReady ([examreadycna.com](https://examreadycna.com) + 3 sibling apps):** Config-driven Next.js / TypeScript Turborepo monorepo on Cloudflare Pages with isolated Supabase/PostgreSQL + Stripe backends and Android apps on Google Play across four certification exams (CNA, CCMA, EPA 608, Phlebotomy).
- **Resale Record ([resalerecord.com](https://resalerecord.com)):** Cross-platform reseller bookkeeping app (SwiftUI, Kotlin/Jetpack Compose, Supabase, Cloudflare Workers) with GPS mileage tracking, optional eBay sync, receipt OCR, Schedule C export, and StoreKit 2 / Google Play Billing.
- **Waystone AAC ([waystoneaac.com](https://waystoneaac.com)):** Tablet-only 12×7 motor-planning AAC app (iPad TestFlight & Google Play public beta) with 3,800+ symbols, a 2.96 MB offline on-device AI prediction engine, bilingual EN/ES support, and zero-cloud privacy.
- **Nicely ([hellonicely.com](https://hellonicely.com)):** Pre-launch co-parenting app (SwiftUI, Jetpack Compose, Cloudflare Workers) pairing on-device Apple Foundation Models with end-to-end encrypted messaging and optional Twilio SMS relay.

---

## Things I've Open-Sourced

| Repository | Stack | What it does |
| :--- | :--- | :--- |
| [**gameplan**](https://github.com/nathan1313/gameplan) | Python · TypeScript/React · Rust/Tauri · SQLite | Modular multi-agent workflow orchestrator with swappable model profiles, local SQLite run state, Hive delegation, and a visual Tauri v2 DAG plan editor. |
| [**hermes-chrome-bridge**](https://github.com/nathan1313/hermes-chrome-bridge) | JavaScript (Chrome MV3) · Python · WebSockets · MCP | Local Chrome MV3 extension, WebSocket relay, pure-Python PDF extractor, site adapters, and MCP server for automating your own Chrome session. |
| [**cross-platform-e2ee-relay**](https://github.com/nathan1313/cross-platform-e2ee-relay) | Swift (CryptoKit) · TypeScript (WebCrypto) · Kotlin (JCA) | Zero-dependency E2EE sealed envelopes (ECDH P-256 + HKDF-SHA256 + AES-256-GCM), 60-digit safety numbers, and ECDSA P-256 signatures verified byte-for-byte across iOS, Android, and Cloudflare Workers. |
| [**cf-worker-ai-proxy**](https://github.com/nathan1313/cf-worker-ai-proxy) | TypeScript · Cloudflare Workers · Durable Objects | Hardened LLM API gateway with constant-time secret auth, remote JWKS JWT verification, per-user SQLite Durable Object rate limiting, PII redaction, and multi-vendor failover. |
| [**tiny-closed-vocab-lm**](https://github.com/nathan1313/tiny-closed-vocab-lm) | PyTorch · NumPy · Swift (`vDSP`) · Kotlin | 2.96 MB int8-quantized 4-layer causal Transformer (`SwiGLU`, `RoPE`) trained via 2-teacher distillation + Orthogonal Procrustes alignment + STE int8 QAT, with KV-cached iOS and Android runtimes. |
| [**multi-site-cloudflare-nextjs-starter**](https://github.com/nathan1313/multi-site-cloudflare-nextjs-starter) | Next.js 16 · TypeScript · Turborepo · Cloudflare Pages · Supabase | Config-driven multi-site monorepo starter with Zod brand schemas, WCAG 2.2 AA light/dark CSS skins, MDX content loaders, and isolated per-site Supabase clients. |
| [**openspec-model-router**](https://github.com/nathan1313/openspec-model-router) | Python · MCP · CLI | Per-task LLM model router with 9 MCP tools, 5 closed outcome-learning feedback loops (Wilson lower-bound empirical scoring, time-decay calibration), and append-only JSONL audit logs. |
| [**gmail-sorter**](https://github.com/nathan1313/gmail-sorter) | Python · Gmail API · Local GGUF | Local-first Gmail triage CLI powered by a local GGUF classifier (`laya-GGUF` / `ggmlc`) with opt-in RFC 8058 `List-Unsubscribe` automation. |
| [**reddit-monitor**](https://github.com/nathan1313/reddit-monitor) | Python · SQLite · HTML/JS | Lightweight Reddit keyword and intent monitor with SQLite deduplication, configurable LLM draft generation, and a local review dashboard. |

---

## Tech I Work With

- **Backend, Systems & Cloud:** PHP, Linux (admin & internals), SQL / PostgreSQL, TypeScript, Python, Bash/Shell, Cloudflare Workers & Pages, Supabase, Stripe, Twilio, Dovecot, SSL/TLS automation, CloudLinux, Imunify, CI/CD
- **Web, Desktop & Mobile:** React, Next.js, Turborepo, Rust / Tauri, Swift (Swift 6, SwiftUI, CryptoKit, Accelerate), Kotlin (Jetpack Compose, Material 3), StoreKit 2, Google Play Billing
- **Applied AI & Security:** On-device quantized inference, Apple Foundation Models, vision/OCR pipelines, MCP servers & agent tooling, LLM safety screening, end-to-end encrypted messaging

---

## Say Hello

Always happy to chat about backend/full-stack roles, Linux infrastructure, or interesting side projects:  
🌐 [primallogic.dev](https://primallogic.dev) · 💼 [LinkedIn](https://www.linkedin.com/in/nathan-roth-93b392228/)
