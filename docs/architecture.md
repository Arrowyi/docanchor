<!-- docanchor:managed -->
# Architecture

docanchor is a boundary guard for a repository's three top-level engineering documents. This page describes how the skill itself is built — its mental model, its layering, its core and adapter split, its main flows, and the technical mechanisms and settled decisions behind them. After reading it, a maintainer knows where to look when a question arises, how to localize a fault when install or sync misbehaves, and where to change when extending the tool.

The product has no runtime: it is a rule payload that a coding agent loads, plus an installer that places that payload into agent clients' skill directories. Everything below describes those two halves.

## 1. Mental model

docanchor guards the boundaries between three orthogonal top-level documents, each written for a different reader and each answering one question:

- `README.md` — for outside users: can I evaluate, install, and invoke this software without reading its source?
- `AGENTS.md` / `CLAUDE.md` — for coding agents in standing context: what would I get wrong, and what would cost me multi-step exploration to learn?
- `docs/architecture.md` — for human architects and maintainers: what is the macro structure, and which settled trade-offs and their rejected alternatives produced it?

A fact lives in exactly one obvious place; the guard's job is to keep each document from absorbing the others' content — white-box mechanics out of the README, volatile code detail out of the agent instructions, fast-changing inventories out of the architecture map. It audits, proposes, and records; it never edits a document the user has not enrolled, and it never makes a project conform to a workflow.

The rule payload is deliberately layered for reading cost. `SKILL.md` carries only the backbone — the three document roles, the ownership-sentinel rules, the three admission rules in summary, the routing between them, and the approval gate. Each document's full admission test, heuristic dimensions, and worked examples live in one dedicated guide under `references/`, and an agent working a single document reads exactly that document's guide and never the other two. The architecture record inside the third document also carries a provenance rule with no equivalent in the other two: only what the user explicitly states or confirms may be recorded as a decision's reason — the code can confirm that a mechanism exists, never why.

## 2. Layering and code map

The repository splits into five macro modules, each owning one responsibility:

```text
SKILL.md                          rule backbone: roles, sentinel rules, admission
                                  rules, routing, approval gate — shipped payload
references/                       three per-role guides (readme / agents /
                                  architecture), read-only on demand — shipped payload
scripts/                          installer (install.py), its POSIX wrapper
                                  (install.sh), and the slash-command template
                                  (templates/docanchor.md)
tests/                            dev-only installer suite (test_install.py) and
                                  manual skill-behavior fixtures
                                  (acceptance-fixtures.md)
README.md, AGENTS.md,             this repo's own governed documents — never
docs/architecture.md              shipped, subject to the skill's own rules
```

Depth stops at these macro modules. What each owns and does not own:

- `SKILL.md` — owns the rules an agent follows in conversation; does not own install behavior or per-role admission detail.
- `references/` — owns the per-role admission tests and examples; never written to by the installer beyond verbatim copying, never executed.
- `scripts/` — owns everything that lands on disk in a client's directories: payload copying, manifests, locking, migration, uninstall; does not own any rule content.
- `tests/` — owns verification of the installer and payload-shape assertions; ships nowhere.
- the three governed repo documents — own this repository's own outward-facing, agent-facing, and architecture-facing prose.

Dependencies run one way:

- `scripts/` reads the payload (`SKILL.md`, `references/`) and copies it byte-for-byte into installed roots, and reads the command template to install command files.
- `tests/` asserts against everything in the repository: installer behavior, payload hashes and shape, fixtures, and the governed documents' sentinels.
- Nothing runs the other direction: the payload never imports or reads `scripts/`, the guides never read the installer, and the installer never rewrites the governed repo documents. A change to rule content and a change to install mechanics are therefore independent until a test asserts their contract (payload file list, manifest version, sentinel lines).

## 3. Core vs. adapters: extension seams

The core is the rule payload — `SKILL.md` plus the three guides. It is a closed skeleton: its content changes only through deliberate rule edits, and neither the installer nor any client adapter transforms it. The installer copies it verbatim or not at all.

The adapter surface is the client matrix in the installer. Each supported client is one entry describing where its skill root and (optionally) its command file live:

