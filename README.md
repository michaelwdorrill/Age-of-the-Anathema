# Age of the Anathema

A versioned world-history project for constructing a sociologically grounded alternate history from the Fifth Lateran Council in 1515 to a provisional closing vantage in 1915.

The repository is not primarily a manuscript repository. It is the authoritative model of the world from which one or more in-world histories will eventually be written.

## Current phase

**Phase 0: constitutional and tooling bootstrap.**

No alternate-history event beyond the fixed point of divergence has yet been ratified in the rebuilt project. The uploaded Fable material is preserved for reference but is noncanonical.

## Authority order

1. `constitution/project-constitution.md`
2. Accepted decision records in `decisions/accepted/`
3. Accepted structured canon records and frozen world states in `canon/`
4. Historiographical records in `historiography/`
5. Manuscript text in `manuscript/`

Research notes, proposals, legacy text, and manuscript inventions do not become canon by implication.

## Repository map

- `constitution/` — project rules that govern every later task
- `craft/` — standards for sociological history, Public Choice analysis, and narrative construction
- `geography/` — the changing spatial model: polities, regions, nodes, corridors, and transregional systems
- `schemas/` — machine-readable record contracts
- `decisions/` — explicit historical forks and their reasoning
- `canon/` — ratified facts, institutions, events, flows, and synchronized world states
- `research/` — sourced OTL substrate and comparative mechanisms; never canon by itself
- `historiography/` — in-world authors, sources, archives, claims, and disputes
- `manuscript/` — diegetic histories generated only from approved context packets
- `legacy/` — noncanonical earlier work and its manifest
- `tasks/` — bounded assignments for Codex or another agent
- `tools/`, `tests/`, and `.github/` — validation, context generation, impact analysis, and review workflow

## Working rule

**Build chronologically; narrate thematically.**

The world advances through synchronized time slices. A later chapter may revisit an earlier period, but it may not invent social or institutional conditions that were absent from the already-frozen world state.

## First milestone

The first implementation task is `tasks/0001-bootstrap-repository.md`. It builds validation and repository tooling without generating narrative or alternate-history canon.
