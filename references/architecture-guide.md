# Architecture Map Guide

On-demand companion to `SKILL.md` for the Architecture Map role: load it (read-only) in the turn you work `docs/architecture.md` / `ARCHITECTURE.md` / `docs/architecture-overview.md`, together with the backbone's Iron Laws, dispositions, and card gate. This guide carries the role's full admission test, the five slow-changing dimensions, eviction red lines, and worked examples.

## Role and the Read-and-Know-Three Goal

The Architecture Map is written for human architects and maintainers, so they can build a global mental model in one sitting without reading the whole codebase. After reading it, a maintainer knows three things: **where to look** when a question arises; **how to localize** the fault when a flow misbehaves; and **where to change** when extending the business or adapting to external change. Write natural, direct human prose for that reader — zero skill meta-jargon, zero hollow AI filler, zero telegraphic machine-ledger shorthand — and give every surviving project-specific term a first-use plain-language gloss (evict first, then gloss, as in the README guide).

## Iron Law #3: Human Mental Model at Slow-Changing Macro Altitude

The map is **explicitly exempt from Iron Law #2** ("cannot be obtained from source code"): it is synthesized from the codebase's macro structure, and code-readable facts are allowed at this altitude. Its authoritative test is **Pace Layering**: keep only slow-changing C4 L1–L2 macro structure that stays stable across routine code edits — system context and macro data/control flow, layer/module responsibility boundaries, one-way dependency rules, cross-module core business/runtime flows, and system-wide invariants.

There are **zero numeric caps** in this document: no line limits on diagrams, no module-count limits, no flow-count limits. Size is bounded by the slow-change altitude itself — content that no longer sits at C4 L1–L2 macro altitude is evicted by the red lines below, and content that does is kept regardless of how many lines it takes.

## The Five Slow-Changing Dimensions

Combine, adapt, and trim these to the project; a dimension with nothing real to say is omitted, never padded with boilerplate headings.

### 1. Mental Model and Domain Context

The core abstractions and metaphors the system is built around, the business boundary (what the system does and, just as important, what it does not do), the external actors it interacts with, and the ubiquitous language — the domain terms the team uses, each explained once in plain language on first use.

### 2. Layering, Module-Level Codemap, and Dependency Topology

- ASCII/Mermaid topology diagram — line count unlimited; render what the structure needs.
- Layer responsibilities: what each macro unit owns and does NOT own (negative claims must trace to inspected imports, per Step 0 architecture evidence).
- Dependency rules in both directions: the allowed one-way dependency directions, and the prohibitions ("`store/` never imports `sync/`").
- Macro module-level directory mapping (Codemap): depth stops at layers and macro modules; say what each module owns and does not own; never enumerate volatile file inventories.
- **Coarse tree non-circular criterion.** `- file-level or deep directory trees` are evicted; a coarse directory tree whose nodes correspond strictly to the C4 L1–L2 macro packages, containers, layers, or modules named in the map's prose — each owning a distinct responsibility boundary or participating in the dependency rules / core business flows independently named there, with zero individual files and no intra-module subdirectory expansion — passes Iron Law #3: keep it (`[保留]`) when it is the sole enumeration of those macro units, and propose `Merge` (`合并`) into the in-doc module table when one already covers the same macro units (folding any unique entry-point or spatial note; never two duplicate enumerations). Never `Drop` a qualifying coarse tree under a blanket tree ban.
- **Bog-honest drawing.** Never fake an ideal layering the code does not have. When the real structure is muddy, draw it as it is: mark the gravity-center directory where most change concentrates, the `A ⇄ B` historically coupled bog zones where two modules evolve entangled, and the anti-proliferation evolution isolation boundary — the seam that keeps new code out of the bog. An honest map with a marked bog is more useful than a flattering fiction.

### 3. Core vs. Adapters: Extension Seams

Where the pure core business of the DDD / hexagonal kernel lives; where protocol, client, platform, and storage adapters sit and through which abstraction boundary they decouple from the core; the standard extension location for a new business capability, a new command, or a new external adapter; and which core skeletons stay closed to extension. A reader planning a change should land on the right seam without reading source.

