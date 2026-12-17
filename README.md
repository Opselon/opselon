# Mehrad InanLu — Senior Full-Stack & Systems Engineer

**Rust · Go · Python · C#/.NET · C · TypeScript/React · Swift**
Websites · Android · iOS · Desktop · Backend APIs · PostgreSQL · Trading Platforms · Network Infrastructure · DevOps · AI Automation · Technical SEO

📍 Urmia, Iran — Remote (worldwide, teamwork-first) · 🌐 [Portfolio](https://freelancer.opcelon.workers.dev/) · 💬 Telegram: [@Capxi](https://t.me/Capxi)

I'm a senior full-stack and systems engineer with about **7 years** building and operating production software: antifragile engineering for government organizations and technology companies (May 2019–Feb 2022), then freelance and my own businesses (Mar 2022–present). BSc in Computer Engineering–Software, Shahid Beheshti University (2020–2026, GPA 18/20).

I build the whole product and stay responsible after launch — architecture, backend, frontend, database, servers, deployment, and operations. Correctness first: invariants stated explicitly and enforced in code and tests. AI tooling professionally for speed, but every change passes PR review, CI gates, and live verification. Real data only — no invented users, revenue, or metrics.

## Featured work

### 1. NSE / Nexus — International Trading Platform
**Live:** [nexusverse.space](https://nexusverse.space/) · **Code:** [NSE-Connector (Rust)](https://github.com/Opselon/NSE-Connector) · [NSE-Connector-Bridge (Python/FastAPI)](https://github.com/Opselon/NSE-Connector-Bridge)
- Lead developer/architect of a production trading platform where engines and auto-trade logic run server-side; the user only opens the Bridge — per-account manual setup is treated as a defect.
- Fail-closed risk engine: unavailable data, a missing risk profile, or stale inputs mean denial — the system never guesses with a customer's money.
- Rust backend, React 19 + Vite + TypeScript, PostgreSQL, MT5 Bridge/Connector; strict PR → CI → review → merge with isolated test databases.

### 2. NexusTradingForexBot — Quantitative Trading Engine
**Code:** [github.com/Opselon/NexusTradingForexBot](https://github.com/Opselon/NexusTradingForexBot) — 183★ / 27 forks
- Open-source quantitative trading engine for XAUUSD with MT5 integration and a real-time web dashboard.
- Rule-based market structure + ML-assisted research + full cost/risk math; demo-first, no signal hype.

### 3. Subscription & Network-Infrastructure System (multi-country)
- Build and operate a multi-country subscription/network-infrastructure service end to end: Linux fleet, per-country load balancers with background health probing, subscription delivery, payments, support tooling, encrypted verified backups.
- Hard data-integrity invariant: one receipt equals exactly one confirmation, however it re-enters the system; duplicate entry cannot double-confirm.
- Executed a live production cutover between countries after a server death and restored customer service from verified backups.

### 4. Follow Money — Investment-Tracking Product
- Terminal-style, information-dense interface: dense indicators, synthesized verdicts, staged capital-preservation planning.
- Daily fresh, news-grounded analysis with original charts; accurate data and proprietary analysis over keyword stuffing.

### 5. Himoora — Urmia Road-Assistance Website (client)
**Live:** [emdadkhodrourmie.ir](https://emdadkhodrourmie.ir/)
- Astro + Cloudflare Workers + D1, apex-canonical domain, HTTPS/HSTS, SEO-first information architecture.
- Business registered and maintained across Google Maps, Neshan, and Balad.

### 6. Cloudflare Client Sites
**Live:** [proshuteng.com](https://proshuteng.com/) · [guard.proshuteng.com](https://guard.proshuteng.com/) · [tehranlesar.ir](https://tehranlesar.ir/) · [aydaroozbayani.art](https://aydaroozbayani.art/) · **Code:** [tehran-laser](https://github.com/Opselon/tehran-laser)
- Fast, SEO-ready Cloudflare sites for real businesses — clinic platform with CRM/accounting/SMS, engineering holding, product brand, bilingual artist portfolio.
- Canonical domains, HSTS, sitemaps, structured metadata, RTL done properly.

### 7. TeleMeetBot — Headless Meeting Streaming Bot
**Code:** [TeleMeetBot (Go)](https://github.com/Opselon/TeleMeetBot-TeleMeetBot-implementation)
- 100% Go headless streaming bot that joins Google Meet and presents any media link — one binary, no desktop session, no Selenium.

### 8. Auto Telegram Forward — Routing/Automation Suite
**Code:** [AutoTelegramForward](https://github.com/Opselon/AutoTelegramForward)
- Message-routing suite: MTProto core, Go REST API, Rust + React dashboard, AI-assisted rewrite and filtering. (Supporting project.)

## Stack

- **Languages:** Rust · Go · Python · C#/.NET · C · TypeScript/React · Swift
- **Products:** websites · Android · iOS · desktop · backend APIs
- **Data:** PostgreSQL · SQL Server · MySQL · RabbitMQ
- **Infrastructure:** Linux · Docker · Kubernetes · network infrastructure · DevOps/CI-CD · Cloudflare
- **Growth:** AI automation · technical SEO

## Working with me

- **Remote worldwide**, teamwork and PR/CI/review discipline; performance, efficiency, and clean architecture over feature bloat.
- Languages: Turkish and Persian native, English working/professional, Arabic below intermediate, Kurdish elementary.
- Rate: **$40/hour**, minimum project **$1,000**; sensitive systems (trading, payments, network infrastructure) **$60/hour**.
- Contact: Telegram [@Capxi](https://t.me/Capxi) · Portfolio: [freelancer.opcelon.workers.dev](https://freelancer.opcelon.workers.dev/)
