# Stage 0 — Schema (foundation)

The unified data model shared by every source and every later stage.
It sits before acquisition because both acquisition and preprocessing
write into it.

- `schema/` — definitions: 6 base tables (templates, panels, slots,
  caption examples, training examples, annotations), 91 fields, plus
  145 approved pipeline addition fields (`schema/schema_additions.csv`),
  annotation pipeline and vision-teacher prompt.
- `01_schema_and_data_model.ipynb` — validates the schema
  offline; saved with outputs (40-column unified header OK).
- `schema_summary.csv` / `schema_summary.json` — generated summary,
  beside the notebook; full definitions stay in `schema/` (definitions,
  not data, so they keep their own folder), not duplicated.

Rule: any new source keeps its raw file beside a unified file with the
exact 40-column header; unknown fields stay empty, never invented.

## ملخص عربي قصير

الاسكيما الموحدة هي الأساس المشترك لكل المصادر والمراحل: ستة جداول
و٩١ حقلًا أساسيًا وإضافات معتمدة ١٤٥ حقلًا لخط المعالجة.