### 4. Core Flows and Troubleshooting Anchors

- End-to-end trunk pipelines across modules for the architecturally significant scenarios, each as `Trigger/Actor → participating macro modules and collaboration order → key state/data ownership transitions`, including the key exception and rollback paths — never function-level call stacks, line numbers, or fast-changing branch detail.
- Troubleshooting anchors at module-boundary handoffs: the state transitions and invariant assertions a failure can be bisected against ("the edit is durably in the outbox before any network call; a remote failure leaves the outbox intact").
- Large projects distill the trunk flow and merge isomorphic branches; a super-complex subsystem sinks its detail on demand to `docs/architecture/<subsystem>.md`, keeping the top-level map and the subsystem map as a two-level whole.

### 5. Technical Foundation Matrix and Key Decisions

- Runtime process and deployment topology — what runs where, at the deployment-unit altitude.
- Cross-cutting slow-changing mechanism matrix: persistence and transactions; concurrency and locking; cross-module and cross-language communication; error handling and permission boundaries.
- **Key Decisions & Rejected Alternatives.** Records the trade-offs the user explicitly settled in conversation — never reverse-engineered from code — each with the accepted cost and its revisit condition. An option the user weighed and overturned survives only as a timeless line: "Alternative X: not used because <technical limitation>; revisit only if <condition>" — technical cause and revisit condition, zero timeline narration. A settled decision not yet in code carries the one-line not-yet-in-code status; an idea the user explicitly asks to record that is not yet landed goes here with the same status line.
- **Key References.** `- [Title / Source](URL) — 1–2 sentence digest` of what core insight or methodology was borrowed, adapted, or contrasted.
- **Non-circular provenance gate.** Source code, the entry under audit itself, and agent-generated artifacts never supply the reason, inspiration, or reference lineage for a Key Decisions entry; only the user's explicit statement or confirmation in the conversation counts as verified provenance. Unconfirmed repo prose — including legacy rationale entries — goes on the Change Card under `Ask User (Confirm motive vs. Drop)` tagged `[待用户确认]`, and is never written without confirmation.

## Eviction Red Lines

Hard-evict from the map, citing the violated test on the Change Card:

- `- file-level or deep directory trees` — any tree that lists individual source, test, or config files, or descends into internal subdirectories inside a module that do not own a distinct macro responsibility boundary or cross-module dependency rule in the map's prose (the qualifying coarse tree above is the non-circular exception);
- per-file prompt/config assignment lists;
- internal function, helper, variable, and constant names (`editAllowTwins`, `MAX_BACKOFF_MS`);
- field-level schemas;
- design debate history;
- temporary follow-up debt lists (`记录在案的后续债务`).

