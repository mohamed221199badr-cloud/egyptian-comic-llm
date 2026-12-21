# ADR-0002: Multi-signal matching with three-zone threshold

Status: Accepted (2026-12-21, approved by Mohamed)

Note (2026-12-21): thresholds are provisional until the 200-pair
calibration in ADR-0006 reports measured precision/recall.

## Decision
Score every candidate with multiple signals (pHash/dHash Hamming,
ORB/SIFT keypoint inliers with homography, optional embedding cosine,
SSIM after alignment, aspect-ratio diff, panel match). Classify into
high-confidence / medium-review / rejected. Thresholds are calibrated
on a hand-labelled pair sample, precision first. All raw scores saved.

## Why
Any single signal fails on real memes: embeddings confuse different
frames of the same actors, hashes collapse under crop/text overlay,
keypoints weaken on small compressed images, SSIM misleads unaligned.
A false accept poisons OCR, slots, and training downstream.

## Alternatives
- Single embedding threshold: simple, opaque false accepts.
- Hash only: fast, misses cropped/overlaid true matches.
- Vision-LLM judge per candidate: strong, slow, costly in compute,
  non-deterministic; reserved for medium zone review.

## Pros / Cons
Pros: robust to crop/resize/overlay/color change, auditable scores,
review zone instead of forced binary errors. Cons: more code and a
calibration sample is required before thresholds mean anything.

## Scalability
Cheap signals first, expensive embedding only for survivors if needed;
scores stored so re-thresholding needs no recompute.
