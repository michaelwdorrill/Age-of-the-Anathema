# Codex and GitHub Workflow

## Role division

GitHub is the durable authority. Codex is an agent operating on a checked-out version of that authority.

Codex may:

- implement schemas and validation;
- organize sourced research;
- generate dependency and impact reports;
- prepare decision memos;
- assemble author-limited context packets;
- audit chronology, canon leakage, and epistemic leakage;
- draft prose after the relevant world state and author dossier are approved.

Codex must not rely on conversational memory as canon or silently decide load-bearing history.

## Initial Codex setup

1. Connect the GitHub account to Codex.
2. Grant Codex access to `michaelwdorrill/Age-of-the-Anathema`.
3. Create a repository environment.
4. For the bootstrap task, use Python 3.13 and no secrets or external services.
5. Configure the setup command after `pyproject.toml` exists, for example by installing the project with its development dependencies.
6. Work on a branch and review the diff before merging.

Repository instructions are supplied through `AGENTS.md` files.

## Instruction layering

Keep the root `AGENTS.md` concise and durable. Put specialized rules near `canon/`, `research/`, `legacy/`, and `manuscript/`.

The constitution remains a normal project document rather than being copied in full into every `AGENTS.md`. Root instructions require agents to read it before making changes.

## Task pattern

A bounded Codex task should identify:

- objective;
- files and directories in scope;
- required readings;
- prohibited work;
- deliverables;
- validation commands;
- acceptance criteria;
- unresolved decisions that must be returned to the owner rather than guessed.

Prefer one task per pull request.

## Historical work pattern

1. Research OTL substrate and comparative mechanisms.
2. Create proposed records and a decision memo.
3. Run deterministic validation.
4. Produce a red-team and cross-regional impact report.
5. Obtain owner ratification for load-bearing forks.
6. Promote accepted records into canon.
7. Freeze the synchronized time slice.
8. Generate author-accessible context only after the slice is stable.

## Review

Use ordinary pull-request review for every canonical change. Automated review provides an additional pass but does not replace tests, branch protection, or owner approval.

Review should focus on:

- canon leakage;
- dependency and chronology errors;
- unreported butterfly effects;
- overreliance on finance;
- OTL or legacy inertia;
- insufficient sociological grounding;
- epistemic leakage into in-world prose.
