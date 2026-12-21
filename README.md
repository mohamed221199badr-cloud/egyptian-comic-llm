# Egyptian Comic LLM

Egyptian film-scene comic templates collected from multiple sources into one
unified schema, then a preprocessing pipeline that finds real published memes
using each template, extracts their texts, and infers reusable semantic
slots — toward a model that picks a template for a situation and rewrites
the caption in Egyptian Arabic. The project is still growing; stages are
numbered so new ones slot in without renaming what exists.

## Project stages

| Stage | Folder | What it does |
|---|---|---|
| 0 — Schema (foundation) | `00_schema/` | Unified data model shared by every source and stage: 6 base tables / 91 fields + 145 approved pipeline addition fields. |
| 1 — Data acquisition | `01_data_acquisition/` | Getting the data: re-download collected images from their original source via a URL+hash manifest; collect further sources under strict site rules. |
| 2 — Data preprocessing (pipeline) | `02_data_preprocessing/` | Meme discovery, multi-signal visual matching, text regions, semantic slots, template enrichment, threshold/OCR calibration. |
| Future | `03_...`, `04_...` | Annotation, training, and evaluation will be added as new numbered stages when they start. |

Design records (architecture, pipeline design, ADRs) live in `docs/` and are
written in Arabic; this README and stage READMEs are mostly English with a
short Arabic summary.

## Notebooks, in run order

1. `00_schema/notebooks/01_schema_and_data_model.ipynb` — schema and data model; runs offline.
2. `01_data_acquisition/notebooks/02_download_collected_images_and_clean.ipynb` — re-download previously collected images from their original source, verify by hash, then dedupe / quality / unified schema.
3. `01_data_acquisition/notebooks/03_collect_dhliz_templates.ipynb` — second-source collection with a cooldown guard and strict stop rules.
4. `02_data_preprocessing/notebooks/04_meme_discovery_pipeline.ipynb` — discovery → matching → text regions → slots → enrichment; offline synthetic demo included.
5. `02_data_preprocessing/notebooks/05_calibration_and_evaluation.ipynb` — matching-threshold calibration and OCR error measurement.

Every notebook is saved with its outputs, so results are visible without
running anything.

## Data

Data tables ship with each stage (see each stage README for counts):
source one is real collected data (554 records / 551 unique by hash,
349 film records, 22 posts, 554 unified rows); source two is honestly zero
templates with the documented attempt log; pipeline demo and calibration
data are synthetic and labelled as such.

**Rights:** the repo contains no images. Film stills and memes are
research-only and are not redistributed. The manifest
(`01_data_acquisition/data/a7mos_manifest.csv`) carries original source URLs
and hashes only; whoever runs the download notebook fetches images from
their original source and verifies them by hash. Code licence is the
owner's pending decision; image rights stay research-only regardless.

## Rules

- Same unified schema for every source; each source keeps its raw file plus
  a unified file with the exact 40-column header. Unknown fields stay empty.
- Respect `robots.txt` and site terms; polite delays between requests;
  on HTTP 429/403 wait 60s, retry once, then stop and report.
  No bypass, no proxy, no origin switching.
- Search rank is not reach; missing reach stays empty, never zero.
- Free tools only, no credit card, no paid keys.
- Train/test split by template, never by meme.

## Status (honest)

- Source one: 554 records / 551 unique; categories are title/label-based,
  not visually verified yet.
- Source two: 0 templates; attempt stopped after HTTP 429 twice on
  2026-12-21; one retry after a long cooldown, route pending owner's decision.
- Pipeline design approved 2026-12-21; demo is synthetic, no real discovery
  run yet. No training yet.

## ملخص عربي قصير

مشروع قوالب كوميك من أفلام مصرية: مرحلة أولى للحصول على البيانات من أكثر
من مصدر بنفس الاسكيما الموحدة، ومرحلة ثانية لمعالجة البيانات واكتشاف
الميمز الحقيقية واستخراج نصوصها وخاناتها. الجداول موجودة في المستودع،
والصور نفسها لا ترفع لأنها لقطات بحثية الاستخدام، وتعيد تنزيلها من
مصدرها الأصلي ببيان الروابط والبصمات. المشروع لسه بيكبر، وكل مرحلة
جديدة هتاخد رقمها التالي.
