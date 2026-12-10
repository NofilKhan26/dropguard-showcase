# DropGuard — Live-Service Game Economy, Compliance & Patch-Shock Command Engine

> **Role:** Solo Architect & Engineer · **Stack:** Node.js 22, Atlassian Forge (Native UI Kit, Jira v3, Confluence v2, Rovo Agents, Forge Storage KVS) · **Status:** Release Verified (`v2.8.0` Dev / `v2.4.0` Prod · Atlassian Codegeist 2026)

**DropGuard** is a 100% native Atlassian Forge app (`Runs on Atlassian` eligible) that turns Confluence economy specs, regional/platform compliance rules, and historical postmortems alongside Jira live-drop epics into a deterministic release-clearance engine. It detects infinite-currency exploits, loot-box disclosure gaps, localization overflows, and cross-ticket blast radius before a live-service patch ships—with zero external servers and strict human-approval locks on every Jira or Confluence write-back.

---

## 3-Act Walkthrough

### Act 1 — Pre-Flight 5-Gate Audit
Seed a self-contained live-drop scenario in one click (**Winter Championship Live Drop — Patch 4.2** across 3 Confluence spec/rule/postmortem pages and 11 linked Jira tickets) or run against an existing Epic. DropGuard evaluates all **5 deterministic gates** and computes a `0–100` Release Readiness Score with exact Confluence rule citations and numeric formulas:
1. **Economy Arbitrage:** Directed-graph cycle solver (`EV = outputValue / inputCost`) + sink/source caps.
2. **Drop-Rate & Reality Split:** Decimal-safe `100.00% ± 0.001%` weight sum check + server-vs-UI probability discrepancy detection.
3. **Regional Legal & Platform Cert:** Coverage checks for EU-DSA, Belgium (BE-KSC), Netherlands (NL-KSA), China (CN-NPPA), Korea (KR-GIPA-2024), Japan (JP-CAA), Sony `TRC-R4099`, Xbox `XR-053`, Apple `3.1.1`, and Google Play IAP.
4. **L10n & Quest/Store Integrity:** CJK-weighted (`1.5x`) character-limit validation across EN/DE/FR/JA/KO strings.
5. **Economy Antibodies:** Pattern matching against historical failure signatures compiled from Confluence postmortems.

![Act 1 — DropGuard Pre-Flight 5-Gate Audit](assets/act1-preflight-audit.png)

---

### Act 2 — Live Tuning Shock & Human-Approved Rovo Recovery Fork
Simulate a counterfactual balance tweak (such as `-15% Crafting Cost`, salvage value shifts, drop-weight changes, or item disables) in the Command Center or via the **DropGuard LiveOps Producer** Rovo agent:
- **Deterministic Blast Radius:** Recomputes economy EV (`1.0 -> 1.1765`, flagging a `+17.65%` positive-EV infinite-coin loop), traverses native Jira `blocks` links via BFS to separate direct vs. downstream impacted tickets, and recalculates L10n overflows and triggered Economy Antibodies.
- **Human-in-the-Loop Recovery Fork:** Generates a read-only **Preview** of `dropguard-blocked` labels, domain-routed native Jira `Sub-task` remediations (L10n, QA, Legal), and cited audit comments. Writes execute **only** after explicit human confirmation (`confirmed === true`) and record a SHA-256 integrity receipt.

![Act 2 — Live Tuning Shock & Rovo Recovery Preview](assets/act2-tuning-shock-rovo.png)

---

### Act 3 — SoD Sign-Off, Confluence Audit Dossier & Economy Antibodies
Close the loop directly on Jira work items and in Confluence:
- **Issue Clearance Panel & Separation of Duties (SoD):** On every Jira ticket, DropGuard enforces SoD anti-spoofing—blocking self-`APPROVE` when the current user is the ticket's assignee or reporter (`SEPARATION_OF_DUTIES_VIOLATION`), and requiring a `LOGGED_OVERRIDE` with written justification (`>= 10` characters) plus explicit self-override acknowledgment.
- **Verified Confluence Audit Dossier & Immunity Loop:** After preview and human approval, DropGuard publishes diff-grounded Patch Notes + Clearance Audit Dossier to Confluence, posts a cited audit comment on the parent Epic, and compiles new **Economy Antibodies** into Forge Storage so future patches inherit the lesson automatically.

![Act 3 — Issue Clearance SoD & Confluence Audit Dossier](assets/act3-sod-dossier.png)

---

## System Architecture

DropGuard runs 100% inside Atlassian Cloud (`nodejs22.x`, UI Kit `render: native`, `storage:app`) with zero external backends, zero third-party LLM API keys, and zero external data egress.

