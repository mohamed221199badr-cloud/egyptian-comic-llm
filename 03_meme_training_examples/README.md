# Stage 03 — Meme training examples

## Purpose

This stage builds the first set of **training examples** for the Egyptian comic
model: real memes matched to the film-comic template they were made from.
A matched pair (template + meme) is one example the model can later learn
from — which template fits a situation, and how the caption was rewritten.

The stage has three parts:

| Folder | What it holds |
|---|---|
| `01_selected_sample/` | The sample selected by the full-corpus matching run: 393 accepted pairs, plus the near misses and analysis tables. |
| `02_human_labelled_sample/` | A small sample labelled by a human (match / non-match). This is the test set used to grade every matching model. |
| `03_models_tried/` | The four matching models we tried, one evaluation notebook each, their results, and a combined comparison table. |

## Where the data came from

- **Templates: 1,517** Egyptian film-comic templates — 963 from dhliz and
  554 from a7mos (collected in stage `01_data_acquisition/`).
- **Memes: 71,413** from the public **QCRI/AHA-MEMES** corpus.
- **Licence:** AHA-MEMES is **CC BY-NC 4.0 — research and non-commercial use
  only**, and it contains hateful material by design. For that reason this
  repository contains **tables, notebooks and results only — no meme or
  template images**. Images are fetched from their source when a notebook
  is re-run. Example-image outputs are stripped from the notebooks in this
  folder; run the example cells in Colab with your own Drive connected to
  see the pictures.

## The selected sample (`01_selected_sample/`)

Every meme was compared with every template — no shortlist, no sampling:

```text
71,413 memes x 1,517 templates = 108,333,521 pairs scored
```

The matching rule (the cascade, explained below):

- cosine **>= 0.85** → accept on the embedding alone: **148 pairs**
- cosine **0.75–0.85** → accept only if patch-token matching confirms with
  **20+ inliers**: 760 band pairs checked, **245 confirmed**
- cosine **< 0.75** → reject

Result:

- **393 accepted pairs**, covering **154 of 1,517 templates (10.2%)** and
  **360 distinct memes**
- **515 rejected near misses** (in the band, not confirmed) are kept in
  `rejected_near_misses.csv` — they are useful hard negatives
- `top3_per_template.csv` keeps the 3 closest memes for every template
  (4,551 rows), including templates with no accepted match yet
- Coverage is very uneven by source (`coverage_by_source.csv`):
  a7mos templates **119/554 covered (21.5%)** vs dhliz **35/963 (3.6%)**.
  Most templates still have no meme in this corpus — that is a data limit,
  not a matching failure.
- 62.3% of accepted pairs (245/393) entered through patch confirmation,
  not direct cosine acceptance (`accepted_by_how.csv`).

For comparison, the earlier run that shortlisted candidates with a hash
first found only 155 accepted pairs over 77 templates. Scoring the full
corpus roughly doubled the sample, which shows the shortlist was losing
about half the matches.

