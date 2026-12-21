# Meme Discovery and Understanding Pipeline — Architecture v2

Status: **Accepted** (2026-12-21, approved by Mohamed). **No code
implementation before his go-ahead per stage** — approval is of the design. This document is a
design revision only: no implementation, no collection, and no network run
has been started under it.

Supersedes, in part: `ARCHITECTURE_AR.md` (v1, Arabic) and ADR-0001's
reach-based ranking. Everything in v1 not amended here stands: candidate
pool before selection, multi-signal matching with three zones, the new
tables, CSV/JSONL → SQLite → PostgreSQL storage path, idempotency and
resume, train/test split by `template_id`.

What this amendment changes:

1. Stage 2 is a **pluggable source layer**, not one site (§3).
2. Stage 3 is **calibrated on 200 labelled real pairs before it is built
   at scale**; thresholds come from measured precision/recall, not
   reputation (§4).
3. Stage 6 (slots) is **gated on an availability measurement** — memes
   per template counted and reported before the slot extractor is
   designed (§6).
4. **Reach data is dropped as a requirement** and as a ranking signal;
   optional metadata only (§7).
5. Hard constraints restated and tightened (§8): zero budget, local free
   models only, on HTTP 429 stop immediately, checkpoint, wait, resume;
   never rotate IPs, proxies, or sessions; stills are copyrighted film
   frames, research and internal training only, never public
   redistribution.

## 1. Where we actually are (evidence, not plans)

- Template library: source one collected, 554 records / 551 unique by
  `sha256`, 349 film records, categories title/label-based, not visually
  verified. Source two (`dhliz.com`): **0 templates** — first request
  (`robots.txt`) returned HTTP 429, one retry after 60s returned 429
  again, collection stopped per rule, `/edit-meme/` never requested.
  That is direct evidence that automated source access can be zero from
  the first request; the design must work when every automated source
  is unavailable.
- Schema: 6 base tables / 91 fields + 145 approved pipeline addition
  fields (`meme_candidates`, `meme_examples`, `meme_text_regions`,
  `slot_evidence`, `pipeline_runs`, `pipeline_stage_runs`).
- Pipeline notebook runs an offline **synthetic** demo only. No real
  meme candidate has been discovered, matched, or OCR'd yet. Every
  number in this document that is not listed above is a target, a
  template, or a decision for Mohamed — never a measurement.

## 2. Stage map (1–7)

| Stage | Name | Input | Output | Gate before scaling |
|---|---|---|---|---|
| 1 | Template library | Unified template rows + images | Reference image, hashes (`sha256`, `dhash64`, `phash64`), per-panel fingerprints where panels known | — |
| 2 | Source adapters (discovery) | Template image + metadata | Candidate records (URL, image URL, caption if present, metadata, source name), no match verdict yet | Adapter contract (§3); reference adapter first |
| 3 | Matching | Downloaded, verified candidate images | All signal scores saved per candidate; verdict: high-confidence / medium-review / rejected | **200-pair calibration (§4) before scale** |
| 4 | Storage | Accepted candidates | `meme_examples` rows linked to template + candidate; exact duplicates documented, near-duplicates flagged; selected set marked (§7) | — |
| 5 | OCR / text regions | Accepted meme | `meme_text_regions`: raw + cleaned text, normalized bbox, panel, reading order, text type, speaker + confidence (inference, may stay empty), OCR confidence; manual correction round-trip | Local free OCR only (§8) |
| 6 | Semantic slots | Texts of several memes of one template | Proposed `slots` + `slot_evidence` links with observed values | **Availability gate (§6) before designing extractor** |
| 7 | Enrichment / training export | Accepted memes, slots, evidence | Template enrichment layer (original row never overwritten), `annotations` for every decision, training export split by `template_id` | — |

Cross-cutting, unchanged from v1: every stage independently runnable,
idempotency key = template + stage + input fingerprint + config/threshold
version, resume from first non-succeeded stage, failure taxonomy
(transient / rate-limited / permanent per-item / config-or-bug stop-all).