`"Where to look"` lookup tables are evaluated **per row**, not as a whole. A mechanical file/test location row (`feature/topic → src/foo.ts, test/foo.test.ts` that merely indexes where a module's code or unit tests live) fails both Iron Law #3 (a fast-changing C4 L3–L4 file inventory: it churns at per-commit velocity and drifts on routine edits) and Iron Law #2 (layout-inferable locations), so it is `Drop`ped outright — never moved into `AGENTS.md`. Only an individual row encoding a code/config-verified non-inferable cross-file co-change coupling, or a non-obvious runnable `Change → Verification` command not yet in `AGENTS.md`, is routed via `Move to Existing Doc` into `AGENTS.md` as a concise rule — and per the Step 0 evidence guard it must trace to inspected source code, manifests, CI, or tests (otherwise tagged `[待用户确认]` and excluded from writes until confirmed).

Every eviction citation in this document rests on Pace Layering — per-commit change velocity and drift rot at C4 L3–L4 altitude — never on code readability: the map is exempt from Iron Law #2, so "the code shows it" is not an eviction reason here.

## Two-Axis Orthogonality Guard

Exemption from Iron Law #2 ("code-readable facts are allowed here") and enforcement of Iron Law #3 (Pace Layering) are orthogonal. When a user challenges an eviction by noting the map is for human readers and need not delete code-readable facts, re-verify the item's altitude: withdraw `Drop` for a qualifying C4 L1–L2 coarse macro tree (`[保留]` or `Merge`), but keep `Drop` as the recommended disposition on the Change Card for C4 L3–L4 fast-changing inventories (mechanical `"Where to look"` rows, file-level/deep trees, per-file prompt/config assignment lists, internal function/constant names), explaining that the eviction rests on per-commit change velocity and drift rot — never code readability — while honoring any user card exclusion (`除 N 外` / `只改 ...`) with 0 writes.

## Right-Sizing by Structure

Skip the map for a single-module package or a simple linear call chain visible from the top-level entry point (`cli → parser → formatter`); name that comparison when you decline it. Add the map only when multiple decoupled modules/layers interact across non-obvious boundaries and cross-module business/runtime flows.

Ownership tie-break with `AGENTS.md`: the map owns macro topology, layer boundaries, dependency directions, cross-module flows, and the Key Decisions record; `AGENTS.md` owns commands, co-change lists, coding prohibitions, and doc-sync triggers.

## Worked Examples

### A6. Architecture Map — Volatile Detail Evicted, Macro Boundaries and a Core Flow Kept

**Seed (to rewrite).** `docs/architecture.md` contains:

```text
## System context
The CLI reads local files, applies edits, and syncs them through a background queue;
the sync layer reaches the remote store over HTTPS and lies behind the CLI.

## Layer responsibilities
- `cli/` — argument parsing and user-facing output; it does not own persistence.
- `sync/` — outbox, retry, and conflict detection; it does not render output.
- `store/` — durable persistence; it does not decide when to sync.

## Dependency rules
`cli → sync → store`, plus `sync → remote API`. No reverse imports: `store/` never
imports `sync/`, and `sync/` never imports `cli/`.

## Invariants & fault boundaries
Every edit is persisted to the outbox before any network call; a failed sync leaves
the outbox intact, so a remote failure never loses a local edit.

## Where to look
| Change / problem | Files |
|---|---|
| retry backoff | src/sync/retry.ts, test/sync/retry.test.ts |
| auth token refresh | src/auth/token.ts, test/auth/token.test.ts |

## Sync internals
`MAX_BACKOFF_MS = 1800000`; `editAllowTwins()` deduplicates queue entries.

## Follow-up Debt
- Split src/sync/queue.ts once it passes 800 lines.
- Rename `legacyFlush()` after the next release.
```

**Result (after).**

```text
<!-- docanchor:managed -->
## System context
The CLI reads local files, applies edits, and syncs them through a background queue;
the sync layer reaches the remote store over HTTPS and lies behind the CLI.

## Layer responsibilities
- `cli/` — argument parsing and user-facing output; it does not own persistence.
- `sync/` — outbox, retry, and conflict detection; it does not render output.
- `store/` — durable persistence; it does not decide when to sync.

## Core business flow: edit → sync
1. Trigger: the user edits a file through `cli/`.
2. `cli/` validates the edit and hands it to `sync/`, which records it in the outbox
   and returns control; `store/` is not on this path.
3. In the background, `sync/` drains the outbox to the remote store; the edit's
   durable owner moves from `sync/`'s outbox to the remote store only after the
   remote store acknowledges it.
4. Guaranteed invariant: a remote failure leaves the outbox intact, so the edit is
   never lost and is retried on the next drain.

## Dependency rules
`cli → sync → store`, plus `sync → remote API`. No reverse imports: `store/` never
imports `sync/`, and `sync/` never imports `cli/`.

## Invariants & fault boundaries
Every edit is persisted to the outbox before any network call; a failed sync leaves
the outbox intact, so a remote failure never loses a local edit.
```

**Disposition:** the `Where to look` file/test table, the internal constants and helper name (`MAX_BACKOFF_MS`, `editAllowTwins`), and the `Follow-up Debt` list are all `Drop` under **Iron Law #3 (human mental model at slow-changing macro altitude / Pace Layering)** — per-file lookup rows and internal function/constant names sit at fast-changing C4 L3–L4 commit velocity and drift on routine commits, and the debt list is temporary. Mechanical file/test lookup rows also fail Iron Law #2, so they are dropped outright rather than moved to `AGENTS.md`; a code-verified cross-file co-change coupling row, by contrast, would be moved as a concise one-line rule. A coarse directory tree whose nodes correspond strictly to the macro layers named in the map's prose, with zero individual files, passes Iron Law #3 — or uses `Merge` if it duplicates the layer responsibilities list — whereas a file-level or deep internal tree is `Drop`. The macro module roles, the one-way dependency rules, the new module-interaction-altitude core flow (trigger → participating modules and collaboration order → state-ownership transition and guaranteed invariant, with zero function call stacks), and the persist-before-sync invariant are `[保留]`: they are slow-changing macro structure. The file now opens with `<!-- docanchor:managed -->` on line 1, so it is managed and Trigger 2 may maintain it. Each negative boundary claim ("does not own persistence") was checked against the module's imports; a claim that could not be verified that way would carry `[待用户确认]` and stay out of the write until confirmed.

### A5. Key Decisions Record — Trade-Offs and References Distilled into Dimension 5

**Seed (to rewrite).** A legacy design-rationale-style page carrying code mechanics and a debate log:

```text
## Outbox retry backoff
To meet the need for reliable sync, under flaky-network constraints, we use
`computeBackoff(attempt, baseMs=1800000)` in src/outbox/retry.ts.

## 2024-05 sync discussion
[C1] 2024-05-11: first we pushed every edit immediately (v0.3).
[R2] H020: switched to a local outbox after users lost edits on flaky networks.
[Q3] Exponential or linear retry backoff?
[A4] Exponential, settled 2024-05-12.
The outbox is a JSON array written by src/outbox/store.ts with fs.writeFileSync.

## Local-first inspiration
Chosen because the team was inspired by the Ink & Switch local-first essay:
an edit must survive a dropped connection and sync later.

## Lock file
A separate lock file exists because it was easier at the time.
```

**Result (after) — dimension 5 of the managed Architecture Map.**

```text
## Key Decisions
### Local-first architecture
The product is built local-first: every edit goes into a local outbox — a queue of
edits waiting to reach the server — and syncs in the background, so an edit survives
a dropped connection. The accepted cost is eventual consistency and manual conflict
resolution. Revisit if the product ever requires real-time collaborative editing.
Rejected alternative: push each edit immediately — not used because a dropped
connection loses the edit.
Status: decision settled; outbox landing in progress (not yet fully in code).

### Key references
- [Local-first software](https://www.inkandswitch.com/local-first/) — framed the
  offline-first, background-sync model and its eventual-consistency trade-off.
```

**Disposition:** the `computeBackoff(...)` mechanics and the outbox file-format walkthrough are implementation detail at fast-changing C4 L3–L4 altitude — they live at the source sites as comments under the L1 comment laws, never in the map (Iron Law #3). The `[C1]`/`[R2]`/`[Q3]`/`[A4]` debate log with hop and timestamp tags is stripped into one conclusion-only paragraph (current-state discipline). The surviving term "outbox" gets a first-use plain-language gloss via `Rewrite in Place` (`改写/补释`) — the code identifier `src/outbox/` stays verbatim while the prose explains it once. The local-first inspiration and its reference were stated by the user in the conversation, so they are distilled in place with the settled decision, the accepted trade-off, and the revisit condition; the push-each-edit-immediately option was weighed and overturned by the user in that same conversation, so it survives only as the timeless `Rejected Alternatives` line with its technical cause. The lock-file motive has no user confirmation in the conversation, so it is `Ask User (Confirm motive vs. Drop)`, tagged `[待用户确认]` — never self-verified from code or repo prose, written only if the user confirms. An idea the user explicitly asked to record that is not yet landed lands in the Key Decisions record with its not-yet-in-code status line.