| Client | Skill root | Command file |
|---|---|---|
| opencode | `~/.config/opencode/skills/docanchor` | `~/.config/opencode/commands/docanchor.md` |
| claude | `~/.claude/skills/docanchor` | `~/.claude/commands/docanchor.md` |
| cursor | `~/.cursor/skills/docanchor` | — |
| codex | `~/.agents/skills/docanchor` | — (plus a per-directory `--project` mode under `./.agents/skills/docanchor`) |

The standard extension point for a new client is one new entry in that matrix — a skill root path, an optional command path, and a scope. The command template (`scripts/templates/docanchor.md`) is the one file that knows about slash-command frontmatter; a client whose commands work differently adapter-fits there, not in the core.

A dedicated migration layer sits beside the adapter matrix: pre-rename eng-doc-guard installs are recognized by their legacy manifest and command-sentinel names and are migrated to docanchor — or safely refused — by the same installer, so the core never learns about legacy naming. This is the only module whose reason to exist is backward compatibility, and its upgrade path is a public contract documented in `README.md`.

## 4. Main flows and troubleshooting anchors

**Install.** One pass over the selected client targets:

1. Acquire the cross-process install lock (or abort if a live run holds it, or break a provably stale one).
2. Recover: unconditionally remove leftover staging directories and stale backups from a previously interrupted run, restoring an interrupted swap's backup to the root path first.
3. Preflight, across every target before any write: each skill root must be either absent, a validly manifested docanchor root whose installed files still match the SHA-256 hashes recorded in the manifest (a user-modified file aborts the run unless `--force`), or a migratable legacy root; each command file must be absent, docanchor-owned, or a migratable legacy command. Preflight is all-or-nothing — one bad target aborts the whole run with zero writes.
4. Stage and swap, root by root: copy the payload into a staging directory, write the manifest, then atomically swap it into place, keeping the previous root as a `.docanchor.bak` directory beside the root in the same parent directory.
5. After every new root is in place, remove the legacy roots and commands that preflight proved migratable — legacy command first, then legacy root, per target.

Invariants worth bisecting against: a failed run leaves either zero changed roots or a prefix of fully swapped roots — never a half-populated root; the `.docanchor.bak` directory at `<parent>/.docanchor.bak` is the pre-swap copy of the root that used to sit at that path; a leftover `.docanchor.tmp.*` staging directory is the incomplete copy of a root and is removed by the next run's recover step. There is no rollback by design: a run that fails at target 2 after target 1 was swapped leaves mixed versions, and the next no-argument lockstep run heals every root.

**Uninstall.** The mirror image: a skill root is deleted when its manifest proves ownership, even if some of its files were edited locally — the uninstaller prints a warning listing them and removes the root anyway. A command file is deleted only when its sentinel and its recorded hash prove ownership; a user-modified, foreign, or orphaned command file is kept with a message, and symlinks or anything without proof of ownership are kept untouched. The uninstall path reads no `--force`: that flag exists only on the install side, where it lets a user-modified managed file be overwritten instead of blocking the run.

**Change approval.** In conversation, the skill writes a document only after a one-screen numbered change card is shown and approved, with the approval bound to the card shown in the immediately preceding reply; unapproved or expired cards expire with zero writes, and headless or subagent runs print the card and write nothing. The installer shares the same spirit from the other side: it never rewrites an installed file a user has edited unless `--force` says so.

## 5. Technical foundation and key decisions

### Mechanism matrix

- **Concurrency: lock file.** A single lock file sits at the user's home directory, so the installer serializes all of its runs — every client's install and uninstall — against one global lock. It holds the owning process's PID and a timestamp. A lock is stale when its process is gone (checked on POSIX) or older than an age threshold, and a stale lock is broken and retaken; a live lock aborts the run. Windows gets the age-based path only, as a documented best-effort.
- **Atomicity: staging plus rename.** Every new root is fully assembled in a staging directory, then swapped in with a rename; the previous root is kept as a `.docanchor.bak` directory beside the root in the same parent so an interrupted swap can be recovered, and recovery runs before preflight on every subsequent invocation.
- **Integrity: manifest with SHA-256.** Each installed root carries a manifest recording the tool version and the SHA-256 of every shipped payload file, and the installer records the command file's hash. The installer re-verifies these on the next run: user-modified installed files block the upgrade until `--force`, and the test suite re-checks the shipped payload's hashes against the repository.
- **Migration safety red lines.** A legacy root or command is deleted only when its legacy manifest — or a recorded hash match — proves the tool owns it; symlinks are never followed or deleted, unmanaged directories and foreign command files are never deleted even under `--force`, and legacy removal happens only after the new install has fully succeeded. Outside the manifest-listed skill roots and the command files that carry the tool's own managed marker, the installer never touches any global agent instruction file. When a legacy root's deletion fails mid-way, it is first renamed aside into a tool-named staging path that the next run's recovery unconditionally cleans, so the original path never holds a half-deleted root with its manifest already gone.

