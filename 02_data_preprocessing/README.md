# Stage 2 — Data Preprocessing (Pipeline)

Turning collected templates into training-ready understanding: discover
real published memes that use each template, match them visually, extract
their text regions, infer semantic slots by comparing captions across
memes of the same template, and enrich the template record with evidence.

Design (v2 Accepted 2026-12-21, `../docs/ARCHITECTURE_V2_EN.md`):
pluggable source adapters, 50–100 candidate pool, multi-signal matching
calibrated on 200 labelled real pairs before scale, availability gate
before slot design, reach dropped as a ranking signal.

## Notebooks

- `04_meme_discovery_pipeline.ipynb` — seven stages in one
  notebook: reference template, candidate discovery (manual import by
  default; web-search adapter disabled), multi-signal matching, meme
  storage + selection, text regions, slots, enrichment.
  Offline synthetic demo, saved with outputs.
- `05_calibration_and_evaluation.ipynb` — matching-threshold
  calibration on hand-labelled pairs and OCR character-error measurement.
  No threshold is adopted from synthetic numbers.

## Data (beside the notebooks, synthetic — labelled as such)

- `pipeline_demo/` — demo outputs: 6 candidates, 5 stored examples,
  10 text regions, 3 proposed slots, 15 evidence rows, enrichment + summary.
  The unrelated image is rejected despite the highest demo reach value
  (reach is never a ranking signal, ADR-0008).
- `calibration/` — 5 thresholds, 10 example pairs, 2 OCR CER examples.

**Real mode is unverified until it has run once:** the web-search
discovery adapter raises by design and the OCR adapter returns no
regions, so real memes would get `ocr_status=pending` and zero text
regions today. Only the synthetic demo has run. Selection ranks by
match confidence, text quality, diversity and image quality; reach is
optional metadata only (ADR-0008), and `medium_review` needs an
explicit `manual_override.csv` decision before promotion.

Inputs: unified template tables from `01_data_acquisition/`.
Outputs: matched meme examples, text regions, slot evidence, enrichment —
the raw material for future annotation/training stages (`03_...` onwards).

## ملخص عربي قصير

مرحلة معالجة البيانات: اكتشاف الميمز الحقيقية لكل قالب، مطابقتها
بإشارات متعددة، استخراج النصوص والخانات الدلالية بالأدلة. البيانات
الحالية هنا تجريبية مصنعة ومتعلمة بكده صراحة.
