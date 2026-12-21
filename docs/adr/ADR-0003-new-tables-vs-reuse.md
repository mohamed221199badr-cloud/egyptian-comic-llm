# ADR-0003: New tables vs reusing existing schema

Status: Accepted (2026-12-21, approved by Mohamed)

## Decision
Add meme_candidates, meme_examples, meme_text_regions, slot_evidence,
pipeline_runs, pipeline_stage_runs. Reuse templates, panels, slots,
caption_examples, training_examples, annotations unchanged in meaning.
Add only: templates enrichment fields, caption_examples.meme_example_id,
slots evidence/confidence/review fields. Extend annotations.entity_type
values to cover new entities. Earlier names search_candidates and
meme_instances are retired in favour of Mohamed's meme_candidates and
meme_examples; no duplicate tables.

## Why
Existing tables model templates and training captions, not discovered
candidates (including rejected), published meme evidence with reach,
text regions inside a meme, per-meme slot evidence, or run/resume state.
Overloading caption_examples with discovery metadata would mix evidence
with training data.

## Alternatives
- One wide memes table: simpler, loses rejected candidates, text-region
  granularity, and slot evidence links.
- JSON blobs inside templates: no queryability, no dedupe constraints.

## Pros / Cons
Pros: each fact stored once, rejected data retained for calibration,
slots traceable to supporting memes. Cons: more tables to keep consistent;
mitigated by foreign keys and idempotency keys.

## Scalability
Same tables move CSV/JSONL -> SQLite -> PostgreSQL without redesign;
split stays by template_id at every scale.
