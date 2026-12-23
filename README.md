![DropGuard — Pre-Release Governance for Live-Service Game Economies](assets/dropguard-banner.png)

# DropGuard — Pre-Release Governance for Live-Service Game Economies

> **Role:** Solo Architect & Engineer · **Stack:** Node.js 22, Atlassian Forge (Native UI Kit, Jira v3, Confluence v2, Rovo Agents, Forge Storage KVS & Custom Entities) · **Status:** Submitted & Production Verified (`v3.0.0` · Atlassian Codegeist 2026)

[Watch Demo & Trailer (YouTube)](https://youtu.be/ioR7mCgKJbY) · [Codegeist 2026 Devpost Submission](https://devpost.com/software/dropguard-i5vlgc) · [Technical Architecture](./ARCHITECTURE.md)

**DropGuard** is a 100% native Atlassian Forge app (`Runs on Atlassian` eligible, 7 minimal scopes, zero external servers, zero external egress) that serves as the pre-release governance layer for live-service game economies directly inside **Jira**, **Confluence**, and **Rovo**. **Detect → Remediate → Govern:** it turns Confluence specs, regional/platform compliance rules, and postmortems alongside Jira live-drop epics into a deterministic release-clearance workflow with human-reviewed write boundaries on every consequential mutation.

---

## 3-Act Walkthrough

### Act 1 — Detect: Pre-Flight 5-Gate Audit
Seed a self-contained live-drop scenario in one click (**Winter Championship Live Drop — Patch 4.2** across 3 Confluence spec/rule/postmortem pages and 11 linked Jira tickets) or run against an existing Epic. DropGuard checks for title collisions first (`SEED_TITLE_COLLISION` preserves existing studio pages untouched), validates evidence completeness (`UNCONFIGURED`, `INSUFFICIENT_EVIDENCE`, `BLOCKED`/`CONDITIONAL`, `CLEARED`), bounds Jira discovery (`2,000` issues/query) and dependency traversal (`maxDepth = 6`), and evaluates all **5 deterministic gates** to compute an auditable `0–100` Release Readiness Score (`max(0, 100 - 25·FAIL - 10·WARN)`) with exact rule citations and formulas:
1. **Economy Arbitrage:** Direct recipe EV (`EV = outputValue / inputCost`), iterative Tarjan/Johnson-ordered DFS (up to 6 hops, `40,000` visit cap) cross-checked by `O(V · E)` Bellman–Ford on `-ln(r_e)` edge weights, pack EV, and sink/source caps.
2. **Drop-Rate & Reality Split:** Integer micro-percent scaled (`10^6`) `100.00% ± 0.001%` weight sum check + actual-vs-disclosed probability discrepancy detection (missing disclosed values stay unknown, never substituted).
3. **Regional Legal & Platform Cert:** Coverage checks across 6 regional packs (**EU-DSA**, **BE-KSC**, **NL-KSA**, **CN-NPPA**, **KR-GIPA-2024**, **JP-CAA**) plus 4 platform cert rules (**Sony `TRC-R4099`**, **Xbox `XR-053`**, **Apple `APP-3.1.1`**, **Google `GP-IAP-ODDS`**).
4. **L10n & Quest/Store Integrity:** CJK-weighted (`1.5x`) character-limit validation across **EN/DE/FR/JA/KO** strings and directed Jira `Blocks` blast-radius traversal.
5. **Economy Antibodies:** Reusable `AB-*` regression rules compiled from historical Confluence postmortems.

![Act 1 — DropGuard Pre-Flight 5-Gate Audit](assets/act1-preflight-audit.png)

---

### Act 2 — Remediate: Live Tuning Shock & Human-Approved Rovo Recovery Fork
Simulate a counterfactual balance tweak (crafting cost %, salvage value %, buy cost %, drop-weight shift, or disabled items) in the Command Center or via the **DropGuard LiveOps Producer** Rovo agent:
- **Deterministic Blast Radius:** Recomputes economy EV shifts (e.g., `-15%` crafting cost `1.0 -> 1.1765`, `+17.65%` positive-EV loop), traverses native Jira `blocks` links via bounded static BFS (`maxDepth = 6`) to separate direct vs. downstream impacted tickets, and recalculates L10n overflows and triggered Economy Antibodies.
- **Server-Owned Decision Binding & Native UI Confirmation:** Both the UI preview and the Rovo agent are strictly preview/prepare-only—establishing a server-owned `DG-DEC-<KIND3>-<16-HEX-SHA256>` artifact (30-min TTL, bound to full 64-char SHA-256 `decisionHash`, `stateFingerprint`, and `mutationFingerprint`). Human confirmation is enforced exclusively in the native DropGuard UI (**Review Rovo Decision** → **Confirm & Execute Recovery Fork**; bypassing from Rovo returns `NATIVE_UI_CONFIRMATION_REQUIRED`), protecting every Jira write with intent-first `FAIL_IF_EXISTS` claim locks and SHA-256 receipts.

![Act 2 — Live Tuning Shock & Rovo Human-Review Handoff](assets/act2-tuning-shock-rovo.png)

---

### Act 3 — Govern: SoD Sign-Off, Confluence Audit Dossier & Append-Only Ledger
Close the loop directly on Jira work items and in Confluence:
- **Issue Clearance Panel & Separation of Duties (SoD):** On every Jira ticket, DropGuard enforces SoD anti-spoofing—blocking self-`APPROVE` when the caller is the ticket's assignee, reporter, or server-stored proposer (`SEPARATION_OF_DUTIES_VIOLATION`), and requiring a distinct `LOGGED_OVERRIDE` with written justification (`>= 10` characters; permanently stamped `SELF_OVERRIDE_AUDITED` when conflicted) that never erases deterministic findings.
- **Verified Confluence Audit Dossier (`CREATE`-Only) & PDR-Safe Ledger:** After preview and native UI confirmation, DropGuard publishes a 6-section Patch Notes & Clearance Audit Dossier (`<= 65,536` UTF-8 bytes, exact UTF-8 SHA-256 digest verified before publish; `DOSSIER_UPDATE_UNSUPPORTED` fails closed on repeat publishes), registers new **Economy Antibodies** in Forge Storage, and appends SHA-256 hash-chained clearance receipts carrying a PII-free `auditBodyHash` so GDPR/PDR `[ERASED]` redaction never breaks chain verification.

![Act 3 — Verified Confluence Patch Notes & Clearance Audit Dossier](assets/act3-sod-dossier.png)

![Act 3 — Immunity & Append-Only SHA-256 Audit Ledger](assets/act3-audit-ledger.png)

---

## System Architecture

DropGuard runs 100% inside Atlassian Cloud (`nodejs22.x`, UI Kit `render: native`, `storage:app`) with **7 minimal scopes** (`read:jira-work`, `write:jira-work`, `read:page:confluence`, `write:page:confluence`, `read:space:confluence`, `storage:app`, `report:personal-data`), zero external backends, zero third-party LLM API keys, and zero external egress.

```mermaid
flowchart LR
    subgraph Atlassian_Cloud["Atlassian Cloud Site (Runs on Atlassian)"]
        CF["Confluence v2 API<br/>(Economy Spec, Legal/Cert Rules, Postmortems)"]
        JR["Jira v3 API<br/>(Epics, Work Items, Subtasks, Blocks Links)"]
        UI["Native UI Kit<br/>(Command Center + Issue Clearance Panel)"]
        RV["Rovo Agent: LiveOps Producer<br/>(4 Forge Actions: 2 GET / 2 CREATE)"]
        ENG["Deterministic Pure-JS Engine<br/>(Parser, Arbitrage Solver, 5-Gate Compliance,<br/>BFS Shock Propagator, Antibody Matcher)"]
        KVS["Forge Storage KVS<br/>(Decision Records, Antibodies,<br/>PDR-Safe SHA-256 Ledger)"]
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

For a technical breakdown of the math invariants, compliance gates, decision binding, operation integrity, PDR-safe ledger, and concurrency controls, see [ARCHITECTURE.md](./ARCHITECTURE.md).

---

## Verified Engineering & QA Proof Points

All metrics below are verified from automated test suites, microbenchmarks, and live Atlassian Cloud QA runs:

- **Automated Test Coverage & Security:** **`569/569` tests passing** across **`33` suites** (`0` failures, `0` skips, zero-dependency `node:test`) on the canonical licensed build (`563/563` on the unlicensed judge evaluation build), clean `forge lint` (`0` issues), and **`0` high/critical advisories** in `npm audit --omit=dev`.
- **Deterministic Math & Sub-300 ms Core Operations:** Iterative Tarjan/Johnson-ordered DFS (up to 6 hops, `40,000` visit cap) cross-checked by `O(V · E)` Bellman–Ford on `-ln(r_e)` edge weights, integer micro-percent scaling (`10^6`) for drop-rate validation, and sub-300 ms simulated core operations (audit **`32 ms`**, recovery **`238 ms`**, dossier **`266 ms`**).
- **Live Atlassian Cloud QA:** Forge production **`v3.0.0`** (`Runs on Atlassian` eligible) verified across Light & Dark modes, clean-site distribution installs (**`9.6s`** / **`10.45s`** clean seed, **`~3.7s`–`4s`** idempotent re-seed with zero duplicates), and Rovo-to-Jira **Review Rovo Decision** handoffs with zero unintended writes.
- **ReDoS, Graph & API Scaling:** Eliminated catastrophic backtracking in Confluence recipe parsing (`40KB` stall **`>1500ms -> 0.39ms`**), quadratic unclosed-HTML scanning (`114KB` input **`225.7ms -> 1.35ms`**), dense 50-node economy DFS (**`85.8ms -> 13.9ms`**), 500-issue / 120-antibody BFS+matching (**`55.1ms -> 11.8ms`**), seed HTTP waves (**`35 -> 12`**), and KVS append `#121` reads (**`122 -> 4`**; 120 appends **`7,380 -> 479`**).
- **Cryptographic Integrity, Operation Safety & GDPR/PDR:** Server-owned `DG-DEC-...` decision artifacts (30-min TTL, full 64-char SHA-256 `decisionHash`/`stateFingerprint`/`mutationFingerprint`), `FAIL_IF_EXISTS` claim locks with 60-second `OPERATION_UNCERTAIN_HALT` inside Forge's `<= 240 KiB` KVS guard, Separation-of-Duties anti-spoofing, and PII-free `auditBodyHash` so Atlassian Personal Data Reporting (`[ERASED]`) never breaks SHA-256 chain verification.

---

## Links

- **Demo Video & Trailer (YouTube):** https://youtu.be/ioR7mCgKJbY
- **Codegeist 2026 Submission (Devpost):** https://devpost.com/software/dropguard-i5vlgc
- **Atlassian Marketplace Listing:** In review / transfer (`v3.0.0`, Paid via Atlassian Forge)
- **LinkedIn:** [Nofil Khan](https://linkedin.com/in/nofilkhan26)
- **Architecture Deep-Dive:** [ARCHITECTURE.md](./ARCHITECTURE.md)
- **Source Code:** *Private commercial repository — read-only access or a standalone deterministic engine sample available on request.*
