# ADR-0001: Candidate pool before top-10

Status: Accepted (2026-12-21, approved by Mohamed)

Note (2026-12-21): the rank-by-reach clause below is superseded by
ADR-0008 (reach dropped). The candidate-pool rule stands; selection
ranking is now match confidence, caption quality, and diversity.

## Decision
Collect a candidate pool of 50-100 search results per template (configurable),
match all of them, rank only accepted matches by reach, keep top 10.
Search rank is stored separately and never treated as popularity.
Missing reach metrics stay empty, never zero.

## Why
Top-10 search results may contain zero true matches; reach data is often
unavailable or incomparable across platforms. Matching first makes
"top 10" mean top 10 verified memes.

## Alternatives
- Top 10 search results only: cheaper, but silently loses true matches
  and biases toward search-engine ranking.
- Unlimited pool: better recall, unbounded download/review cost and
  more load on source sites.

## Pros / Cons
Pros: honest top-10, measurable search quality, rejected candidates kept
for calibration. Cons: more downloads and matching compute per template;
mitigated by dedupe before matching and polite rate limits.

## Scalability
Pool size is config per run; dedupe by sha256 across runs so repeat
discovery does not re-download. Parallelism capped per source site.
