# DropGuard — Technical Architecture & Invariants

DropGuard is a serverless Atlassian Forge application (`nodejs22.x`, UI Kit `render: native`, `Runs on Atlassian` eligible, exact 6 locked scopes, zero app-controlled third-party external egress) designed around a strict separation between **deterministic verification**, **server-owned decision binding**, and **human-approved Atlassian mutations**.

---

## 1. Deterministic Math & Evidence Invariants

All economy, probability, compliance, and localization checks run deterministically in pure JavaScript—never delegated to an LLM. Every flagged risk cites an exact Confluence page/rule, Jira issue key, or numeric formula.

- **Directed-Graph Arbitrage Solver:**
  - Models currencies, items, crafting recipes (`inputs -> outputs`), and salvage/sell edges as a directed graph.
  - Evaluates expected value ratios (`EV = outputValue / inputCost`) across multi-hop cycles using bounded DFS with cycle pruning to prevent exponential blowup on dense economy graphs (verified `85.8ms -> 13.9ms` on 50-node dense graphs).
  - Flags positive-EV exploit loops (`EV > 1.0`, e.g., `-15%` crafting cost turning a `1000 -> 1000` recipe into `850 -> 1000`, `EV = 1.1765` / `+17.65%`) alongside sink/source inflation cap breaches.
- **Decimal-Safe Drop-Rate & Reality Split Verification:**
  - Validates pack drop-rate tables against `100.00% ± 0.001%` using decimal-safe arithmetic to avoid IEEE-754 floating-point drift.
  - Compares actual server-side drop weights against UI-disclosed odds to catch **Reality Splits** (e.g., `2.00%` actual vs. `3.00%` disclosed). Missing disclosed probabilities are preserved as unknown—never substituted with actual values.
- **Evidence Completeness Validation & Safe Seeding:**
  - Explicitly distinguishes `UNCONFIGURED`, `INSUFFICIENT_EVIDENCE` (prose-only pages, empty tables, malformed critical values, missing required columns, or truncated discovery), `BLOCKED` / `CONDITIONAL`, and `CLEARED`. Incomplete or malformed evidence cannot yield an authoritative `CLEARED` verdict or `100/100` score.
  - Demo seeding records seed-owned page IDs and halts with `SEED_TITLE_COLLISION` before writing if unrelated studio Confluence pages share matching titles.

---

## 2. Five-Gate Compliance Engine

Every Pre-Flight Audit computes a deterministic `0–100` Release Readiness Score across five independent gates:

| Gate | Scope & Rules Checked |
| :--- | :--- |
| **1. Economy Arbitrage** | Positive-EV crafting/salvage loops (`EV > 1.0`) and sink/source cap breaches. |
| **2. Drop-Rate & Reality Split** | `100.00% ± 0.001%` tier probability sums and actual-vs-disclosed odds mismatches. |
| **3. Regional Legal & Platform Cert** | Configured statutory probability disclosure rows (**EU-DSA**, **BE-KSC**, **NL-KSA**, **CN-NPPA**, **KR-GIPA-2024**, **JP-CAA**) and store/console cert rules (**Sony TRC-R4099**, **Xbox XR-053**, **Apple 3.1.1**, **Google Play IAP**). |
| **4. L10n & Quest/Store Integrity** | Cross-locale string length validation (**EN/DE/FR/JA/KO**) and quest/store dependency integrity. |
| **5. Economy Antibodies** | Historical failure pattern matching against compiled Confluence postmortems stored in Forge Storage. |

---

## 3. Bounded Jira `blocks` BFS & CJK L10n Width Math

- **Bounded Discovery & Blast-Radius Traversal:**
  - Jira discovery is bounded at `2,000` issues per project query, and static dependency traversal across native `blocks` / `is blocked by` links runs via bounded Breadth-First Search (`maxDepth = 6`). If discovery reaches its ceiling, DropGuard explicitly surfaces the coverage limitation and blocks full-scope authoritative clearance while still reporting subset findings.
  - Separates **direct** impacts from **downstream** transitive dependencies across `economy`, `quest`, `store`, `l10n`, `legal`, `cert`, and `qa` tickets. Pre-indexed lookups keep 500-issue / 120-antibody matching + BFS under `12ms` (`55.1ms -> 11.8ms`).
