# Horacio Parisotto

**Lead Engineer, Search & Discovery @ Tur.com · Senior Full-Stack & AI Engineer · Founder @ OurBlock.io**<br>
AI Agents · MCP · RAG · Vector Search · AI Vision (Claude + Gemini) · Real-Time Video · TypeScript · React · React Native · Next.js · Node.js · Go · Python · AWS · GCP

6+ years shipping production software, now focused on AI products, performance, cost efficiency and data-driven business impact. · Lead engineer on a Forbes-featured startup · 2,800+ contributions last year

[Portfolio](https://www.horacioparisotto.com) · [LinkedIn](https://linkedin.com/in/horacioparisotto)

---

### Stack

**Languages:** TypeScript, JavaScript, Python, Go, C++ (Arduino / ESP32 firmware), HTML, CSS

**Frontend & Mobile:** React, Next.js, React Native (iOS & Android), Tailwind CSS, Redux, Zustand, React Query

**Backend & Data:** Node.js, Express, Go, PostgreSQL, MongoDB, Elasticsearch, Redis, Firebase (Firestore, Auth, Realtime Database, Cloud Functions), GraphQL, BullMQ, Drizzle ORM

**AI & LLMs:** Anthropic Claude, Claude Code, Google Gemini, OpenAI, AI Agents, MCP, RAG, Tool Use, Structured Output, Vector Search (Elasticsearch kNN, sqlite-vec, pgvector), Embeddings, Hybrid Search, LLM Evaluation (nDCG), Multi-provider AI Vision, ElevenLabs

**Distributed Systems:** Async Processing, Idempotency, Two-Phase Execution, Job Queues, Server-Sent Events, Zero-Downtime Migrations

**Real-Time & Media:** FFmpeg, RTSP/HLS, MediaMTX, IoT (ESP32 firmware)

**Cloud & DevOps:** Docker, Google Cloud Run, Cloud Functions, AWS, Vercel, Cloudflare, Git, GitHub Actions, Jest, Vitest, Sentry, PM2

**Integrations:** Stripe, Mercado Pago, Twilio (WhatsApp Business), Resend, Webhooks, OAuth 2.0, JWT, Auth0

---

### Featured Projects

Each project links to a public repository with its core patterns as simplified, tested code, rewritten from scratch to protect client code.

**[Tur.com](https://www.tur.com)** · Lead Engineer, Search & Discovery (Go). Travel marketplace for tours and experiences with 900K monthly users, on a custom Go backend with PostgreSQL, MongoDB and AWS. Designed the hybrid search (vector and keyword search on Elasticsearch with OpenAI embeddings), live in production: +26% clicks per search over the first 28 days, no-result searches from 15% to 2.9%, and the share of searches where the first result is relevant up from 72% to 86%. Built a self-service backoffice powering 45 live landing pages, tiered installment payments in 10 currencies across 10 countries, and led a performance investigation that took mobile Lighthouse from 43 to 61 and desktop from 74 to 91. 119 merged pull requests across 7 repositories. [Code samples](https://github.com/horacioparisotto/hybrid-search-go)

**[Starlead.app](https://starlead.app)** · Full-Stack Engineer (Automation). Back office for a digital marketing agency that wrote its clients' Meta Ads results by hand. It pulls campaign data from the Meta Marketing API and emails the reports on its own: 72 a week to 36 clients. Idempotent sends, capped retries, read-only access and a dead-man's switch that alerts me if a report doesn't go out. Built solo, running at $0/month on Vercel, Firestore and GitHub Actions. [Code samples](https://github.com/horacioparisotto/scheduled-reports-patterns)

**[Harristime.ca](https://harristime.ca)** · Full-Stack Engineer (GCP). Arena scheduling and live digital signage platform in Canada: 30+ screens across 17 facilities for 10 client organizations, including municipalities, with 37,000+ events scheduled for 600+ teams. Traced a runaway Firebase bill to queries loading the entire database history and cut it from $2,353 to $6.49/month (99.7%, roughly $28k a year), then rebuilt the platform from scratch as a multi-venue system: an LLM scheduling assistant on Gemini, an ESP32 horn controller, automated league schedule sync in Python, and Docker images on Google Cloud Run. Migrated with zero downtime, 175 tests gating CI. [Code samples](https://github.com/horacioparisotto/firestore-cost-patterns)

**[OurBlock.io](https://www.ourblock.io)** · Founder & Engineer (AI / Edge). 24/7 AI camera-security platform, live in production on a rural property. Multi-provider AI vision (Claude + Gemini) with a 94% lower AI cost per frame, RAG search over the event log (sqlite-vec + OpenAI embeddings), a tool-calling agent for natural-language investigations, an RTSP-to-HLS video pipeline on FFmpeg, ElevenLabs voice alerts and a Twilio WhatsApp panic button. Runs on a Node.js backend on a single mini PC on site, with no database server. [Code samples](https://github.com/horacioparisotto/ai-security-camera-patterns)

**[StackFactor.ai](https://stackfactor.ai/shield)** · SDLC Compliance Remediation Agent (AI Agents). Designed with StackFactor's CTO: when a SHIELD deployment gate blocks a non-compliant release, the remediation agent turns the incident into a finished, assigned EXCEED training plan for the people involved, the same day. It works through narrow, named MCP tools instead of direct database access, holds no standing credentials (every call runs under the identity of whoever triggered it), and uses two-phase execution with idempotency guarantees. [Code samples](https://github.com/horacioparisotto/incident-remediation-agent)

**Automated Code Review Agent** · Confidential client (AI Agents). Mined 750+ review comments across 1,300+ pull requests into a knowledge base of the team's conventions, then encoded it into a self-gating Claude Code skill that reviews real, open PRs and cross-references sibling code for repeated bugs. [Code samples](https://github.com/horacioparisotto/ai-code-review-agent)

**[Lit](https://forbes.com.mx/conoce-lit-app-la-startup-que-quiere-reinventar-el-marketing-de-influencers-en-latinoamerica/)** · Lead Engineer (React Native). Curated influencer marketplace featured by Forbes: brands list events, creators apply, chat with the brand, check in with a QR code at the venue and deliver content for review. Took an unfinished draft from an outside team and built the product end to end through its launch on Google Play and the App Store, with Mercado Pago plans, a Next.js admin panel for curation and the marketing website. [Code samples](https://github.com/horacioparisotto/marketplace-firebase-patterns)

**[Solhaven Saga](https://solhaven-saga.vercel.app)** · Personal project (Real-time multiplayer). A browser RPG built with Phaser 3, React and Colyseus. The server owns health, mana, movement and loot, and each player receives only their own map. [Play as a guest](https://solhaven-saga.vercel.app/?guest) · [Code samples](https://github.com/horacioparisotto/multiplayer-game-patterns)