### Key decisions & rejected alternatives

These are the settled trade-offs behind the mechanisms above. Each records the accepted cost, the rejected alternative, and the condition under which the decision is worth revisiting. Every recorded motive comes from an explicit call the user made in a working session; none is reverse-engineered from the code, and a motive without the user's confirmation is never written down.

- **A lightweight boundary guard, not a process framework.** docanchor audits, proposes, and records; it never makes a project conform to a spec, a phase, or a workflow, and it is advisory toward documentation a project already maintains — foreign design, architecture, and decision suites get chat suggestions, never edits. Adoption has to stay cheap for teams of any size and style. The accepted cost is that it cannot enforce documentation discipline the way heavier tooling does: it protects boundaries and records intent, and leaves compliance to the team. Rejected alternative: spec-driven per-feature process frameworks — not used because they turn a documentation aid into mandatory process every contributor must follow. Revisit only if users consistently ask for enforced gates, or if agent clients ship a native package manager that supersedes manifest-tracked installs.
- **In-file ownership sentinel.** A document is managed when the invisible HTML-comment marker `<!-- docanchor:managed -->` opens it (documents enrolled before the rename carry the equivalent legacy marker and stay governed). The file carries its own status, so a person, a diff, and the agent agree on ownership without any external bookkeeping, and opting out means deleting one line. Rejected alternative: a repository-root config or ledger file listing the documents the tool owns — not used because it pollutes a target repository with a tool-specific dotfile and creates a two-file synchronization hazard on every rename or delete. Revisit only if in-file HTML-comment markers break a mainstream Markdown toolchain that cannot be handled by leaving those files un-enrolled. Second rejected alternative: implicit path-based takeover, where any document at a conventional path is assumed to be the tool's to rewrite — not used because assuming ownership of pre-existing, hand-crafted files risks unwanted rewrites on documents the author never asked the tool to touch. Revisit only if users explicitly ask for an opt-out mode aimed at greenfield repositories.
- **Non-circular provenance for recorded decisions.** The Key Decisions record holds only trade-offs the user explicitly stated or confirmed in conversation; source code, the document under audit, and agent-generated artifacts can never supply a decision's motive. The gate is non-circular because the document cannot vouch for its own reasoning, which is why unconfirmed legacy prose is routed to the user for a confirm-or-drop decision instead of being verified by the agent. The accepted cost is that a motive we could plausibly infer stays unrecorded until someone states it.
- **Distillation by principle, never by a fixed size.** Documents are trimmed to content that passes each one's admission test; no fixed section count, line limit, or entry cap applies anywhere, because any fixed number is wrong for some project and quietly invites deleting valid content just to hit it. Reasons local to one file or one mechanism belong in a source comment next to the code; the documents keep only the high-level layer. As the codebase grows, entries merge or lift to a coarser level instead of multiplying, and an entry that still earns its place is never dropped for length. Rejected alternatives: a per-mechanism entry template that forces every mechanism into the same need/approach/cost sentence — not used because it induces code narration and post-hoc motives; and fixed line or entry caps — not used because they reward deletion over distillation. Revisit if a document still bloats while every entry passes its admission test.
- **Human prose alongside agent density.** The README and the architecture map are written as natural, direct prose for their human readers, with a plain-language explanation the first time a project-specific term appears; the agent-instructions file is read by a coding agent in standing context, so it stays dense, operational, and exact. The same fact can read differently across documents by design; each optimizes for its own reader.
- **Same-turn approval cards, marker-aware and fail-closed.** The skill stays silent during routine coding and debugging and speaks at exactly two convergence points — a user-settled high-level design decision, and landed code that alters an enrolled architecture map's macro boundaries — piggybacking a one-screen numbered card onto the same reply instead of spending an extra pre-ask turn. Both triggers respect ownership: the architecture trigger fires only when a managed map exists. Consent is fail-closed: an approval authorizes a card only when that card was the immediately preceding message, and an expired card is shown again before anything is written; subagent and headless runs never emit trigger cards and write nothing on explicit invocation. The accepted cost is one extra round-trip per card — the price of never writing a document the user did not approve. Revisit if users ask for a trusted auto-apply mode for specific change types.

