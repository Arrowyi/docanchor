# Agent Instructions Guide

On-demand companion to `SKILL.md` for the Agent Instructions role: load it (read-only) in the turn you work `AGENTS.md` / `CLAUDE.md`, together with the backbone's Iron Laws, dispositions, and card gate. This guide carries the role's dual-axis admission test, the L0–L3 funnel, pointer rules, and worked examples.

## Role and Core Question

`AGENTS.md` / `CLAUDE.md` is read by coding agents in standing context: keep it high-density, operational, and direct, with exact commands. It must answer one question: *"what would I get wrong, and what would cost me multi-step exploration to learn?"*

## Iron Law #2: Non-Inferable × Slow-Changing (Dual Axis)

Authoritative test: *"Would a competent coding agent either get this wrong on its first try — repo-specific non-default conventions, cross-file co-change coupling, present-tense absence invariants, gotchas — or waste multi-step exploration rediscovering it — exact build/lint/test commands and the `Change → Verification` map, progressive-disclosure routing pointers to the repo's existing deeper reference docs?"*

Admission is a dual axis, and **both axes must pass**:

- **Non-inferable.** Anything a competent agent can directly obtain from source code, directory layout, or project configuration files (`package.json`, `pyproject.toml`, `Cargo.toml`, `tsconfig.json`, `Makefile`, linter/formatter configs) is hard-evicted.
- **Slow-changing.** A fact that survives the first axis but churns with routine commits still gets evicted: standing context is the wrong home for fast-moving detail, and frequent edits rot the file. Volatile code minutiae fail this axis even when nothing else in the repo records them.

Eviction list (cite the violated axis on the Change Card):

- directory trees;
- module-by-module summaries;
- mechanical script or dependency dumps taken from config files;
- duplicated config tables;
- volatile code minutiae;
- dead routing pointers;
- temporary debt lists.

Local reasons for code behavior live at the source site as comments (L1 below), never here.

## The L0–L3 Funnel (Language-Agnostic, Zero Numeric Caps)

The funnel applies to Java, Rust, C/C++, Python, and mixed polyglot trees alike, and it carries **no numeric size limits anywhere** — size is bounded by the two admission axes, not by counts.

### L0 — Change Domain → Minimal Sufficient Verification