## 3. Stage 2 — pluggable source adapter layer

### 3.1 Adapter interface (contract)

Every source is an adapter behind one interface. Stages 3–7 consume only
the normalized candidate record below; adding a source must require
**no change to stages 3–7** — only a new adapter plus its declaration.

Input (per search request):

- `template_id`, reference image (local path + hashes from stage 1)
- Template metadata when known: work title, actors, characters, original
  dialogue (any may be empty — never invented)
- `pool_target`: candidate pool size for this run (default 50–100,
  configurable; ADR-0001 pool rule stands)
- Checkpoint token from a previous interrupted run, or empty

Output: a stream of normalized candidate records, each:

- `candidate_url` — page/post URL where the candidate was found
- `image_url` — direct image URL
- `caption_text` — caption/alt text **when the source presents it**,
  else empty (never generated, never guessed)
- `metadata` — source-specific extras kept raw (search rank, post date,
  dimensions if shown); unknown keys preserved, not interpreted
- `source_name` — stable adapter/source identifier, stored on every row
- `discovered_at`, `search_rank` (rank inside this source's results;
  explicitly **not** popularity and never a ranking signal downstream)

Adapter declaration (static, reviewed before first run):

- `adapter_id`, `source_name`, discovery method
  (`manual_import | reverse_image | keyword | platform_search`)
- **Own rate limit**: max requests/minute, min delay between requests,
  max requests per run, max pool per template
- **Own stop rule**: which statuses stop the adapter immediately
  (429 always; 403 treated as stop, not retry-bait), cooldown duration
  before any resume, and whether resume needs Mohamed's explicit word
  (default: yes after a 429)
- Access basis: how access is permitted — `robots.txt` result, site
  terms, official API, or manual provision by Mohamed. "It loaded in a
  browser" is not an access basis.
- Checkpoint format: what state is saved so resume continues without
  re-requesting completed pages/items.

Errors are typed, never swallowed: `rate_limited` (stop + checkpoint),
`access_denied` (stop, report), `not_found` (per-item, continue),
`parse_failed` (per-item, save raw page reference for repair),
`config_error` (stop whole run). An adapter that cannot state its rate
limit, stop rule, and access basis does not ship.

### 3.2 Reference adapter: manual import (proposed)

Ship **one working reference adapter first: manual import** — Mohamed (or
a future helper) provides candidate URLs/images he found himself, as a
CSV/folder; the adapter normalizes them into the candidate record above.

Why this one first:

- It is the only adapter whose access basis is unambiguous today.
  Reverse-image services have no free, card-free API we can rely on;
  keyword/platform search adapters face exactly the failure already
  observed: `dhliz.com` answered 429 to `robots.txt` itself, twice.
  Building stage 2 around an automated source first risks a pipeline
  that cannot run at all.
- It proves the contract end-to-end (stages 3–7) with real candidates,
  which calibration (§4) and the availability gate (§6) both need.
- It sets the quality bar automated adapters must beat: any future
  adapter is judged against manual-import precision and effort.

Alternatives considered:

- **Reverse-image adapter first** — best recall in theory; in practice
  no zero-budget, terms-clean route is verified, and scraping a search
  engine's results page violates the spirit of §8. Rejected as first;
  revisit only with a documented permitted route.
- **Keyword search adapter first** (film title + actor + dialogue
  fragments) — plausible second adapter for open, robots-permitting
  sites; each site still needs its own declaration and a first-request
  probe under its stop rule. Proposed as adapter #2, site chosen by
  Mohamed.
- **Platform search adapter** (closed social platforms) — reach and
  content are not exposed to crawlers; access basis weakest. Not
  proposed; manual import covers these sources honestly.

Rate-limit/stop declaration for manual import: no network requests by
the adapter itself; image download (stage 3 input preparation) is
polite, sequential, skip-existing, hash-verified, and stops on 429/403
per §8. Its "stop rule" is therefore about downloads, not search.