```mermaid
flowchart LR
    subgraph Atlassian_Cloud["Atlassian Cloud Site (Runs on Atlassian)"]
        CF["Confluence v2 API<br/>(Economy Spec, Legal/Cert Rules, Postmortems)"]
        JR["Jira v3 API<br/>(Epics, Work Items, Subtasks, Blocks Links)"]
        UI["Native UI Kit<br/>(Command Center + Issue Clearance Panel)"]
        RV["Rovo Agent: LiveOps Producer<br/>(4 Forge Actions: 2 GET / 2 CREATE)"]
        ENG["Deterministic Pure-JS Engine<br/>(Parser, Arbitrage Solver, 5-Gate Compliance,<br/>BFS Shock Propagator, Antibody Matcher)"]
        KVS["Forge Storage KVS<br/>(Economy Antibodies + SHA-256 Hash-Chained Ledger)"]
    end

    CF -->|"Read Specs & Rules"| ENG
    JR -->|"Read Epics & Blocks Graph"| ENG
    UI -->|"Preview / Confirm"| ENG
    RV -->|"Preview / Confirm"| ENG
    ENG -->|"Cited Scores & Blast Radius"| UI
    ENG -->|"Structured Findings"| RV
    ENG <-->|"Read / Append Antibodies"| KVS
    UI -->|"Human-Approved Write (confirmed=true)"| JR
    RV -->|"Human-Approved Write (confirmed=true)"| JR
    UI -->|"Human-Approved Publish"| CF
    RV -->|"Human-Approved Publish"| CF
    JR -->|"SHA-256 Receipt"| KVS
    CF -->|"SHA-256 Receipt"| KVS
```

For a technical breakdown of the math invariants, compliance gates, concurrency controls, and KVS ledger design, see [ARCHITECTURE.md](./ARCHITECTURE.md).

---

## Verified Engineering & QA Proof Points

All metrics below are verified from automated test suites, microbenchmarks, and live Atlassian Cloud QA runs:

- **Automated Test Coverage:** **`179/179` tests passing** across `28` suites (`0` failures, `0` skips), covering unit math, adversarial edge cases, security/mutation-lock contracts, 48-writer CAS contention, cold-ledger safety, gateway replay, Confluence `SEED_TITLE_COLLISION` protection, and stress benchmarks, with `forge lint` reporting **0 issues**.
- **Live Atlassian Cloud QA:** **`8/8` live Cloud production checks passing** (`L1`–`L8`), clean-site `production` distribution install (`26.50s` seed), `v2.6.0`/`v2.3.0` upgrade + recovery smoke (**`10.98s`** clean seed / **`3.7s`** re-seed, zero duplicates), and `v2.8.0` release-hardening verification (`SEED_TITLE_COLLISION` Confluence guard, Rovo preview/prepare-only `buyCostDeltaPct` parity, and `11.63s` seed / `~4s` re-seed).
- **ReDoS & Parser Hardening:** Eliminated catastrophic backtracking in Confluence recipe parsing (`40KB` stall **`>1500ms -> 0.39ms`**) and quadratic unclosed-HTML scanning (`114KB` input **`225.7ms -> 1.35ms`**).
- **Graph & Antibody Latency:** Pruned and bounded economy cycle DFS (**`85.8ms -> 13.9ms`** on dense 50-node graphs) and pre-indexed antibody/BFS matching (**`55.1ms -> 11.8ms`** across `500` issues and `120` antibodies).
- **Bounded Concurrency & API Efficiency:** `pool=4` bounded concurrency, metadata memoization, and bounded `429`/`502`/`503` `Retry-After` backoff cut demo seed critical HTTP waves **`35 -> 12`**, recovery waves **`30 -> 8`**, and redundant `GET /project` calls **`4 -> 0`**.
- **KVS Ledger Scaling:** Verified `:head` pointer indirection and batched ledger reads cut append `#121` KVS reads **`122 -> 4`** (and total reads across `120` appends from **`7,380 -> 479`**).
- **Cryptographic Integrity & SoD:** Strict `confirmed === true` mutation locks on all write paths, Separation-of-Duties anti-spoofing on issue sign-offs, and **SHA-256 hash-chained clearance receipts** in Forge Storage.

---

## Links

- **YouTube Demo Video (`<4:30`):** Publishing Dec 2026 — live walkthrough available on request
- **Devpost Submission:** Publishing Dec 2026 — live walkthrough available on request
- **Atlassian Marketplace Listing:** Publishing Dec 2026 — live walkthrough available on request
- **LinkedIn:** [Nofil Khan](https://linkedin.com/in/nofilkhan26)
- **Architecture Deep-Dive:** [ARCHITECTURE.md](./ARCHITECTURE.md)
- **Source Code:** *Private commercial repository — read-only access or a standalone deterministic engine sample available on request.*