- Map each change domain to the **minimal sufficient verification command set**: the smallest set of build/lint/typecheck/test commands that fully covers a change in that domain, including cross-language and cross-module ripple (a change in a lower layer runs its dependents' tests; a wire-protocol or persisted-contract change runs its conformance checks) plus incremental verification for partially landed work. Keep the map as the resident `Change → Verification` table — it is the canonical non-inferable content of this role.
- Convert high-frequency mistake red lines into automated enforcement first: a project test or static-check script beats a prose warning, because automation cannot be skimmed past. Only red lines that resist automation stay as prose.

### L1 — Source-Comment Restraint (Two Laws)

Source is the right home for local reasons; `AGENTS.md` never imports them. Source comments follow two laws, and there is **no numeric line cap** — complex core logic may be commented as fully as it needs:

1. **No surface restatement.** A comment never re-narrates what the code visibly does (What). It earns its place only by carrying complex core logic, counterintuitive trade-offs (Why), or easy-to-hit pitfalls (Gotcha).
2. **Strong match with the code.** A comment must match the code it annotates; changing code updates its comments in the same change, and a comment that no longer matches is drifted and gets fixed or removed in that change.

Both laws are current-state discipline: a comment carries no "formerly" or "abolished" history notes — history belongs to Git.

### L2 — Root File: Imperative Red Lines, Deep Links, Bounded Pointers

- Keep simple imperative red-line conclusions resident in the root file — they are visible 100% of the time ("Do not use external runtime imports in `dist/`").
- Push long background and multi-step procedures to deeper documents, ending the sentence with the on-demand read path ("see `docs/release-checklist.md` before tagging").
- **Routing pointer admission (bounded).** From the repository documents inspected in Step 0 (`docs/*`, `references/*`, root `.md` files), add a one-line pointer ("when doing X, read `<path>`") **only** for an existing authoritative engineering document that a coding agent must consult before modifying related code and that is not auto-loaded into standing context — such as a managed or unmanaged Architecture Map, a protocol/API spec under `references/*` or `docs/*`, or an existing `docs/adr/` suite. Never propose a pointer to a non-existent document unless another item `[变更 M]` on the same card creates it (declared `[依赖变更 M]`).
- **Convergence sync cue.** Include a portable, tool-agnostic convergence sync rule tailored strictly to the **managed** governed docs in the repo (or those being created or enrolled on the same card). Use this template, keeping only the clauses whose target is managed: *"When the user settles a high-level design inspiration, methodology reference, or paradigm decision, propose synthesizing it in place into the Key Decisions record of the managed `<architecture-map-path>` (with `docanchor` if available); when a landed code change alters C4 L1–L2 macro module boundaries, one-way dependency directions, cross-module core business flows, or system-wide invariants, propose syncing `<architecture-map-path>` in the same turn before finishing."* Include a clause only when its target is managed (or is created or enrolled on the same card).

### L3 — Subdirectory and Topic Docs

Offload single-submodule or single-task procedures to subdirectory or reference files, with the L2 pointer naming when to read them. When Path 1 is explicitly invoked on a subdirectory `AGENTS.md`, audit it relative to its own subtree.

## Single Canonical File + 2-Line Thin Pointer

Never maintain two full copies of `AGENTS.md` and `CLAUDE.md`:

- Keep one canonical file (default `AGENTS.md`, or `CLAUDE.md` in Claude-only repos).
- When both are needed for multi-agent compatibility, the second file is a **2-line managed pointer**: line 1 `<!-- docanchor:managed -->`, line 2 `@AGENTS.md`. Create it only with user consent; the card discloses the line-1 sentinel write so a repo whose strict MDX doc-site parser rejects HTML comments can decline the pointer entirely.
- Existing dual full copies are flagged in Path 2 for consolidation.

## Example: Directory Tree Evicted, Verification Map Kept

**Seed (to evict).**

```text
## Layout
src/
  parser/
  store/
  cli/
tests/
```

**Seed (to keep).**

```text
## Change → Verification
| Change | Run |
|---|---|
| src/parser/** | python -m pytest tests/parser |
| src/store/**  | python -m pytest tests/store && python -m mypy src/store |
```

**Result (after):** the directory tree is gone (a file search answers it in one step), while the `Change → Verification` table stays — an agent cannot rediscover that map without multi-step exploration.

**Disposition:** `Drop` the tree (Iron Law #2, static fact obtainable from directory layout); `[保留]` the verification map (the dual-axis test passes: first-try mistake cost and multi-step exploration cost, and the map changes slowly).

## Example: Dual Full Copies → One Canonical + 2-Line Managed Pointer

**Seed (to fix).** `AGENTS.md` and `CLAUDE.md` both contain the same full body.

**Result (after).** Keep `AGENTS.md` as the sole canonical file. Replace the full `CLAUDE.md` body with a 2-line managed pointer:

```text
<!-- docanchor:managed -->
@AGENTS.md
```

**Disposition:** the duplicate body is `Drop` (already present in `AGENTS.md#<section>` at proposal time); adding the pointer is one numbered `[变更]` item (action `纳管` for an existing second file, or `新建` for a fresh pointer), flagged in Path 2 as consolidation. When consolidating an existing unmarked `CLAUDE.md`, item `[变更 N · 纳管]` enrolls `CLAUDE.md` by writing the 2-line managed pointer into it, and the duplicate-body `Drop` declares `[依赖变更 N]` on that enrollment item (or both are packaged into that single indivisible consolidation item); for a fresh pointer file, the action is `新建`. A repo whose strict MDX doc-site parser rejects HTML comments can decline the pointer entirely.