- **Unicode-Aware CJK L10n Width Math:**
  - Measures localization strings by iterating Unicode code points (`for...of`) rather than UTF-16 `.length`, preventing surrogate-pair double counting on supplementary-plane characters (such as `U+20BB7`), and applies a configurable `1.5x` visual width multiplier to CJK characters against platform UI limits (e.g., `44`-character Sony `TRC-R4099` tooltips).

---

## 4. Write-Safety Contracts, Decision Binding & Separation of Duties

DropGuard enforces five non-negotiable write-safety contracts across UI Kit resolvers and Rovo `CREATE` actions (`execute-recovery-plan`, `compile-release-dossier`):

1. **Server-Owned Reviewed Decisions (`decisionId`) & Native UI Confirmation Boundary:**
   - Rovo `CREATE` actions are strictly **preview/prepare-only**, returning a server-owned `decisionId` bound with full-length SHA-256 state and mutation fingerprints.
   - Consequential Jira/Confluence writes execute exclusively after explicit human confirmation in the native DropGuard UI (`Review Rovo Decision` → confirm), validated for caller authority, freshness, and exact payload match (`NATIVE_UI_CONFIRMATION_REQUIRED` if bypassed from Rovo).
2. **Operation Integrity (`FAIL_IF_EXISTS` & Fail-Closed `UNCERTAIN` Halt):**
   - Uses Forge KVS conditional writes (`FAIL_IF_EXISTS`) for exclusive execution claiming and persists pre-write step intent before mutating Jira or Confluence. Ambiguous or interrupted writes transition to an explicit `UNCERTAIN` state and halt unsafe automatic retries.
3. **`CREATE`-Only Confluence Dossier Policy:**
   - Production dossier publication creates a new Confluence page from the exact reviewed XHTML snapshot. Repeat publishes against an already-published dossier fail closed pre-claim with `DOSSIER_UPDATE_UNSUPPORTED`, leaving V1 untouched.
4. **Separation of Duties (SoD) Anti-Spoofing:**
   - Standard `APPROVE` is blocked (`SEPARATION_OF_DUTIES_VIOLATION`) if the caller is the ticket's `assignee`, `reporter`, or proposer. Authorised overrides require a distinct `LOGGED_OVERRIDE` with written justification (`>= 10` characters) and never erase deterministic findings or turn incomplete evidence into `CLEARED`.
5. **SHA-256 Hash-Chained Ledger:**
   - Every workspace seed, recovery fork, issue sign-off, and dossier publish appends an immutable receipt carrying a SHA-256 hash chained to the previous receipt.

---

## 5. Forge KVS Scaling, Concurrency & Parser Hardening

- **O(1) Ledger Tail Access:** Forge Storage (`storage:app`) receipts and antibodies use verified `:head` pointer indirection and batched reads, reducing append `#121` from `122` KVS `get` calls to `4` (and total reads across `120` appends from `7,380` to `479`), guarded by `MAX_CAS_RETRIES = 32` and a finite `MAX_SLOT_SEQUENCE` probe bound.
- **Bounded Concurrency & Transient Retry:** Jira v3 and Confluence v2 bridges use `pool=4` bounded concurrency, project/metadata memoization, and bounded `Retry-After` backoff on HTTP `429`/`502`/`503` responses—cutting seed HTTP waves from `35` to `12` and recovery waves from `30` to `8`.
- **Linear-Time Confluence Parser:** Replaced backtracking regexes and quadratic tag scanning with linear-time parsing, eliminating ReDoS CPU hangs (`40KB` recipe stall `>1500ms -> 0.39ms`; `114KB` unclosed HTML `225.7ms -> 1.35ms`).
