# README Guide

On-demand companion to `SKILL.md` for the README role: load it (read-only) in the turn you work `README.md`, together with the backbone's Iron Laws, dispositions, and card gate. This guide carries the role's full admission test, heuristic dimensions, comparator rules, and worked examples.

## Role and Core Question

`README.md` is read by external users and callers deciding whether to adopt the project. It must answer one question: *"should I use this, and how?"* — so a reader can discover, evaluate, install, deploy, invoke, and trust the software entirely from the outside, without reading or modifying source code.

## Iron Law #1: Information Hiding & the Version-Stability Black-Box Test

Authoritative admission test: *"Does an external user or caller need this fact to discover, evaluate, install, deploy, invoke, or trust the software from the outside without reading or modifying source code?"* Any fact that fails it is hard-evicted (0 lines, at any repo size).

The version-upgrade instability test applies **only to internal white-box mechanisms behind the public interface**. A fact that is such a mechanism is hard-evicted when it changes across version upgrades, because nothing outside the implementation can rely on it:

- internal storage or lock mechanics (`SQLite WAL`, `.undo-pending.json`);
- private identifiers (`live_refs == 0`);
- SQL clauses (`LIMIT 3`);
- internal self-heal pipelines and internal ranking thresholds.

Public user-facing contracts pass the admission test and are kept, **even though they may change across versions**: observable data/privacy paths, CLI flags and CLI contracts, install/deploy/quickstart guidance, and active public deprecation notices (`--old is deprecated, use --new`). The version-stability clause never evicts a public contract.

## Engineering SEO Dimensions

- Open with `# <Project Name>` and a one-sentence positioning tagline naming the category, the problem solved, and the target scenario, worded so it can be mirrored in the GitHub repository's `Description` and `Topics`.
- Frame the opening background and problem in the natural technical query terms developers actually search for — only the project's real domain vocabulary, zero keyword stuffing.
- Organize with clear task-oriented semantic `H2` / `H3` headings.

## Install and Quickstart Come Early

Present a copy-pasteable install/deploy and quickstart path early in the document, before any deep dive. Every command, flag, and path must trace to an inspected repository file or explicit user input (Step 0 evidence guard), otherwise tag it `[待用户确认]` and keep it out of the write until confirmed.

## Observable Data / Privacy Contract

If the project touches user data, state a concise, code-backed data/privacy contract — where data lives, what leaves the machine, and what is sent to which endpoints. This is an observable external contract: it passes Iron Law #1 and stays. Never describe the internal mechanism that implements it; that mechanism is a white-box detail behind the public interface.

## CLI Fold Comparator and the `docs/cli.md` Split

Evaluate a public CLI/API usage block **after** the Iron Law #1 evictions run, under relative comparators — never a numeric cap:

- **Fold** the block inline in `README.md` only while **no dedicated public CLI/API usage reference file exists on disk** AND the block stays shorter than the surviving core landing-page sections combined (background + capabilities + install/quickstart).
- When a dedicated usage reference file (`docs/cli.md`, `docs/deployment.md`) already exists on disk, apply the single-source split: `Drop` from `README.md` the exhaustive usage lines that the existing reference file already carries on disk and that match the current code-backed CLI/config contract (citing `<reference-file>#<section>` under the disposition rules — never dropping accurate `README.md` lines in favor of a stale topic doc), and use `Move to Existing Doc` (target exists) or `Ask User (Drop vs. Create & Move)` (target missing) only for the net-new exhaustive usage lines not yet in the reference file — appended via that one consent-gated card item without adding a managed sentinel to the reference file — keeping representative examples inline and a link-out in `README.md`.

The comparator is the reader's job, not a line count: when a reference file already exists on disk, link out even for a table that would fit inline; when the usage block would outweigh the surviving core sections, keep representative examples and link out.

## Human Prose, First-Use Gloss, Evict-Before-Gloss

`README.md` is read by humans, so write natural, direct human prose tailored to the external-user role: zero skill meta-jargon ("Iron Law", "archetype", "heuristic lens", "pace layering"), zero hollow AI filler, zero telegraphic machine-ledger shorthand.

Run the Iron Law #1 evictions **first**. For any project-specific term, custom abstraction, or specialized concept that **survives**, give a brief plain-language definitional gloss on its **first occurrence** — a short parenthetical, a concrete one-line example, or an everyday analogy — while keeping code identifiers, CLI commands, flags, paths, and config keys verbatim. A gloss must trace to inspected repo files or standard domain terminology (otherwise tag it `[待用户确认]`), and it never invents a design motive: an unexplained motive in the Architecture Map's Key Decisions record is `Ask User (Confirm motive vs. Drop)`, not a gloss.

## Red-Line Eviction List

Hard-evict from `README.md`, citing the violated test on the Change Card:

- white-box internals: storage/lock mechanics, self-heal pipelines, ranking thresholds;
- code variables, private identifiers, SQL clauses, internal config dumps;
- design debates and decision history (settled trade-offs belong, if anywhere, in the Architecture Map's Key Decisions record under its provenance gate — never as README prose);
- past-tense version notes and chronological change logs (current-state discipline; history belongs to Git).

## Example: White-Box Mechanics Evicted to 0 Lines

**Seed (to evict).**

```text
## How storage works
Ledger rows are appended with `INSERT ... WHERE live_refs == 0 LIMIT 3`.
SQLite runs in WAL mode; a `.undo-pending.json` sidecar records in-flight rollbacks,
and the self-heal pipeline re-ranks hot rows every 30 seconds.
```

**Result (after):** all of it is removed — 0 lines of replacement. External users never need storage, lock, or ranking mechanics to evaluate, install, or invoke the tool, and these mechanics change across version upgrades behind the public interface.

**Disposition:** `Drop` for each mechanic; reason = Iron Law #1 (information hiding / version-stability black-box test fails). An observable contract that passes the test — e.g. "data stays on your machine under `~/.local/share/<app>/`" — is kept instead.

## Example: CLI Usage Block Under the Fold Comparator

**Case A — a compact flag table, no usage reference file on disk.** After the Iron Law #1 evictions run, `Fold`: keep the table inline in `README.md`, because no dedicated public CLI/API usage reference file exists on disk **and** the table stays shorter than the surviving core landing-page sections combined (background + capabilities + install/quickstart).

**Case B — an exhaustive flag reference, or a `docs/cli.md` reference already on disk.** Do not inline all of it. When a dedicated usage reference file (`docs/cli.md`, `docs/deployment.md`) already exists on disk, apply the single-source split: `Drop` from `README.md` the exhaustive usage lines that `docs/cli.md#<section>` already carries and that match the current code (never dropping accurate `README.md` lines in favor of a stale topic doc), and `Move to Existing Doc` as a card-approved, non-enrolling append only for the net-new exhaustive lines not yet in the reference file (appended without writing a managed sentinel), keeping representative usage examples inline and a link to the full reference. `Ask User (Drop vs. Create & Move)` when no reference file exists on disk.

**Rule of thumb:** the comparator is the reader's job, not a line count. When a reference file already exists on disk, link out even for a table that would fit inline; when the usage block would outweigh the surviving core sections, keep representative examples and link out.
