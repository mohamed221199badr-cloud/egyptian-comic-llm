# ADR-0004: Storage and orchestration

Status: Accepted (2026-12-21, approved by Mohamed)

## Decision
Start with CSV/JSONL files plus explicit Python stages and a state
table (pipeline_runs/pipeline_stage_runs). Move to SQLite when run
count makes file state painful. PostgreSQL + pgvector only when
multi-user or large embedding search is real. No Prefect/Airflow.
Free tools only, no credit card, no paid APIs.

## Why
Current scale is hundreds of templates and small batches on Colab or
one machine; inspectability beats infrastructure. Idempotency keys and
stage checkpoints give resume without an orchestrator.

## Alternatives
- SQLite from day one: stronger constraints, less transparent to inspect
  by eye; planned as step two.
- PostgreSQL now: operational weight unjustified, hosting cost risk.
- Airflow/Prefect: scheduling power we do not need, heavy on free Colab.

## Pros / Cons
Pros: zero cost, portable, debuggable, notebooks run standalone.
Cons: file locking and uniqueness are by convention until SQLite;
mitigated by single-writer stages and dedupe keys.

## Scalability
Stage contracts and table shapes stay fixed across storage moves;
only the persistence adapter changes.
