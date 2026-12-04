# DropGuard — Technical Architecture & Invariants

DropGuard is a serverless Atlassian Forge application (`nodejs22.x`, UI Kit `render: native`, `Runs on Atlassian` eligible) designed around a strict separation between **deterministic verification** and **human-approved Atlassian mutations**.

---

## 1. Deterministic Math Invariants

All economy, probability, compliance, and localization checks run deterministically in pure JavaScript—never delegated to an LLM. Every flagged risk cites an exact Confluence page/rule, Jira issue key, or numeric formula.

- **Directed-Graph Arbitrage Solver:**
  - Models currencies, items, crafting recipes (`inputs -> outputs`), and salvage/sell edges as a directed graph.
  - Evaluates expected value ratios (`EV = outputValue / inputCost`) across multi-hop cycles using bounded DFS with cycle pruning to prevent exponential blowup on dense economy graphs (verified `85.8ms -> 13.9ms` on 50-node dense graphs).
  - Flags positive-EV exploit loops (`EV > 1.0`, e.g., `-15%` crafting cost turning a `1000 -> 1000` recipe into `850 -> 1000`, `EV = 1.1765` / `+17.65%`) alongside sink/source inflation cap breaches.
- **Decimal-Safe Drop-Rate & Reality Split Verification:**
  - Validates pack drop-rate tables against `100.00% ± 0.001%` using decimal-safe arithmetic to avoid IEEE-754 floating-point drift.
  - Compares server-side drop weights against UI-disclosed odds to catch **Reality Splits** (e.g., `2.00%` actual vs. `3.00%` disclosed).

---

## 2. Five-Gate Compliance Engine

Every Pre-Flight Audit computes a deterministic `0–100` Release Readiness Score across five independent gates:

| Gate | Scope & Rules Checked |
| :--- | :--- |
| **1. Economy Arbitrage** | Positive-EV crafting/salvage loops (`EV > 1.0`) and sink/source cap breaches. |
| **2. Drop-Rate & Reality Split** | `100.00% ± 0.001%` tier probability sums and server-vs-disclosed odds mismatches. |
| **3. Regional Legal & Platform Cert** | Statutory probability disclosures (**EU-DSA**, **BE-KSC**, **NL-KSA**, **CN-NPPA**, **KR-GIPA-2024**, **JP-CAA**) and store/console cert rules (**Sony TRC-R4099**, **Xbox XR-053**, **Apple 3.1.1**, **Google Play IAP**). |
| **4. L10n & Quest/Store Integrity** | Cross-locale string length validation (**EN/DE/FR/JA/KO**) and quest/store dependency integrity. |
| **5. Economy Antibodies** | Historical failure pattern matching against compiled Confluence postmortems stored in Forge Storage. |

---

## 3. Jira `blocks` BFS & CJK L10n Width Math

- **Blast-Radius Graph Traversal:**
  - Starting from directly affected economy, pack, or item entities, DropGuard traverses native Jira `blocks` / `is blocked by` links via Breadth-First Search (BFS).
  - Separates **direct** impacts from **downstream** transitive dependencies across `economy`, `quest`, `store`, `l10n`, `legal`, `cert`, and `qa` tickets.
  - Pre-indexed issue/antibody lookups keep 500-issue / 120-antibody matching + BFS under `12ms` (`55.1ms -> 11.8ms`).
- **Unicode-Aware CJK L10n Width Math:**
  - Evaluates localization strings by iterating Unicode code points (`for...of`) rather than UTF-16 `.length`, ensuring supplementary-plane characters (such as `U+20BB7`) are measured accurately without surrogate-pair double counting.
  - Applies a `1.5x` visual width multiplier to CJK characters when checking against platform UI constraints (e.g., `44`-character Sony `TRC-R4099` tooltip limits).

---

## 4. Human-in-the-Loop Mutation Locks & Separation of Duties

DropGuard enforces three non-negotiable write-safety contracts across both UI Kit resolvers and Rovo `CREATE` actions (`execute-recovery-plan`, `compile-release-dossier`):

1. **Preview-Then-Confirm Lock (`confirmed === true`):**
   - Every mutating action defaults to a zero-write read-only preview returning the exact target Jira keys, `dropguard-blocked` labels, native `Sub-task` creations, ADF comments, or Confluence page payload.
   - Execution is rejected unless `confirmed === true` is explicitly supplied after preview.
2. **Separation of Duties (SoD) Anti-Spoofing:**
   - On the Jira Issue Clearance Panel, DropGuard verifies the caller's Atlassian account ID against the ticket's `assignee` and `reporter`.
   - Standard `APPROVE` is blocked (`SEPARATION_OF_DUTIES_VIOLATION`) if the caller is the assignee or reporter.
   - Self-clearance requires switching to `LOGGED_OVERRIDE`, providing a written justification (`>= 10` characters), and explicitly acknowledging the self-override—which is permanently flagged (`SELF_OVERRIDE_AUDITED`) in both Jira comments and the Forge Storage ledger.
3. **SHA-256 Hash-Chained Ledger:**
   - Every workspace seed, recovery fork, issue sign-off, and dossier publish appends an immutable receipt containing a SHA-256 hash chained to the previous receipt.

---

## 5. Forge KVS Scaling, Concurrency & Parser Hardening

- **O(1) Ledger Tail Access:** Forge Storage (`storage:app`) receipts and antibodies use verified `:head` pointer indirection and batched reads, reducing append `#121` from `122` KVS `get` calls to `4` (and total reads across `120` appends from `7,380` to `479`), guarded by `MAX_CAS_RETRIES = 32` and a finite `MAX_SLOT_SEQUENCE` probe bound.
- **Bounded Concurrency & Transient Retry:** Jira v3 and Confluence v2 bridges use `pool=4` bounded concurrency, project/metadata memoization, and bounded `Retry-After` backoff on HTTP `429`/`502`/`503` responses—cutting seed HTTP waves from `35` to `12` and recovery waves from `30` to `8`.
- **Linear-Time Confluence Parser:** Replaced backtracking regexes and quadratic tag scanning with linear-time parsing, eliminating ReDoS CPU hangs (`40KB` recipe stall `>1500ms -> 0.39ms`; `114KB` unclosed HTML `225.7ms -> 1.35ms`).
