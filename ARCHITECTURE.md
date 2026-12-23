# DropGuard — Technical Architecture & Invariants

DropGuard is a serverless Atlassian Forge application (`nodejs22.x`, UI Kit `render: native`, `Runs on Atlassian` eligible, **7 locked scopes** including `report:personal-data`, zero external servers, zero external egress) designed around a strict separation between **deterministic verification**, **server-owned decision binding**, and **human-approved Atlassian mutations**.

---

## 1. Deterministic Math & Evidence Invariants

All economy, probability, compliance, and localization checks run deterministically in pure JavaScript—never delegated to an LLM. Every flagged risk cites an exact Confluence page/rule, Jira issue key, or numeric formula.

- **Auditable Readiness Score & Verdict Precedence:**
  - `ReadinessScore = max(0, 100 - 25 · N_FAIL - 10 · N_WARN)`
  - Strict verdict precedence: `BLOCKED` (1+ failures with complete policy evidence), `INSUFFICIENT_EVIDENCE` (missing region scope, prose-only pages, malformed tables, or truncated discovery—score stays `null`), `CONDITIONAL` (warnings only), or `CLEARED` (`100/100` authoritative clearance).
- **Directed-Graph Arbitrage Solver (DFS + Bellman–Ford):**
  - Models currencies, items, crafting recipes (`inputs -> outputs`), and salvage/sell edges as a directed graph with tolerance `ε = 10^-6`.
  - Evaluates direct recipe EV (`EV = outputValue / inputCost`; e.g., `-15%` crafting cost turning `1000 -> 1000` into `850 -> 1000`, `EV = 1.1765` / `+17.65%`), pack EV, and macro sink/source inflation caps.
  - Detects multi-hop exploit cycles via iterative Tarjan/Johnson-ordered DFS (up to 6 hops, `40,000` visit cap) cross-checked by `O(V · E)` **Bellman–Ford** on `-ln(r_e)` edge weights (a product ratio `> 1 + ε` maps identically to a negative-weight cycle `< 0`). Dense 50-node graph benchmark: `85.8ms -> 13.9ms`.
- **Decimal-Safe Drop-Rate & Reality Split Verification:**
  - Scales pack drop-rate weights to integer micro-percents (`10^6`) to eliminate IEEE-754 floating-point drift at a `±0.001%` tolerance.
  - Compares actual server-side drop weights against UI-disclosed odds to catch **Reality Splits** (e.g., `78%` vs. `77%` and `2%` vs. `3%`). Missing disclosed probabilities are preserved as unknown—never substituted with actual values.
- **Safe Demo Seeding (`SEED_TITLE_COLLISION`):**
  - Demo seeding records seed-owned page IDs and halts with `SEED_TITLE_COLLISION` before writing if unrelated studio Confluence pages share matching titles.

---

## 2. Five-Gate Compliance Engine

Every Pre-Flight Audit evaluates five independent deterministic gates:

| Gate | Scope & Rules Checked |
| :--- | :--- |
| **1. Economy Arbitrage (`GATE_1_ECONOMY`)** | Direct recipe EV, multi-hop cycles (DFS + Bellman–Ford), pack EV, and sink/source caps. |
| **2. Drop-Rate & Reality Split (`GATE_2_DROP_RATES`)** | Integer micro-percent (`10^6`) `100.00% ± 0.001%` sum checks and actual-vs-disclosed odds mismatches. |
| **3. Regional Legal & Platform Cert (`GATE_3_REGIONAL_CERT`)** | Configured statutory probability disclosure rows (**EU-DSA**, **BE-KSC**, **NL-KSA**, **CN-NPPA**, **KR-GIPA-2024**, **JP-CAA**) and store/console cert rules (**Sony `TRC-R4099`**, **Xbox `XR-053`**, **Apple `APP-3.1.1`**, **Google `GP-IAP-ODDS`**). |
| **4. L10n & Quest/Store Integrity (`GATE_4_L10N_QUESTS`)** | Cross-locale string length validation (**EN/DE/FR/JA/KO**) and quest/store dependency integrity. |
| **5. Economy Antibodies (`GATE_5_ANTIBODIES`)** | Historical `AB-*` regression rules compiled from Confluence postmortems across 4 deterministic matchers (`ev_threshold`, `delta_threshold`, `disclosure_gap`, `keyword`/`entity_overlap`). |

---

## 3. Bounded Jira `blocks` BFS & CJK L10n Width Math

- **Bounded Discovery & Blast-Radius Traversal:**
  - Jira discovery is bounded at `2,000` issues per project query, and multi-source sorted BFS over directed native Jira `Blocks` edges is bounded at `maxDepth = 6` (`relates to` links do not create false positives). If discovery hits its ceiling, DropGuard surfaces the coverage limitation and blocks full-scope authoritative clearance while still reporting subset findings.
  - Separates **direct** impacts from **downstream** transitive dependencies across `economy`, `quest`, `store`, `l10n`, `legal`, `cert`, and `qa` tickets. Pre-indexed lookups keep 500-issue / 120-antibody matching + BFS under `12ms` (`55.1ms -> 11.8ms`).