The notebook that produced this sample is
[`01_selected_sample/full_corpus_run.ipynb`](01_selected_sample/full_corpus_run.ipynb)
([open in Colab](https://colab.research.google.com/drive/1Th9J5PF4pbOFdTVXxsjxWZUn0fV36IY1)).
It is complete from scratch: it can download the corpus, generate the
embeddings, save them to Drive for reuse, score all pairs, confirm the
band, evaluate, analyse and show random accepted/rejected examples.
In the saved copy the embedding-generation cell is **not executed** (to
save time — the run continued from embeddings already saved in Drive);
set `EMBEDDING_MODE = "generate"` and run it to rebuild from zero.

## The human-labelled sample (`02_human_labelled_sample/`)

To know whether a matching rule is any good, a human labelled
**178 template–meme pairs** by eye:

- **17 match**, **156 non-match**, 3 unsure, 2 unlabelled
- **173 pairs** are used for evaluation; the 5 unsure/unlabelled pairs are
  kept in `excluded_pairs.csv`, never silently dropped
- One label was corrected after visual re-checking: pair `p007` was first
  labelled non-match, but the template and meme are the same two scenes
  with only text added. The correction is documented in
  `label_corrections.csv`, and every number in this stage uses the
  corrected labels.
- `labelled_scores.csv` holds every model's score for the 173 evaluated
  pairs, so any threshold can be re-graded without re-running a model.

With only 17 positives, one pair is worth about 5.9 recall points. The
scores below are encouraging, not final proof.

## Models tried (`03_models_tried/`)

Four matching models were graded on the same 173 human-labelled pairs
(17 match / 156 non-match). Full detail is in
[`03_models_tried/combined_results.csv`](03_models_tried/combined_results.csv)
and in each model's notebook.

| Model | Rule | TP | FP | FN | TN | Precision | Recall | F1 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| dhash64 (min-variant) | distance <= 2 | 16 | 8 | 1 | 148 | 0.667 | 0.941 | 0.780 |
| dhash64 (full-image) | distance <= 5 | 16 | 2 | 1 | 154 | 0.889 | 0.941 | 0.914 |
| DINOv2 ViT-S/14 CLS embedding | cosine >= 0.85 | 14 | 0 | 3 | 156 | 1.000 | 0.824 | 0.903 |
| DINOv2 patch tokens | inliers >= 20 | 17 | 0 | 0 | 156 | 1.000 | 1.000 | 1.000 |
| **Cascade (chosen)** | cosine >= 0.85, or band + patch >= 20 | 17 | 0 | 0 | 156 | 1.000 | 1.000 | 1.000 |

Notebooks (each beside its results, with confusion matrices, threshold
sweeps, error analysis, visual examples and a random-sample function):

1. [`01_dhash64/01_dhash64_evaluation.ipynb`](03_models_tried/01_dhash64/01_dhash64_evaluation.ipynb)
   ([Colab](https://colab.research.google.com/drive/1rSNV8_KKB02wSnQLwCZ3tKnmmQRZ32VP))
2. [`02_dinov2_vits14_cls/02_dinov2_vits14_cls_evaluation.ipynb`](03_models_tried/02_dinov2_vits14_cls/02_dinov2_vits14_cls_evaluation.ipynb)
   ([Colab](https://colab.research.google.com/drive/1x6lWerJy4mSDx5sUgPfYEhK2qTFYwmjZ))
3. [`03_dinov2_patch_tokens/03_dinov2_patch_tokens_evaluation.ipynb`](03_models_tried/03_dinov2_patch_tokens/03_dinov2_patch_tokens_evaluation.ipynb)
   ([Colab](https://colab.research.google.com/drive/1QEilufDRA6PYXpA5QgxRTZf0VYAxpuIB))
4. [`04_cascade_shipped/04_cascade_shipped_evaluation.ipynb`](03_models_tried/04_cascade_shipped/04_cascade_shipped_evaluation.ipynb)
   ([Colab](https://colab.research.google.com/drive/1k4Orhr8VIWQWEpw4uzlwtosIP_iJk6GT))

### Embedding vs patch tokens — what each one does

- **CLS embedding:** the model reads the whole image and returns **one
  384-number vector** summarising it. Comparing two images is one cosine
  similarity. It answers: *"Do these two images look alike overall?"*
  Because every image is a single vector, all 108,333,521 pairs can be
  scored in seconds with one matrix multiplication.
- **Patch tokens:** the model splits the image into a 16x16 grid —
  **256 patch vectors**. Patches are matched to their nearest counterpart
  in the other image, and a RANSAC homography counts how many matches agree
  geometrically (**inliers**). It answers the stricter question: *"Are the
  same parts present in the same relative places?"* It is far more
  expensive per pair.

### Why the cascade (both together) was chosen

| Option | Time on the full corpus | Storage | Labelled result | Problem |
|---|---|---|---|---|
| Embedding alone | scoring all pairs: seconds (measured 1–3.6 s, ~33 ns/pair); generating embeddings once: ~3.4 h on CPU at a measured ~5.9 images/s, est. 6–12 min on a Colab GPU | ~112 MB | F1 0.903 at cosine >= 0.85 | Misses the 3 true matches sitting in the 0.75–0.85 band; overall-similar images can score high without being the same template |
| Patch tokens alone | matching only, tokens already cached: measured ~1.18 ms/pair → **est. ~36 hours** for all pairs on one core, before token extraction | ~28.7 GB of patch tokens | F1 1.000 | Infeasible on 108M pairs; needs the images for every pair |
| **Cascade (chosen)** | embedding scores everything in seconds; patch checks only the **760 band pairs (0.0007% of all pairs)** | ~112 MB + small patch cache | **F1 1.000** | Depends on the band thresholds; band size grows if thresholds move |

The embedding does the fast whole-corpus comparison and accepts/rejects
the clear cases; patch tokens spend their expensive geometric proof only
where the embedding is unsure. That is how the selected sample above was
built.

## Limits — read before trusting the numbers

- Only **17 positive** labelled pairs, and thresholds were read on the
  same pairs used for evaluation (no held-out split). Perfect scores are
  a good sign, not proof. The optimum is a broad plateau, not a precise
  point (e.g. patch F1 = 1.000 for thresholds 14–42).
- **238 of the 393 accepted pairs are new** versus the earlier shortlist
  run and have **not yet been visually audited**. Their error rate is
  unknown; auditing a random sample is the next step.
- Only **10.2% of templates** have an accepted meme in this corpus.
  Training examples built from this sample rest on that minority until a
  larger meme source is added.
- The corpus licence (CC BY-NC 4.0) keeps this stage research-only, and
  its auto-labelled portion is unverified.

## How to re-run

1. Open `01_selected_sample/full_corpus_run.ipynb` in Colab (link above).
2. `EMBEDDING_MODE = "auto"` (default) loads saved embeddings from Drive
   if present, otherwise generates and saves them. Use `"generate"` to
   rebuild from scratch, `"load"` to forbid generation. `PATCH_MODE`
   works the same way for band confirmation.
3. Results are saved beside the notebook and copied to
   `MyDrive/aha_model_evaluation/full_corpus/results/` when Drive is
   mounted.
4. The four evaluation notebooks in `03_models_tried/` re-grade each
   model on the human-labelled sample; each has an
   `evaluate_threshold(...)` function to try thresholds yourself and a
   `show_random_sample(...)` function for random matching/non-matching
   pairs. Example images load at run time from your private Drive index —
   they are not stored in this repository.

## ملخص عربي

المرحلة دي بتبني أول أمثلة تدريب للموديل: ميمات حقيقية مربوطة بالقالب
اللي اتعملت منه. قارنا كل ميم بكل قالب، مية وتمانية مليون زوج، وطلعنا
تلتمية تلاتة وتسعين زوج مقبول على مية أربعة وخمسين قالب، ودي العينة
المختارة. وعندنا عينة تانية مصنفة بشريًا، مية تلاتة وسبعين زوج صالحين
للتقييم، بنختبر عليها النماذج. جربنا أربعة نماذج مطابقة، واخترنا الدمج
بين التضمين والرقع: التضمين يقارن الكل بسرعة، والرقع تؤكد الحالات الحدية
بس. الصور نفسها مش موجودة في المستودع عشان ترخيص البيانات، الموجود
جداول ونوت بوك ونتائج وشرح، وأي حد يقدر يعيد التشغيل من الصفر من
النوت بوك.
