![DropGuard — Pre-Release Governance for Live-Service Game Economies](assets/dropguard-banner.png)

# DropGuard — Pre-Release Governance for Live-Service Game Economies

> **Role:** Solo Architect & Engineer · **Stack:** Node.js 22, Atlassian Forge (Native UI Kit, Jira v3, Confluence v2, Rovo Agents, Forge Storage KVS) · **Status:** Code Frozen & Release Verified (`v2.6.0` Prod / `v2.14.0` Dev · Atlassian Codegeist 2026)

**DropGuard** is a 100% native Atlassian Forge app (`Runs on Atlassian` eligible, exact 6 locked scopes, zero app-controlled third-party external egress) that serves as the pre-release governance layer for live-service game economies directly inside **Jira**, **Confluence**, and **Rovo**. **Detect → Remediate → Govern:** it turns Confluence specs, regional/platform compliance rules, and postmortems alongside Jira live-drop epics into a deterministic release-clearance workflow with human-reviewed write boundaries on every consequential mutation.

---

## 3-Act Walkthrough

### Act 1 — Detect: Pre-Flight 5-Gate Audit
Seed a self-contained live-drop scenario in one click (**Winter Championship Live Drop — Patch 4.2** across 3 Confluence spec/rule/postmortem pages and 11 linked Jira tickets) or run against an existing Epic. DropGuard checks for title collisions first (`SEED_TITLE_COLLISION` preserves existing studio pages untouched), validates evidence completeness (`UNCONFIGURED`, `INSUFFICIENT_EVIDENCE`, `BLOCKED`/`CONDITIONAL`, `CLEARED`), bounds Jira discovery (`2,000` issues/query) and dependency traversal (`maxDepth = 6`), and evaluates all **5 deterministic gates** to compute a `0–100` Release Readiness Score with exact rule citations and formulas:
1. **Economy Arbitrage:** Directed-graph cycle solver (`EV = outputValue / inputCost`) + sink/source caps.
2. **Drop-Rate & Reality Split:** Decimal-safe `100.00% ± 0.001%` weight sum check + actual-vs-disclosed probability discrepancy detection (missing disclosed values stay unknown, never substituted).
3. **Regional Legal & Platform Cert:** Coverage checks for EU-DSA, Belgium (BE-KSC), Netherlands (NL-KSA), China (CN-NPPA), Korea (KR-GIPA-2024), Japan (JP-CAA), Sony `TRC-R4099`, Xbox `XR-053`, Apple `3.1.1`, and Google Play IAP.
4. **L10n & Quest/Store Integrity:** CJK-weighted (`1.5x`) character-limit validation across EN/DE/FR/JA/KO strings.
5. **Economy Antibodies:** Reusable guardrails compiled from historical Confluence postmortems.

![Act 1 — DropGuard Pre-Flight 5-Gate Audit](assets/act1-preflight-audit.png)

---

### Act 2 — Remediate: Live Tuning Shock & Human-Approved Rovo Recovery Fork
Simulate a counterfactual balance tweak (crafting cost %, salvage value %, buy cost %, drop-weight shift, or disabled items) in the Command Center or via the **DropGuard LiveOps Producer** Rovo agent:
- **Deterministic Blast Radius:** Recomputes economy EV shifts (e.g., `-15%` crafting cost `1.0 -> 1.1765`, `+17.65%` positive-EV loop), traverses native Jira `blocks` links via bounded static BFS (`maxDepth = 6`) to separate direct vs. downstream impacted tickets, and recalculates L10n overflows and triggered Economy Antibodies.
- **Server-Owned Decision Binding & Native UI Confirmation:** Both the UI preview and the Rovo agent are prepare-only—establishing a server-owned `decisionId` bound with full-length SHA-256 state and mutation fingerprints. Human confirmation is enforced exclusively in the native DropGuard UI (**Review Rovo Decision** → **Confirm & Execute Recovery Fork**; attempting to bypass from Rovo returns `NATIVE_UI_CONFIRMATION_REQUIRED`), protecting every Jira write with exclusive execution claiming and SHA-256 receipts.

![Act 2 — Live Tuning Shock & Rovo Human-Review Handoff](assets/act2-tuning-shock-rovo.png)

---

### Act 3 — Govern: SoD Sign-Off, Confluence Audit Dossier & Append-Only Ledger
Close the loop directly on Jira work items and in Confluence:
- **Issue Clearance Panel & Separation of Duties (SoD):** On every Jira ticket, DropGuard enforces SoD anti-spoofing—blocking self-`APPROVE` when the caller is the ticket's assignee, reporter, or proposer (`SEPARATION_OF_DUTIES_VIOLATION`), and requiring a distinct `LOGGED_OVERRIDE` with written justification (`>= 10` characters) that never erases deterministic findings.
- **Verified Confluence Audit Dossier (`CREATE`-Only) & Append-Only Ledger:** After preview and native UI confirmation, DropGuard publishes the exact reviewed Patch Notes & Clearance Audit Dossier snapshot to Confluence (`DOSSIER_UPDATE_UNSUPPORTED` fails closed on repeat publishes, preserving V1 untouched), registers new **Economy Antibodies** in Forge Storage, and appends SHA-256 hash-chained clearance receipts.

