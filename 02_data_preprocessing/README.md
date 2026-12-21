# Stage 2 — Data Preprocessing (Pipeline)

Turning collected templates into training-ready understanding: discover
real published memes that use each template, match them visually, extract
their text regions, infer semantic slots by comparing captions across
memes of the same template, and enrich the template record with evidence.

Design (approved 2026-12-21, Arabic records in `../docs/`): collect a
50–100 candidate pool first, match with multiple signals and three zones
(high-confidence / review / rejected, precision over recall), rank only
accepted memes by reach, keep top 10. Missing reach stays empty.

## Notebooks

- `04_meme_discovery_pipeline.ipynb` — seven stages in one
  notebook: reference template, candidate discovery (manual import by
  default; web-search adapter disabled), multi-signal matching, meme
  storage + top-10 by reach, text regions, slots, enrichment.
  Offline synthetic demo, saved with outputs.
- `05_calibration_and_evaluation.ipynb` — matching-threshold
  calibration on hand-labelled pairs and OCR character-error measurement.
  No threshold is adopted from synthetic numbers.

## Data (`data/`, synthetic — labelled as such)

- `data/pipeline_demo/` — demo outputs: 6 candidates, 5 stored examples,
  10 text regions, 2 proposed slots, 10 evidence rows, enrichment + summary.
  The unrelated image is rejected despite the highest demo reach, by design.
- `data/calibration/` — 5 thresholds, 10 example pairs, 2 OCR CER examples.

Inputs: unified template tables from `01_data_acquisition/`.
Outputs: matched meme examples, text regions, slot evidence, enrichment —
the raw material for future annotation/training stages (`03_...` onwards).

## ملخص عربي قصير

مرحلة معالجة البيانات: اكتشاف الميمز الحقيقية لكل قالب، مطابقتها
بإشارات متعددة، استخراج النصوص والخانات الدلالية بالأدلة. البيانات
الحالية هنا تجريبية مصنعة ومتعلمة بكده صراحة.
