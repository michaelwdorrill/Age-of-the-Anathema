# Task 0001 — Build the World-History Repository Tooling

## Objective

Turn the constitutional scaffold into a usable local and GitHub-backed system for storing, validating, linking, and reviewing alternate-history records.

This is an engineering and information-architecture task. It must not generate narrative or decide alternate-history outcomes.

## Required reading

Read, in order:

1. `AGENTS.md`
2. `constitution/project-constitution.md`
3. `constitution/legacy-policy.md`
4. `geography/README.md`
5. `schemas/region.schema.json`
6. `schemas/jurisdiction.schema.json`
7. `schemas/decision.schema.json`
8. all applicable nested `AGENTS.md` files

## Scope

### 1. Normalize the repository layout

Using `git mv` so history is preserved:

- move `InitialPrompt.docx` to `sources/constitutional/InitialPrompt.docx`;
- move `Age of Anathema.pdf` to `sources/user-briefs/act-2-continuation-brief.pdf`;
- move `the-age-of-the-anathema.md` to `legacy/raw/fable-act-1.md`;
- move `files.zip` to `legacy/raw/fable-act-2-package.zip`.

Update the legacy manifest and any paths in documentation. Do not alter the contents of the uploaded files.

### 2. Create the working directory structure

Create, at minimum:

```text
canon/
  assumptions/
  actors/
  events/
  flows/
  institutions/
  jurisdictions/
  polities/
  regions/
  world-states/
decisions/
  proposed/
  accepted/
  rejected/
geography/
  nodes/
  polities/
  regions/
  systems/
historiography/
  archives/
  authors/
  claims/
  sources/
impact-reports/
research/
  bibliography/
  mechanisms/
  otl-substrate/
manuscript/
  act-1/
  act-2/
  act-3/
context-packets/
tools/
tests/
examples/
```

Use tracked README files where otherwise-empty directories need to exist in Git.

### 3. Implement a minimal Python package

Target Python 3.13. Use a `src/` layout and a `pyproject.toml`.

Keep runtime dependencies small. `PyYAML` and `jsonschema` are acceptable. Add another dependency only with a written justification in the PR.

Provide a command-line interface available as either `anathema` or `python -m anathema_tools`.

Required commands:

#### `validate`

Validate all structured YAML or JSON records against the applicable schema and then run graph-level checks:

- unique IDs across the repository;
- resolved references;
- valid status values;
- valid and ordered dates;
- no accepted record depending on `rejected` or `legacy` material;
- no dependency cycles among events and decisions;
- accepted load-bearing records link an accepted decision or constitutional basis;
- frozen world states use only `fixed` or `accepted` records;
- predecessor/successor and parent/child spatial links are reciprocal where required;
- no duplicate active region definitions for the same ID and date;
- legacy paths are excluded from canon scans.

Print concise errors containing file path, record ID, rule, and suggested correction. Exit nonzero on failure.

#### `impact RECORD_ID`

Print all records, world states, context packets, and manuscript metadata that directly or transitively depend on the supplied ID. Distinguish direct from transitive impact and detect cycles safely.

#### `context --author AUTHOR_ID --as-of DATE --topic QUERY`

Implement the framework for an author-limited context packet. At this phase it may operate on example records, but it must enforce:

- only fixed or accepted canon by default;
- source availability dates;
- author archive and language access;
- event horizon;
- exclusion of `legacy/`;
- explicit labeling if a future task opts into provisional material.

Output deterministic Markdown with a machine-readable metadata header.

#### `new-record TYPE ID`

Create a schema-conforming draft from a template without overwriting an existing file. Supported initial types should include at least region, jurisdiction, and decision.

### 4. Complete the core schema set

The existing region, jurisdiction, and decision schemas are constitutional proposals. Preserve their intent and improve them where tests reveal ambiguity.

Add narrowly scoped schemas for:

- source;
- institution;
- actor;
- event;
- flow;
- polity;
- world state;
- in-world author;
- in-world claim or source-access record.

Do not encode alternate-history facts in the schemas. Keep extensions possible through versioned schema changes.

### 5. Add examples, not canon

Create a small set of synthetic example records under `examples/` solely to test references, dates, exposure status, and author knowledge boundaries.

Use obviously fictional placeholder names and mark every example `provisional` or `example_only`. Do not create claims about France, Rome, the Low Countries, or any other real region.

### 6. Add tests and CI

Use `pytest`.

Tests must cover:

- valid minimal record for each schema;
- malformed and duplicate IDs;
- dangling reference;
- rejected dependency;
- dependency cycle;
- invalid date order;
- region relationship mismatch;
- frozen state using provisional input;
- author receiving a source created after the event horizon;
- legacy content excluded from validation and context;
- impact traversal;
- CLI exit codes and deterministic output.

Add a GitHub Actions workflow that installs the package and runs the full test suite and repository validation on pushes and pull requests.

### 7. Document operation

Update `README.md` with exact local commands for setup, tests, validation, record creation, impact analysis, and context generation.

Add a short architecture document explaining:

- record discovery;
- schema mapping;
- reference graph construction;
- status and promotion rules;
- context-packet filtering;
- how future migrations should be handled.

## Prohibited work

Do not:

- write or revise alternate-history narrative;
- extract facts from the Fable materials;
- populate 1515 or later canon;
- choose macroregional boundaries;
- decide papal succession, Reformation outcomes, wars, states, treaties, migration, or act endpoints;
- create a database server, web application, vector database, or cloud service;
- require API keys;
- add automated merging or allow tests to promote canon;
- claim that deterministic validation proves historical plausibility.

## Design requirements

- Plain-text YAML/JSON/Markdown remains the source of truth.
- Tool output must be deterministic for the same repository state.
- The tooling must work locally on Windows and in GitHub Actions.
- Error messages should be understandable without opening the code.
- Keep the implementation small enough for a single maintainer.
- Prefer transparent reference graphs over opaque embeddings for canon and dependency management.
- Search or embeddings may be considered later for research retrieval, but never as the authority for canon status.

## Acceptance commands

The following should succeed from a fresh clone after documented setup:

```bash
python -m pytest
python -m anathema_tools validate
python -m anathema_tools new-record region REG-EXAMPLE_TEMP --output /tmp/region.yaml
python -m anathema_tools impact REG-EXAMPLE_ROOT --root examples
python -m anathema_tools context --author AUTHOR-EXAMPLE --as-of 1700 --topic "example dispute" --root examples
```

On Windows, document equivalent PowerShell-safe commands where `/tmp` is not available.

## Pull-request deliverables

The PR description must include:

- architecture summary;
- dependency list and justification;
- commands run and results;
- directory moves performed;
- schema changes from the constitutional scaffold;
- known limitations;
- deferred decisions;
- confirmation that no alternate-history canon or narrative was generated.

## Definition of done

The task is complete when a fresh clone can validate the empty canonical repository, run tests in CI, create draft records from templates, report dependency impact, and generate a correctly filtered example context packet—without reading legacy material or inventing history.
