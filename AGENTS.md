<!-- docanchor:managed -->
# docanchor Maintainer Guide

This checkout is the single source of truth for everything the installer ships. Installed roots are build artifacts: never hand-edit them or their `.managed-by-docanchor.json` manifest.

## Source-of-truth layout

| Repo file | Role / where it lands |
|---|---|
| `SKILL.md` + `references/readme-guide.md`, `references/agents-guide.md`, `references/architecture-guide.md` | Skill payload, copied verbatim into each installed skill root; agents load one guide on demand per role |
| `scripts/templates/docanchor.md` | Slash-command template; copied into the opencode/claude command dirs (sentinel line must sit immediately after the frontmatter, body ≤15 non-empty lines) |
| `scripts/install.py`, `scripts/install.sh` | Installer and its POSIX wrapper (`install.sh` runs `install.py` from `$DOCANCHOR_SRC_DIR`, or from a shallow git fetch of `$DOCANCHOR_REMOTE`) |
| `tests/test_install.py`, `tests/acceptance-fixtures.md` | Dev-only installer suite and manual skill-behavior fixtures; never shipped to installed roots |
| `README.md`, `AGENTS.md`, `docs/architecture.md` | Repo docs, never shipped; subject to the skill's own audit |

Every installed skill root carries the manifest; the suite verifies payload hashes, manifest content, and the command sentinel.

Before changing a mechanism of the skill or the installer's manifest and sentinel ownership, read [`docs/architecture.md`](docs/architecture.md) first — it carries the mental model, the layering and code map, the core/adapter split, the install and approval flows, and the settled Key Decisions record (including each rejected alternative and its revisit condition); rewrite the affected section in place when the mechanism changes.

When the user settles a high-level design inspiration, methodology reference, or paradigm decision, propose synthesizing it in place into the Key Decisions record of the managed `docs/architecture.md` (with `docanchor` if available); when a landed code change alters the macro module boundaries, one-way dependency directions, cross-module flows, or system-wide invariants described there, propose syncing it in the same turn before finishing.

## Change → verification

| Change | Run |
|---|---|
| `SKILL.md`, `references/**` | Update the affected fixtures in `tests/acceptance-fixtures.md` and walk them by hand, then `python3 tests/test_install.py`; keep `SKILL.md` to rules only and move examples into `references/` |
| `scripts/install.py`, `scripts/install.sh`, `scripts/templates/**` | Full `python3 tests/test_install.py` + `bash -n scripts/install.sh` |
| `README.md`, `AGENTS.md`, `docs/architecture.md` | Dogfood audit against the skill's own rules and distillation check + `python3 tests/test_install.py` (the in-suite portability scan covers them) |

## Update together

- `VERSION` in `scripts/install.py` and the manifest `version` assertion in `tests/test_install.py`; bump it whenever the shipped payload changes behavior.
- `PAYLOAD_FILES` in `scripts/install.py` and in `tests/test_install.py`.

## Prohibitions

- Never hand-edit an installed root or its manifest; local edits abort the next install until `--force`.
- Never commit developer-machine paths; `SKILL.md`, `references/`, `scripts/`, `docs/`, `README.md`, and `AGENTS.md` stay 100% portable.
- The repo's governed docs (`README.md`, `AGENTS.md`, `docs/architecture.md`) carry the first-line `<!-- docanchor:managed -->`; keep it on line 1 when editing them.
- Never touch the command sentinel: it must remain immediately after the frontmatter, and the template body stays within the suite's line cap.

## Publish checklist

1. Confirm `DOCANCHOR_REMOTE` in `scripts/install.sh` still points to the canonical repo URL (`DOCANCHOR_REF` defaults to `main`).
2. Tag the release.
3. Run the full suite and `bash -n scripts/install.sh`.
4. Self-install proof: `python3 scripts/install.py --client opencode`, then verify the installed root (manifest present, `SKILL.md` byte-identical to the checkout, command sentinel intact).
5. Re-check that the `curl | bash` one-liner in `README.md` still points at the confirmed canonical raw URL.

## Known behavior

A multi-root run that fails at root 2 after root 1 was swapped leaves mixed versions; there is no rollback by design. The next no-arg lockstep run heals every root in lockstep. An existing eng-doc-guard install is migrated to docanchor in place by the next install run — lockstep with no arguments migrates it automatically; `--force` is needed only when installed files carry local edits.

## Runtime floor

Python ≥ 3.9 (the suite runs on 3.9 exactly). POSIX (macOS/Linux) is the reference platform; native Windows is best-effort — `os.replace` swap semantics, age-based stale-lock recovery only.
