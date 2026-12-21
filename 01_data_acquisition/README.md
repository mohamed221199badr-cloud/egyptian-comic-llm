# Stage 1 — Data Acquisition

Getting the data: collecting Egyptian film comic templates from multiple
sources into the unified schema from `00_schema/`. Every source keeps a
raw per-source file plus a unified file; duplicates are documented by
hash, never silently dropped.

## Notebooks

- `02_download_collected_images_and_clean.ipynb` — re-download
  previously collected source-one images from their original source via
  the manifest, verify by sha256, then dedupe, quality flags, contact
  sheets (local only), unified emission. `DOWNLOAD=False` by default:
  no network until explicitly enabled. Saved with outputs.
- `03_collect_dhliz_templates.ipynb` — second-source collection
  with rules encoded in the notebook: robots.txt first, parsed with a
  real parser (a blanket `Disallow: /` blocks), the disallowed edit
  path is never requested, a rate limiter keeps at least 30s between
  requests and honours `Crawl-delay`, honest User-Agent, on HTTP
  429/403 wait 60s, retry once, then stop and persist a 24h cooldown.
  Collection is off by default (`ENABLE_COLLECTION=False`); it starts
  only by explicit owner decision after the agreed cooldown (first
  attempt stopped after 429 twice, 2026-12-21).
- `dhliz_schema_collector/` — owner's Colab collector notebook with
  the tables it produced: 554 templates / 554 panels, validation
  report, remaining tables header-only. Images stay off-repo.

## Data (beside the notebooks, tables only — no images)

- `a7mos_manifest.csv` — 554 records: original source URLs, hashes,
  dimensions, planned relative paths. This is how images are re-downloaded
  and verified; the images themselves are research-only and never uploaded.
- `a7mos/` — real collected tables: 554 records / 551 unique by hash,
  349 film records (347 unique), 22 posts, 554 unified rows, 3 exact
  duplicates documented, 41 small images flagged for review. Categories
  are title/label-based, not visually verified yet.
- `dhliz/` — honestly zero templates: empty raw + unified tables and
  the collection log of the stopped attempt (HTTP 429 twice, 2026-12-21).
  One retry after a long cooldown; route pending owner's decision.

Inputs: source websites (under their rules) and the manifest.
Outputs: raw + unified tables per source, ready for `02_data_preprocessing/`.

## ملخص عربي قصير

مرحلة الحصول على البيانات: جمع القوالب من أكثر من مصدر بنفس الاسكيما،
جداول فقط من غير صور، والصور يعاد تنزيلها من مصدرها بالبيان والبصمات.
المصدر الأول ٥٥٤ سجلًا، والمصدر الثاني صفر بعد وقفة منع موثقة.