![Act 3 — Verified Confluence Patch Notes & Clearance Audit Dossier](assets/act3-sod-dossier.png)

![Act 3 — Immunity & Append-Only SHA-256 Audit Ledger](assets/act3-audit-ledger.png)

---

## System Architecture

DropGuard runs 100% inside Atlassian Cloud (`nodejs22.x`, UI Kit `render: native`, `storage:app`) with exact 6 locked scopes, zero external backends, zero third-party LLM API keys, and zero app-controlled third-party external egress.

```mermaid
flowchart LR
    subgraph Atlassian_Cloud["Atlassian Cloud Site (Runs on Atlassian)"]
        CF["Confluence v2 API<br/>(Economy Spec, Legal/Cert Rules, Postmortems)"]
        JR["Jira v3 API<br/>(Epics, Work Items, Subtasks, Blocks Links)"]
        UI["Native UI Kit<br/>(Command Center + Issue Clearance Panel)"]
        RV["Rovo Agent: LiveOps Producer<br/>(4 Forge Actions: 2 GET / 2 CREATE)"]
        ENG["Deterministic Pure-JS Engine<br/>(Parser, Arbitrage Solver, 5-Gate Compliance,<br/>BFS Shock Propagator, Antibody Matcher)"]
        KVS["Forge Storage KVS<br/>(Decision Records, Antibodies, SHA-256 Ledger)"]
    end

    CF -->|"Read Specs & Rules"| ENG
    JR -->|"Read Epics & Blocks Graph"| ENG
    UI -->|"Preview / Native UI Confirm"| ENG
    RV -->|"Preview / Prepare Decision ID"| ENG
    ENG -->|"Cited Scores & Blast Radius"| UI
    ENG -->|"Structured Findings & decisionId"| RV
    ENG <-->|"Bind Decisions / Append Receipts"| KVS
    UI -->|"Verified Execution (FAIL_IF_EXISTS)"| JR
    UI -->|"CREATE-Only Dossier Publish"| CF
    RV -.->|"Native UI Confirm Required"| UI
    JR -->|"SHA-256 Receipt"| KVS
    CF -->|"SHA-256 Receipt"| KVS
```

For a technical breakdown of the math invariants, compliance gates, decision binding, operation integrity, concurrency controls, and KVS ledger design, see [ARCHITECTURE.md](./ARCHITECTURE.md).

---

## Verified Engineering & QA Proof Points

All metrics below are verified from automated test suites, microbenchmarks, and live Atlassian Cloud QA runs:

- **Automated Test Coverage:** **`199/199` tests passing** across `28` suites (`0` failures, `0` skips) + **`5/5`** scope and documentation governance checks, with `forge lint` reporting **0 issues**, exact 6 locked scopes, and zero external egress.
- **Live Atlassian Cloud QA:** **`production v2.6.0`** (`Runs on Atlassian` eligible, in-place minor update, zero reinstalls) verified across Light and Dark modes, clean-site judge distribution-link installs (**`9.6s`** / **`10.45s`** clean seed, **`~3.7s`–`4s`** idempotent re-seed with zero duplicates), and Rovo-to-Jira **Review Rovo Decision** handoffs with zero unintended writes.
- **ReDoS & Parser Hardening:** Eliminated catastrophic backtracking in Confluence recipe parsing (`40KB` stall **`>1500ms -> 0.39ms`**) and quadratic unclosed-HTML scanning (`114KB` input **`225.7ms -> 1.35ms`**).
- **Graph & Antibody Latency:** Pruned and bounded economy cycle DFS (**`85.8ms -> 13.9ms`** on dense 50-node graphs) and pre-indexed antibody/BFS matching (**`55.1ms -> 11.8ms`** across `500` issues and `120` antibodies).
- **Bounded Concurrency & API Efficiency:** `pool=4` bounded concurrency, metadata memoization, and bounded `429`/`502`/`503` `Retry-After` backoff cut demo seed critical HTTP waves **`35 -> 12`**, recovery waves **`30 -> 8`**, and redundant `GET /project` calls **`4 -> 0`**.
- **KVS Ledger Scaling:** Verified `:head` pointer indirection and batched ledger reads cut append `#121` KVS reads **`122 -> 4`** (and total reads across `120` appends from **`7,380 -> 479`**).
- **Cryptographic Integrity, Operation Safety & SoD:** Server-owned `decisionId` full-length SHA-256 payload and state binding, Forge KVS `FAIL_IF_EXISTS` exclusive execution claiming with fail-closed `UNCERTAIN` halt on interrupted writes, Separation-of-Duties anti-spoofing, and SHA-256 hash-chained clearance receipts.

---

## Links

- **YouTube Demo Video (`<5:00`):** Publishing Dec 2026 — live walkthrough available on request
- **Devpost Submission:** Publishing Dec 2026 — live walkthrough available on request
- **Atlassian Marketplace Listing:** Publishing Dec 2026 — live walkthrough available on request
- **LinkedIn:** [Nofil Khan](https://linkedin.com/in/nofilkhan26)
- **Architecture Deep-Dive:** [ARCHITECTURE.md](./ARCHITECTURE.md)
- **Source Code:** *Private commercial repository — read-only access or a standalone deterministic engine sample available on request.*
