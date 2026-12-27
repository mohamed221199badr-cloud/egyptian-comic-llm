# AHA-MEMES gold — tables only (no images)

Source: **QCRI/AHA-MEMES** on Hugging Face
(https://huggingface.co/datasets/QCRI/AHA-MEMES), paper
*AHA-Memes: A Fine-Grained Multimodal Benchmark for Understanding Hate in Arabic Memes*.

Licence / use: non-commercial research use per the source dataset.
Redistribution of the meme images is **not** done here — this folder
contains only the tabular data (text, labels, meta). Get the images
from the source dataset above; join on `id` / `image_path`.

## Files

| File | Rows |
|---|---:|
| `train.csv` | 3,500 |
| `dev.csv` | 500 |
| `test.csv` | 1,000 |
| **Total gold** | **5,000** |

All 5,000 rows: `annotation_source = human`.
Labels: 1,850 Hateful / 3,150 Not Hateful.
Dialect (`meta_dialect`): egyptian 3,791 · msa 813 · mixed 163 ·
levantine 105 · gulf 56 · yemeni 25 · code_switched 15 · maghrebi 13 ·
iraqi 10 · not_applicable 9.

## Fields

`id`, `image_path` (filename in the source dataset; image itself not included),
`text`, `label`, `fine_grained_label` (JSON list), `annotation_source`, and
flattened `meta_*`: dialect, visual_manipulation, ocr_text,
ocr_english_translation, stance, sentiment, text_image_relationship,
meaning_type, context_scope, english_rationale, arabic_rationale, confidence,
subtype_raw, topic, mentioned_categories, intent, emotion,
cultural_references, propaganda_techniques,
requires_current_event_knowledge, propaganda. List fields are JSON strings.

## Suitability notes for this project

- Strength: 3,791/5,000 Egyptian-dialect rows with caption text, OCR text,
  and Arabic/English rationale — the closest human-annotated Arabic meme
  resource to our situation/caption task.
- Limit: built for hate detection, not Egyptian film templates; no template
  ID, film title, or semantic slots. Template linkage is our own matching
  work elsewhere in this repo.
- The ~66K silver split is not included here.