## 4. Stage 3 — calibration before scale (200 labelled pairs)

Rule: **no algorithm is chosen by reputation.** Before matching runs at
scale, build a labelled set of **200 pairs from real data**, measure
precision and recall per method, and set thresholds from those numbers.
The numbers are reported in this document (table §4.3) once measured.
Until then every threshold in existing code/docs is provisional.

### 4.1 Where 200 real pairs come from (without breaking §8)

Current blocker, stated plainly: **zero real meme candidates exist
yet**, so the 200 pairs cannot be built today. Sources, in order:

1. **Manual-import candidates** (reference adapter, §3.2): Mohamed
   provides real published memes he finds; each (template, candidate)
   is one pair. Positives and hard negatives both come from here —
   a candidate he *thought* might match but does not is gold.
2. **Within-library pairs**: the 554 collected records already contain
   exact duplicates (3 extra records) and near-duplicate candidates.
   Same-template variants (resize/crop/compression of one still) give
   easy positives; different frames of the same film/actors give the
   hardest negatives. These are real images, already local, zero new
   requests. Limitation: they lack meme text overlays, so they cannot
   be the whole set — proposed cap: at most 25% of pairs.
3. **Synthetic transforms** (crop, overlay, color shift of a template)
   may augment debugging but **do not count** toward the 200; the
   amendment says real data.

Proposed composition (Mohamed edits): ~80 true matches (including
cropped/overlaid/recompressed), ~80 hard negatives (same film, same
actors, different frame; same actors, different film), ~40 easy
negatives (unrelated). Labelling: human verdict per pair
(match / no-match / unsure→excluded from scoring, kept for review),
labeller named in the record; a second pass on disagreements.
Split: thresholds tuned on one half, reported on the held-out half, so
reported precision/recall is not the tuning score. Split by template,
never by pair, to avoid leakage.

### 4.2 Methods measured (each alone, then combined)

- `dhash64` Hamming distance (and `phash64` as a variant row)
- CLIP-class embedding cosine (local free model only, §8)
- ORB keypoints + RANSAC homography inliers (inlier count + ratio)
- Combined rule from ADR-0002 (two strong signals agree → high;
  one → review; none → reject), with "strong" defined by the
  per-method thresholds this calibration produces

Metrics per method: precision, recall, and the threshold that produced
them; plus precision at the operating point we would actually ship.
Precision first: a false accept poisons OCR, slots, and training;
a false reject only loses one meme.

### 4.3 Results table — TEMPLATE, measurement not yet run

No numbers exist yet. Cells stay empty until the labelled set exists;
filling them from the synthetic demo would be fabrication.

| Method | Threshold | Precision (held-out) | Recall (held-out) | Pairs scored |
|---|---|---|---|---|
| dhash64 Hamming |  |  |  |  |
| phash64 Hamming |  |  |  |  |
| CLIP-class cosine |  |  |  |  |
| ORB + RANSAC inliers |  |  |  |  |
| Combined (ADR-0002 rule) |  |  |  |  |

### 4.4 Threshold-setting rule (from numbers, decided now)

- Operating point: highest recall subject to held-out precision
  ≥ 0.95 for the high-confidence zone (target proposed; Mohamed may
  set 0.98 — cost is more manual review, benefit is cleaner slots).
- Medium/review zone: everything between the high threshold and the
  reject threshold where recall gain is real; sized so expected review
  load per template stays humanly feasible (report the count).
- If no method/combination reaches the precision target on real pairs,
  stage 3 does not scale; the report says so and matching stays
  human-confirmed. That is a valid calibration outcome, not a failure
  to hide.

## 5. Stage 4–5 notes (unchanged except reach, §7)

Storage keeps **all** accepted memes; selection marks a working set
(§7), it never deletes. Exact duplicates documented via `sha256`,
near-duplicates flagged for review, rights `research_only` by default.
OCR stays a swappable local adapter (Tesseract-class baseline;
PaddleOCR/EasyOCR alternatives from v1 remain candidates, all local
and free); speaker attribution is inference with confidence, empty
when unknown; manual correction round-trips without losing the raw OCR.