### Key references

- [ARCHITECTURE.md — matklad](https://matklad.github.io/2021/02/06/ARCHITECTURE.md.html) — Record only what is unlikely to change often; boundaries and a coarse structural map beat detailed per-module walkthroughs.
- [Design Rationale Systems: Understanding the Issues — Jintae Lee, IEEE Intelligent Systems 12(3), 1997, DOI 10.1109/64.592267](https://www.computer.org/csdl/magazine/ex/1997/03/x3078/13rRUwhpBHf) — The classic map of design-rationale capture issues; the source of the warning that rationale reconstructed post-hoc from artifacts loses the original reasoning.
- [Integrating different perspectives on design rationale — Shipman & McCall, AI EDAM 11(2), 1997](https://doi.org/10.1017/S089006040000192X) — Rationale emerges incrementally from design communication; we borrowed the distillation of settled communication into structured conclusions and rejected the heavy discussion-record form.
- [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents? — Gloaguen et al., ETH Zurich & LogicStar.ai, arXiv:2602.11988](https://arxiv.org/abs/2602.11988) — Context files raised inference cost by more than 20% without improving task success, and repository overviews were the unhelpful part; the empirical basis for keeping `AGENTS.md` to non-inferable facts.
- [Best practices for Claude Code — Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices) — The practitioner-side rule that the agent reads the repository itself, so a context file should hold only what is not inferable from it.
- [Documenting Architecture Decisions — Michael Nygard, 2011](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) — The ADR pattern this skill deliberately contrasts: immutable, append-only records force reconstructing the current answer from a chain of superseded ones.
- [Diátaxis](https://diataxis.fr/) — Documentation forms organized by reader need; the inspiration for one question per document and the opt-in menu.
- [Pace Layering: How Complex Systems Learn and Keep Learning — Stewart Brand, Journal of Design and Science](https://jods.mitpress.mit.edu/pub/issue3-brand) — Systems hold together because their layers change at different speeds: a slow, stable structure constrains a fast, experimental surface. We borrowed the split between the architecture map's slow-changing macro structure and the code's fast-changing detail, and the rule that this boundary is a judgment, not a line count.
- [On the Criteria To Be Used in Decomposing Systems into Modules — D. L. Parnas, Communications of the ACM 15(12), 1972, DOI 10.1145/361598.361623](https://doi.org/10.1145/361598.361623) — Modules should be split around the information each one hides, not around the steps of a process, so a later design change stays local. This is the origin of the information-hiding test that decides what a README leaves out and what an architecture map keeps at the boundary level.
- [The C4 model for visualising software architecture — Simon Brown](https://c4model.com/) — A small set of nested abstractions (system context, containers, components, and code) lets a reader zoom from the whole system to one part without losing the frame. We borrowed its top two levels as the altitude an architecture map stays at, never descending to code.
- [Harness engineering: leveraging Codex in an agent-first world — OpenAI](https://openai.com/index/harness-engineering) — At scale, a short `AGENTS.md` works best as a map that points to deeper sources of truth rather than a long instruction manual. We borrowed that map-not-manual rule and the open `AGENTS.md` convention it describes (https://agents.md/).
- [TDAD: Test-Driven Agentic Development — Reducing Code Regressions in AI Coding Agents via Graph-Based Impact Analysis — Alonso et al., arXiv:2603.17973](https://arxiv.org/abs/2603.17973) — Pointing an agent at the tests a change actually affects cut regressions far more than generic procedure did (6.08% to 1.82% in the paper's evaluation). We borrowed the impact-map idea behind the `Change -> Verification` table in `AGENTS.md`: surface the check a change touches instead of prescribing a ritual.
