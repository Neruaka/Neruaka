<div align="center">

**Full-Stack Developer → Data & ML Engineering**

I build data-heavy apps (health data, budgeting, learning, e-commerce) and run several of them on my own server.

TypeScript · Python · Kotlin · Rust · PostgreSQL · Docker

</div>

---

### About

Full-stack developer, apprentice at the Diocèse de Paris since 2024, where I move legacy Microsoft Access tools to modern web applications. I'm finishing a Master's in Data & AI at IPSSI (class of 2027) and moving towards **data and ML engineering**.

My research thesis looks at how far machine learning can improve glucose prediction in closed-loop insulin systems, and under which safety, data and regulatory conditions.

**How I work:** requirements and architecture decision records first, AI-assisted implementation next, then automated tests and CI before anything ships.

---

### Featured Projects

Projects marked 🔒 live in private repositories. I'm happy to walk through them in an interview.

#### 🩺 Glucose data tools

Two public projects that take continuous glucose monitoring (CGM) data from the sensor to a screen. They are experimental and are not medical devices.

**[glyco-band](https://github.com/Neruaka/glyco-band)** shows glucose readings on a Xiaomi Smart Band 9 Pro.

- A Kotlin app receives each reading from xDrip+ and passes it to the band through Gadgetbridge. A custom Lua watchface displays it.
- Third-party band apps crashed the device on its current firmware, so I encoded the readings in its weather fields, with a check value that rejects foreign data.
- The Kotlin encoder and the Lua decoder are tested against the same vectors.
- Readings older than 10 minutes are flagged as stale. After 30 minutes the value disappears.

<img src="https://raw.githubusercontent.com/Neruaka/glyco-band/main/docs/design/watchface-mockup.png" alt="glyco-band watchface design mockup with made-up values" width="480">

<sub>Design mockup with made-up values.</sub>

**[Nightscout Platform](https://github.com/Neruaka/Nightscout-Web-and-Desktop-app)** is a monorepo that connects the CGM ecosystem to a desktop dashboard.

| Component | Stack | What it does |
|---|---|---|
| **Desktop app** | Electron, React, TypeScript | Live glucose chart, time in range, health score, compact widget, FR/EN |
| **Integrations API** | Express, MongoDB, Railway | Ingests meals and health metrics through token-protected REST endpoints |
| **Android bridge** | Kotlin, Health Connect, WorkManager | Syncs meals, steps and weight every 15 minutes |
| **Nightscout deployment** | Docker, MongoDB Atlas, GitHub Actions | CGM server with scheduled backups and health checks |

The analysis covers a weighted health score (time in range, variability, lows, stability), detection of unlogged meals from the glucose slope, and a sensitivity estimate with a confidence level.

`Kotlin` `Lua` `TypeScript` `Electron` `MongoDB` `Docker`

---

#### 💶 Tirelire 🔒
> **Self-hosted household budgeting, on the web and on Android**

- FastAPI backend, installable React web app, and a native Kotlin/Compose app that works offline, syncs later and has a home screen widget.
- Read-only bank sync through an open banking provider, matched against file imports so that nothing is counted twice.
- Grocery receipts are read line by line by an LLM. If the lines don't add up to the total, the receipt stays a draft.
- One isolated database per user, plus shared savings pots.
- 3,400+ backend tests, 540+ front-end tests, secret scanning in CI and 8 Android releases.

`Python` `FastAPI` `SQLite` `React` `Kotlin` `Jetpack Compose` `Claude API`

---

#### 🎓 Atlas 🔒
> **Self-hosted learning platform for ML engineering, with automated project grading**

- Python and SQL exercises run in the browser (Pyodide, DuckDB-WASM). Flashcards use FSRS spaced repetition.
- Project grading has three stages: acceptance tests in CI, an AI review that must cite evidence, then a verdict computed by code. The AI never has the final say.
- A pipeline of specialised agents writes, fact-checks and reviews the lessons. CI gates every publication.
- Deployments are pinned by image digest, with a backup before each update and an automatic rollback if the health check fails.
- A second track, from systems engineering to cybersecurity, uses the same engine.

`TypeScript` `Next.js` `SQLite` `Drizzle` `Python` `Docker` `Ollama` `GitHub Actions`

---

#### 🛒 Food e-commerce platform 🔒
> **B2B/B2C ordering, delivery and invoicing for a food distributor. Client project, preparing for launch.**

- Catalogue, delivery slots, business accounts with their own terms, quotes, stock ledger and audit log.
- Gapless invoice numbering, invoices archived as unmodifiable PDFs, credit notes and payment reminders.
- Prices, taxes, stock and delivery fees are always recomputed on the server.
- GDPR built in: data export, account deletion, explicit newsletter consent.
- Each deployment waits for a green CI, then goes through a private network with an SSH key restricted to one command.

`Node.js` `Express` `PostgreSQL` `React` `Playwright` `Docker` `GitHub Actions`

---

#### 🎮 [League Desk](https://github.com/Neruaka/LOL-account-Manager)
> **Native Windows companion for League of Legends profiles, written in Rust**

- Match history, rank progress, champion statistics and a live game view, all stored locally.
- Local vault encrypted with Windows DPAPI, and a streamer mode that hides identities.
- The sync queue respects Riot API rate limits and can be paused, resumed or limited to failed profiles.
- 100+ Rust tests and automated releases. First built with Tauri and React, then rewritten as a native app.

<img src="https://raw.githubusercontent.com/Neruaka/LOL-account-Manager/main/native/images/art-en.png" alt="League Desk dashboard with fictional profiles" width="560">

<sub>Fictional profiles. Independent project, not endorsed by Riot Games.</sub>

`Rust` `iced` `SQLite` `Win32` `Riot API`

---

#### 🏗️ Legacy → Web Migration 🔒
> **Full-stack app replacing a 10+ year Microsoft Access system. Professional project, Diocèse de Paris.**

React, Node.js and PostgreSQL application with JWT authentication, three access levels, a Merise data model (20+ tables) and GDPR compliance.

`React` `Node.js` `Express` `PostgreSQL` `JWT` `Merise`

---

### Homelab, Networking & Security

I run a Debian server at home that hosts my own apps and everyday services.

| Area | What I use it for |
|---|---|
| **Containers** | Docker Compose stacks. Atlas ships as a private GHCR image, updated by a systemd timer |
| **Networking** | Caddy reverse proxy, Cloudflare Tunnel with no inbound port opened, Tailscale for administration, DNS filtering |
| **Access control** | Cloudflare Access in front of private apps, JWT checks in the app, restricted SSH keys |
| **Services** | File sync, document archive, password vault, personal media server (Jellyfin), uptime monitoring |
| **Supply chain** | In my main projects: CI actions pinned by commit hash, secret scanning or dependency audits |

**Next on the list:** a small Proxmox cluster, Kubernetes (k3s), infrastructure as code and 3-2-1 backups.

---

### Also in the Workshop 🔒

| Project | What it is | Stack |
|---|---|---|
| **Orion System** | Local-first workspace that keeps requirements, decisions and evidence in one place across AI agent sessions | Python, FastAPI, React, Ollama |
| **PASSION-FR** | Personal AI assistant, starting with workout ingestion and progress analysis. Inspired by [James Dare's](https://github.com/DareDev256) PASSION | FastAPI, PostgreSQL, pgvector, Celery |
| **Roblox Builder** | Early multi-agent pipeline for designing, building and testing Roblox games | Python, Luau, Rojo, MCP |

---

### Tech Stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000?style=flat&logo=rust&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat&logo=lua&logoColor=white)

**Data & AI**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000?style=flat&logo=ollama&logoColor=white)

**Web, Mobile & Desktop**

![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000?style=flat&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000?style=flat&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat&logo=electron&logoColor=white)

**Infrastructure & DevOps**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat&logo=debian&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat&logo=caddy&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat&logo=tailscale&logoColor=white)

---

### Learning Path

- **In my Master's:** batch and streaming pipelines (Spark, Kafka, HDFS), dimensional modelling, deep learning (CNNs, YOLO, Transformers).
- **Next:** PyTorch in depth, MLflow, Airflow, Kubernetes.
- **After that:** cybersecurity, starting from Linux, networking and platform security.

---

### GitHub Activity

<div align="center">

![GitHub Streak](https://streak-stats.demolab.com/?user=Neruaka&theme=tokyonight&hide_border=true&background=0d1117)

</div>

---

### What I'm Looking For

Open to **Data Engineer**, **ML Engineer**, **MLOps** and **Software Engineer** opportunities worldwide.

Bilingual French 🇫🇷 / English 🇬🇧. Remote-friendly, open to relocation (Canada, USA, Asia, Europe).

---

<div align="center">
<sub>Building things that matter, one commit at a time.</sub>
</div>