- **Unicode-Aware CJK L10n Width Math:**
  - Measures localization strings by iterating Unicode code points (`for...of`) rather than UTF-16 `.length`, preventing surrogate-pair double counting on supplementary-plane characters (such as `U+20BB7`), and applies a `1.5x` visual width multiplier to Japanese/Korean CJK characters against platform UI limits (e.g., `tooltip_sbc`: `44`, `store_banner`: `64`).

---

## 4. Write-Safety Contracts, Decision Binding & GDPR/PDR-Safe Ledger

DropGuard enforces five non-negotiable write-safety contracts across UI Kit resolvers and Rovo `CREATE` actions (`execute-recovery-plan`, `compile-release-dossier`):

1. **Server-Owned Reviewed Decisions (`decisionId`) & Native UI Confirmation Boundary:**
   - Rovo `CREATE` actions are strictly **preview/prepare-only**, rejecting `confirmed: true` / `continueOperation: true` at the wrapper layer and persisting a `PENDING_REVIEW` Decision Artifact (`DG-DEC-<KIND3>-<16-HEX-SHA256>`, 30-min TTL, bound to full 64-char SHA-256 `decisionHash`, `stateFingerprint`, and `mutationFingerprint`).
   - Consequential Jira/Confluence writes execute exclusively after explicit human confirmation in the native DropGuard UI (`Review Rovo Decision` → confirm). Every mutation handler independently blocks `invocationSource === 'ROVO'` with `NATIVE_UI_CONFIRMATION_REQUIRED`.
2. **Intent-First Idempotent Execution Journal (`FAIL_IF_EXISTS`):**
   - Uses Forge KVS conditional writes (`FAIL_IF_EXISTS`) to persist `INTENT_PERSISTED` before each Jira/Confluence API call, preventing duplicate labels, subtasks, or comments on retries or concurrent clicks (`OPERATION_IN_PROGRESS` / 60-second `OPERATION_UNCERTAIN_HALT`).
3. **`CREATE`-Only Confluence Dossier Policy:**
   - Compiles a 6-section Confluence XHTML dossier capped at `65,536` UTF-8 bytes and verified against its exact UTF-8 SHA-256 digest before publish. Repeat publishes fail closed pre-claim with `DOSSIER_UPDATE_UNSUPPORTED`, leaving V1 untouched.
4. **Separation of Duties (SoD) Anti-Spoofing:**
   - Standard `APPROVE` is blocked (`SEPARATION_OF_DUTIES_VIOLATION`) if the reviewer matches the ticket's `assignee`, `reporter`, or server-stored proposer. Overriding requires `LOGGED_OVERRIDE` with written justification (`>= 10` characters; permanently stamped `SELF_OVERRIDE_AUDITED` when conflicted) and never erases deterministic findings or turns incomplete evidence into `CLEARED`.
5. **GDPR / PDR-Safe SHA-256 Hash-Chained Ledger:**
   - Chains every clearance receipt (`DG-RCPT-<PROJ>-0001`, …) from `GENESIS` using canonical recursively key-sorted JSON (`stableStringify()`) hashed with `node:crypto` SHA-256.
   - Splits each entry into an immutable PII-free `auditBodyHash` plus independent proof slots alongside Forge Custom Entity `pdr-coordination` and hourly `pdr-hourly-sync` (`/app/report-accounts` in `<= 90`-account batches), so tombstone-first `[ERASED]` redaction never breaks `verifyLedgerChain`.

---

## 5. Forge KVS Scaling, Concurrency & Parser Hardening

- **O(1) Ledger Tail Access & Payload Guard:** Forge Storage (`storage:app`) enforces a strict `<= 240 KiB` pre-write payload guard and uses verified `:head` pointer indirection plus batched reads, reducing append `#121` from `122` KVS `get` calls to `4` (and `120` appends from `7,380` to `479`), guarded by `MAX_CAS_RETRIES = 32` and a finite `MAX_SLOT_SEQUENCE` probe bound.
- **Bounded Concurrency & Transient Retry:** Jira v3 and Confluence v2 bridges use `pool=4` bounded concurrency, project/metadata memoization, and bounded `Retry-After` backoff on HTTP `429`/`502`/`503` responses—cutting seed HTTP waves from `35` to `12` and recovery waves from `30` to `8`.
- **Linear-Time Confluence Parser:** Replaced backtracking regexes and quadratic tag scanning with linear-time parsing, eliminating ReDoS CPU hangs (`40KB` recipe stall `>1500ms -> 0.39ms`; `114KB` unclosed HTML `225.7ms -> 1.35ms`).
