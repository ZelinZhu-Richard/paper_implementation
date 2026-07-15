# PDF-only replication of agent-system scaling

This repository is a low-compute, skeptical reconstruction of the methods
described in `paper/towards.pdf`. Its central question is narrow: under a
matched model-call and token budget, do measurable task-structure properties
predict when single-agent, independent-agent, or centralized-agent execution
performs best?

This is not an exact reproduction of the paper. The controlled core uses
small, procedurally generated tasks with exact evaluators to test the
interaction between task structure and topology. Synthetic-task results are a
faithful reduced test or a conceptual mechanism test according to the boundary
recorded for each experiment; they are not evidence that the paper's original
benchmarks or headline results were reproduced.

## Scientific record

- `REPLICATION_PLAN.md` defines the preregistered design, hypotheses, budgets,
  phase gates, and exact-versus-reduced boundary.
- `docs/paper_spec.md` reconstructs the paper method from the PDF.
- `docs/evidence_ledger.csv` classifies details as `EXPLICIT`, `DERIVED`,
  `INFERRED`, `UNKNOWN`, or `OUT_OF_SCOPE`, with PDF references for every
  explicit item.
- `docs/assumptions.md`, `docs/discrepancies.md`, and
  `docs/decision_log.md` expose implementation choices and review changes.
- `experiments/registry.yaml` is the experiment registry. Raw records,
  checksummed manifests, processed artifacts, and reports are retained under
  `results/` and `reports/`.

Paper-specific details must come only from the local PDF. Do not use the paper
title or authors to locate repositories, supplements, implementations,
reproductions, or commentary. Generic library documentation may be used when
needed and must be recorded in `docs/external_sources.md`. No external source
was needed to create this command layer.

## Prerequisites and setup

The supported environment is Python 3.11 or newer managed with `uv`. The
repository requires a reviewed, committed `uv.lock` and never resolves
dependencies implicitly through the standard commands.

```sh
make setup
```

`make setup` runs `uv sync --frozen --all-groups`. If `uv.lock` is absent, it
fails with an explicit message instead of creating a mutable environment or
fabricating a lock. Dependency resolution and review are therefore a separate,
intentional step.

For API-backed runs, set the variables shown in `.env.example` in your shell:

```sh
export REPLICATION_MODEL_PROVIDER=...
export REPLICATION_MODEL_NAME=...
export REPLICATION_API_BASE=...
export REPLICATION_API_KEY=...
```

Secrets are read from the environment and must not be committed. Provider and
model names remain configurable. Scripted smoke tests and reproduction from
preserved raw data require no API credentials.

## Standard commands

```sh
make test
make smoke
make pilot
make experiment
make analyze
make report
make reproduce
```

- `make test` runs the unit, property, integration, and repository-contract
  tests against the frozen environment.
- `make smoke` runs the bounded scripted engineering smoke configuration. Its
  outcomes are never observations for confirmatory hypotheses H1-H4.
- `make pilot` runs the API pilot followed by the preregistered stability and
  prompt-wrapper audits. Pilot/audit outcomes are excluded from confirmatory
  analysis and may not be used to tune the frozen study.
- `make experiment` runs the clean and injected-error API experiment configs,
  then the half-budget and architecture-policy sensitivities. It can consume
  paid API resources, and should be started only after the Phase 4 gate,
  prompt/config locks, credentials, and project hard budgets have been
  verified. The runner refuses mutable frozen-full configurations.
- `make analyze` validates raw evidence and regenerates processed artifacts.
- `make report` regenerates the skeptical replication report and reviewer
  audit from processed evidence.
- `make reproduce` is the network-disabled path. After a successful setup, it
  revalidates the PDF evidence ledger and regenerates analysis and reports from
  retained raw records with `uv --offline`; it does not rerun model calls or
  overwrite the original experiment.

All execution configs carry per-run and project-wide hard caps for model calls,
tokens, tool calls, retries, searches, and wall-clock time. API execution also
uses caching and restartable checkpoints. A command stopping at a missing lock,
credential, frozen-artifact check, or budget gate is a scientific safety
failure—not permission to bypass the gate.

## Interpreting results

The primary comparison is a paired
`architecture × task_structure × difficulty` design under matched budgets,
with a controlled upstream-error intervention. Exact evaluators measure task
success and resource use; analysis also reports overhead, duplicated work,
disagreement, error propagation, recovery, and routing regret.

Reports distinguish confirmation, partial confirmation, non-replication, and
inconclusive evidence. Scripted-policy runs validate infrastructure and may
provide conceptual mechanism evidence, but cannot confirm the model-behavior
hypotheses. Missing API evidence remains `INCONCLUSIVE`; no number copied from
the PDF is presented as an experimentally observed result.
# paper_implementation
