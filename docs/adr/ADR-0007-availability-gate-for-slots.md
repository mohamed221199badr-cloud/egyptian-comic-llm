# ADR-0007: Availability gate before designing the slot extractor

Status: Accepted (2026-12-21, approved by Mohamed)

## Decision
Stage 6 (semantic slots) is gated: first count accepted memes per
template across all sources over a defined template sample and report
the distribution (buckets 0/1/2/3-5/6-10/>10, median, share >=3,
per-source breakdown). Only then design the extractor, by branch:
most templates >=3 memes -> cross-meme caption comparison as in v1
(minimum two supporting memes per slot); most have 1-2 -> slots from
original dialogue + single-meme annotation marked low-confidence,
synthetic captions (labelled) for training volume, coarser slots,
template clustering to pool evidence; most have 0 -> stage 6 pauses,
discovery is the bottleneck. Report template in
ARCHITECTURE_V2_EN.md section 6.2, empty until measured.

## Why
Slot inference by comparing captions assumes several memes per
template. That assumption is currently unmeasured — zero real
candidates exist. Designing the extractor first risks building the
wrong mechanism beautifully.

## Alternatives
- Design cross-meme extractor now, adapt later: sunk cost if median
  availability is 1; adaptation would be a redesign anyway.
- Assume availability from template-library size: library size says
  nothing about published-meme counts per template.

## Pros / Cons
Pros: design follows measured reality; the count also prioritizes
which templates are worth annotating first. Cons: slot work waits on
discovery + matching producing real accepted memes.

## Scalability
Availability is re-measured per source added; templates crossing the
>=3 line graduate from single-meme to cross-meme slot inference
without schema change (evidence_count already distinguishes them).