## 6. Stage 6 — availability gate before slot design

Rule: **count first, design second.** Before the slot extractor is
designed, run stages 2–3 (manual import at minimum) over a defined
template sample and report the distribution of accepted memes per
template across all sources. Slot inference from cross-meme comparison
needs several memes per template; if reality provides one, the design
must change — and this section says how, in advance.

### 6.1 Measurement protocol

- Sample: all templates with a verified reference image, or a named
  subset Mohamed chooses (report which; a hand-picked easy subset
  would bias the gate).
- Count accepted memes per template (high-confidence + human-confirmed
  medium), deduplicated by `sha256`, near-duplicates counted once with
  a flag. Rejected/duplicate candidates reported separately — they
  measure source quality, not availability.
- Report distribution, not just a mean: buckets 0 / 1 / 2 / 3–5 /
  6–10 / >10, median, and share of templates with ≥3 memes.
  Per-source breakdown, so one strong source cannot mask empty others.

### 6.2 Distribution report — TEMPLATE, not yet measured

Blocked on the same thing as §4: no real candidates collected yet.

| Memes per template | Templates | Share |
|---|---|---|
| 0 |  |  |
| 1 |  |  |
| 2 |  |  |
| 3–5 |  |  |
| 6–10 |  |  |
| >10 |  |  |
| Median |  |  |
| Share with ≥3 |  |  |

### 6.3 Design branches (decided now, chosen by the numbers)

- **Most templates ≥3 memes** → v1 design stands: slots inferred by
  comparing captions across memes (constant wording = pattern, varying
  person/job/place/amount = slot), minimum two independent supporting
  memes per slot, `slot_evidence` links required.
- **Most templates have 1–2 memes** → cross-meme comparison cannot be
  the primary mechanism. Design changes to: slots proposed from the
  template's own original dialogue + single-meme annotation (human or
  local model proposes, human confirms), each slot marked
  `evidence_count = 1` and low-confidence until a second meme appears;
  synthetic caption generation (template + slot values written by
  Mohamed/model, labelled synthetic in `caption_examples`) carries
  training volume instead of pretending real examples exist; fewer,
  coarser slots per template (only roles the dialogue structure
  forces); template clustering — templates sharing scene structure
  pool evidence, with cluster-level slots reviewed per template.
- **Most templates have 0 memes** → discovery is the bottleneck, not
  slots. Stage 6 pauses; effort moves to adapters/manual collection
  and to templates chosen because memes demonstrably exist. Designing
  a slot extractor for an empty corpus is explicitly not done.

## 7. Reach dropped; selection redesigned

Reach (views/likes/shares) is **not a requirement, not collected as a
goal, and never a ranking signal**. Closed platforms do not expose it
to crawlers; where a source happens to present it, it may be stored as
optional raw metadata with its collection time, empty otherwise —
missing is never zero, and values are never compared across platforms.

Consequences:

- ADR-0001's "rank accepted by reach, keep top 10" is superseded in
  that part. The candidate-pool half of ADR-0001 stands.
- Selection of a working set per template (size configurable, default
  10, all accepted kept regardless) ranks by, in order:
  1. **Match confidence** (high-confidence before human-confirmed
     medium) — verified sameness beats everything.
  2. **Caption/text quality** — readable, complete caption text present
     (OCR confidence + human-verified flag); a meme whose text cannot
     be read teaches slots nothing.
  3. **Diversity** — distinct caption wording, layout/panel variant,
     and source; cap per source so one site's copies cannot fill the
     set. Diversity is what slot inference (§6) actually consumes.
  4. **Image quality** — resolution/sharpness sufficient for OCR;
     exact/near duplicates already collapsed in stage 4.
