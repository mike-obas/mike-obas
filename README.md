# Hi, I'm Michael Obademi 👋

## 🎼 Principal Engineer, AI Orchestration & Agentic Systems

**Architect of [Paystrater](https://paystrater.com)**, a non-custodial stablecoin payments platform where people, merchants, developers **and autonomous AI agents** all get paid and pay.

I don't just write code. **I orchestrate.** I design the architecture, set the standards, and direct teams of AI agents working in parallel to ship it: services, specs, migrations, docs, SDKs, dashboards and mobile, across the whole stack at once. I also build the other side of the equation: the infrastructure that lets **AI agents sign in, hold their own wallets, pay, subscribe, schedule payouts and settle on-chain, in production, on their own**, while the human owner stays in control of every limit.

> **One pursuit: engineering excellence.** Not hype, not shortcuts, not "good enough". Every system I design, every line I write and every agent I direct answers to a single standard: is this the best it can be?

---

### ✍️ Hand-written first, then handed to agents

Before a single agent touched Paystrater, **I wrote the entire platform by hand**: enterprise-grade, production payments infrastructure covering auth, transfers, swaps, ramps, KYC, cashback, referrals, merchant tools and developer APIs, every route, check and edge case typed out myself.

That codebase is now **how I give my thinking to AI agents.** No prompt can carry real engineering judgement. A real, hand-built, battle-tested system can. Every agent learns from my code, not from a guess: the same logic, the same order, the same edge cases, ported line for line into new services and new languages. I pair it with a detailed engineering style guide I wrote from the same experience, so agents don't just copy what I built, they **build the way I think**.

**I don't just prompt agents. I hand them my own engineering.** That's the edge.

---

### 🤖 How I ship: orchestrated AI engineering

- 🧭 **Standards every agent reads first.** My style guide, API spec rules and parity requirements load before any agent touches code, so a fleet of agents builds like one disciplined team.
- 🔀 **Parallel workstreams, one coordinator.** Each feature, fix or migration runs as its own agent workstream, with a coordinator that routes work, tracks state and hands off between them.
- ✅ **Verified, not vibed.** Agents work against contracts: OpenAPI specs, parity tests that fail if a route is missing, schema checks, and human approval on anything irreversible.
- ⚡ **Whole-platform velocity.** A Node.js/TypeScript to Go migration, a public developer platform, an agentic payments server, merchant checkout, subscriptions, internal tooling, web and mobile, orchestrated in parallel.

---

### 🧠 Autonomous agent payments: the flagship product

**A production MCP server that turns any MCP-capable AI agent into a fully fledged payments operator.**

- 🔐 **A full OAuth 2.1 authorization server, built from scratch for agents.** PKCE (S256), Client ID Metadata Documents and dynamic client registration, short-lived EdDSA access tokens and rotating refresh tokens. Any agent can connect; no agent gets more than it was given.
- 📲 **Human-in-the-loop sign-in that feels like magic.** The owner approves an agent by scanning a QR code or tapping a push notification in the Paystrater app, bound to the browser that started it. Or the agent gets **its own dedicated wallet** with an emailed code.
- 💸 **Agents with real spending power.** Send money, pay payment requests, approve and cancel subscriptions, read balances and transaction history, and build **payout lists that agents run on a schedule**, all as MCP tools.
- 🛡️ **Spend guards an agent can't talk its way past.** Every money tool runs through the owner's rules. Inside the limits it executes instantly. Outside them it pauses and waits for the owner's approval in the app or by emailed code.
- ♾️ **Standing approvals.** Owners pre-authorise trusted payees and recurring spend, so agents run on their own without asking every time, and never a cent beyond the rule.
- 📚 **Self-documenting for machines.** A built-in guide and machine-readable tool schemas, so a new agent learns the whole platform on its first call.

**Autonomy for the agent. Control for the human. Settlement on-chain.** That's the bar, and it's live.

---

### 💳 And the platform underneath it

- **Go, end to end.** I led the move of Paystrater's backend from Node.js/TypeScript to Go service by service, matching every route, check and edge case of the original.
- **Developer platform.** A public developer API with OpenAPI specs, generated API docs, webhooks, sandbox environments provisioned on demand, and React and React Native checkout SDKs.
- **Merchant checkout and subscriptions.** Hosted checkout, recurring subscriptions with plan changes and cancellation, and MRR and revenue metrics for merchants.
- **Money movement.** Transfers, swaps, cashback, on-ramp and off-ramp payouts, and crypto refunds, across EVM chains (Ethereum, Base, Arbitrum and more) and Solana.
- **Smart wallets.** EIP-7702 smart accounts with sponsored gas, called through the raw JSON-RPC API rather than an SDK.
- **Internal control.** An admin service and dashboard for operations: transaction volume, registered accounts and app visits, with backfill jobs for historical numbers.
- **Frontend and mobile.** The web dashboard and the iOS and Android app, alongside the backend.

---

### 🛡️ Architecture principles

- **Security first.** ECDH (P-256) key exchange with HKDF and AES-256-GCM request and response encryption, Cloud KMS envelope encryption, session verification with device checks and 2FA, Cloud Armor rate limiting, and distroless containers.
- **Explicit over clever.** Constructor injection wired in one composition root, narrow interfaces where they are used, typed DTOs and validation rules, and tests that pin behaviour.
- **Data that holds up.** Cloud Spanner schema design, backfills and migrations, and Cloud Tasks for retries and scheduled work.

---

### 🛠️ Stack

| Area | Tools |
| --- | --- |
| **Languages** | Go, TypeScript, JavaScript, SQL |
| **AI orchestration** | Multi-agent coding workflows, Claude Code, agent rules and style guides, MCP |
| **Agentic products** | MCP servers (Streamable HTTP and SSE), OAuth 2.1 for agents, agent wallets, spend guards, standing approvals |
| **Backend** | chi, REST, webhooks, OpenAPI |
| **Cloud** | Cloud Run, Cloud Spanner, Firebase, Cloud Tasks, Cloud Storage, Cloud KMS, Cloud Armor, Memorystore (Redis) |
| **Security** | OAuth 2.1 and PKCE, ECDH, AES-256-GCM, envelope encryption, JWT (EdDSA) |
| **Web3** | EIP-7702, ERC-4337, Alchemy, Viem, Solana (SPL tokens), stablecoins, on and off ramps |
| **Frontend and mobile** | React, React Native (Expo) |

---

### 📫 Connect

- **LinkedIn:** [Michael Obademi](https://www.linkedin.com/in/michael-obademi-a83b191b4)
- **X:** [@obas_mike](https://x.com/obas_mike)
