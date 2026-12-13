# CLAUDE.md — Unreal

Read `AGENTS.md` first — it is the primary instruction file for this repo. This file only adds Claude Code notes specific to Unreal.

## What this repo is

Qompass AI's Unreal Engine repo — "a more humane UX for AI" — an educational / examples tree, not an engine fork and not a game project: `Examples/`, `edu/`, `opt/`, `scripts/`, and `tests/` around the standard Qompass root files. The README links Unreal Engine, its documentation, and UE tutorials, and carries a Zenodo DOI (10.5281/zenodo.16170575). Note the README copyright line is 2026, unlike most sibling repos.

## Working in Claude Code

- There is no `.uproject`, Build.cs, or engine source at the root — do not invent an Unreal build/test command for this repo. Work with what is present: examples, educational material in `edu/`, and the `scripts/` / `tests/` pair; check those two directories for how anything here is actually run or checked before claiming a verification.
- This repo is distinct from primo's `/opt/Unreal` engine installation, which is a separate reference/oracle holding on the machine — nothing in this tree is that installation, and paths from one must not be written into the other.
- The README quick-start pipes a remote script into `sh` and warns to read it first; read `scripts/` content in full before proposing it be run.
- `.ai/memory/current.md` records this as a mirror in the qompassai hygiene programme: not actively developed, synced periodically, no code pushes without the Owner's explicit direction.
- Licence: Apache-2.0; keep `LICENSE` canonical except the filled copyright line, and keep the Zenodo / citation files (`CITATION.cff`, `citation.bib`, `.zenodo.json`) accurate if the published record changes.