- `search_rank` remains stored for source-quality analysis only.
- Schema: `views/likes/shares/comments/reach_score/reach_rank/
  reach_collected_at` become deprecated-optional (kept for raw metadata
  if a source provides it, never required, never computed into a
  score); `selected_top10` renamed in meaning to selected-set flag
  (proposal in §9; CSVs not modified without approval).

## 8. Hard constraints (non-negotiable)

- **Zero budget.** No paid API, no card, no trial that asks for one.
  Local free models only: Tesseract-class OCR, CLIP-class embeddings,
  classical CV (hashes, ORB). Anything needing a key or a card is out,
  however good it looks.
- **HTTP 429: stop immediately, checkpoint, wait, resume.** This
  tightens v1's "wait 60s, retry once" for pipeline adapters: on 429
  the adapter stops, saves checkpoint + log, and resumes only after
  its declared cooldown — by default only with Mohamed's explicit
  word. 403 is a stop, not a puzzle to solve.
- **Never rotate IPs, proxies, sessions, or user-agents** to get around
  a block; never switch origin (e.g. to a notebook host) to evade a
  rate limit. A block is information: record it, report it, wait.
- Respect `robots.txt` and site terms per adapter declaration (§3.1);
  polite delays are part of the adapter, not an afterthought.
- **Copyright:** stills and memes are copyrighted film frames /
  published works. Research and internal training only; **never public
  redistribution**. The repo carries tables, URLs, and hashes — no
  images. `rights_status = research_only` default everywhere.
- Unknown fields stay empty. No fabricated rows, metrics, captions,
  or reach. Synthetic data is labelled synthetic wherever it appears.
- Train/test split by `template_id`; leakage check before any training.

## 9. Schema impact (proposal only — CSVs unchanged until approved)

Add (proposed):

- `meme_candidates.adapter_id` — which adapter produced the row
  (with `source_name`); `meme_candidates.caption_text` — caption as
  presented by the source, empty if absent.
- `source_adapters` table (or config file): adapter declaration from
  §3.1 — rate limit, stop rule, cooldown, access basis, enabled flag
  (automated adapters disabled by default).
- `calibration_pairs` table: pair id, template id, candidate/image
  reference, human label, labeller, split (tune/held-out), per-method
  scores, scored-at, method versions. This is where §4.3 numbers come
  from; without it thresholds are opinion.
- `template_availability` (or fields on enrichment): accepted meme
  count per template per source + measured-at, feeding §6.2.
- `meme_examples.selection_rank` + `selection_reason` (confidence /
  text quality / diversity / image quality) replacing reach rank.

Deprecate (keep columns, drop meaning): `reach_score`, `reach_rank`,
`reach_collected_at` as computed fields; `views/likes/shares/comments`
optional raw only. Rename in meaning: `selected_top10` →
selected-set flag. No column is deleted in this proposal; deletion is
a separate approved migration.

## 10. Blockers and decisions for Mohamed (numbered)

Blockers (honest):

1. No real meme candidates exist yet → §4.3 and §6.2 tables are empty
   templates. Both gates wait on manual-import candidates.
2. No automated source has a verified access basis today; the one
   probed source answered 429 twice. Adapter #2 cannot be chosen
   responsibly until a site + access basis is named.
3. Labelling 200 pairs is human time (Mohamed or a helper); no design
   removes that cost, it only makes it count.

Decisions needed:

1. ~~Approve / edit / reject this v2 + ADR-0005…0008~~ — Accepted
   2026-12-21 by Mohamed. Implementation still needs his go-ahead
   per stage; decisions 2–6 below remain open for their stages.
2. Reference adapter = manual import — approve, or name another first
   adapter with its access basis?
3. Calibration composition (~80/80/40, ≤25% within-library) and who
   labels; precision target 0.95 or 0.98 for high-confidence?
4. Availability sample: all verified templates or a named subset?
5. Selection-set size (default 10) and ranking order in §7 — approve
   or reorder?
6. Schema additions in §9 — approve as proposal to implement later,
   edit, or reject? (No CSV changes until then.)
