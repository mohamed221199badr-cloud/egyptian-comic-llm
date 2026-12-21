# ADR-0006: Calibrate matching on 200 labelled real pairs before scale

Status: Accepted (2026-12-21, approved by Mohamed)

## Decision
Stage 3 does not scale until a labelled set of 200 pairs from real
data exists and precision/recall are measured per method: dhash64
(and phash64 variant), CLIP-class embedding cosine (local free model),
ORB + RANSAC inliers, and the ADR-0002 combined rule. Thresholds are
set from those numbers: highest recall subject to held-out precision
>= 0.95 (target; 0.98 is Mohamed's option) for high-confidence.
Tune/held-out split by template. Results reported in
ARCHITECTURE_V2_EN.md section 4.3 — empty template until measured.
Synthetic transforms never count toward the 200; within-library pairs
capped at 25% (no text overlays). If no method reaches the precision
target, matching stays human-confirmed and the report says so.

## Why
ADR-0002 chose signals by reasoning; reasoning does not set thresholds.
A false accept poisons OCR, slots, and training, so the operating
point must be earned on real Egyptian meme variants (crop, overlay,
recompression) and hard negatives (same film/actors, different frame).

## Alternatives
- Ship demo thresholds: synthetic numbers presented as real; rejected.
- Label 50 pairs: cheaper, confidence intervals too wide to separate
  methods; 200 is the amendment's floor.
- Vision-LLM judge instead of calibration: no zero-budget local judge
  of proven quality; also unmeasured — same problem, higher cost.

## Pros / Cons
Pros: method choice becomes evidence; review-zone size is predicted
before scale; calibration set doubles as regression test for every
future threshold/model change. Cons: 200 human labels cost real time
and wait on manual-import candidates existing at all.

## Scalability
Calibration pairs and scores are stored (proposed calibration_pairs
table) with method versions; re-scoring on model change is a table
scan, not a re-labelling.

## Amends
ADR-0002 stands in structure (multi-signal, three zones); its
thresholds are explicitly provisional until this calibration runs.
