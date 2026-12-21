# ADR-0008: Reach dropped as requirement and ranking signal

Status: Accepted (2026-12-21, approved by Mohamed)

## Decision
Reach data (views, likes, shares, comments) is not a requirement, not
a collection goal, and never a ranking signal. If a source happens to
present it, store raw values + collection time as optional metadata;
missing stays empty, never zero; never compared across platforms.
Selection of a per-template working set (default 10, all accepted
kept) ranks by: match confidence, caption/text quality, diversity
(caption wording, layout variant, source cap), image quality.
search_rank stored for source-quality analysis only.

## Why
Closed platforms do not expose reach to crawlers, and open sources
present it inconsistently; ranking by it would rank by data
availability, not meme value. Slot inference consumes diversity and
readable text, not popularity.

## Alternatives
- Keep reach ranking where available: two-tier selection, biased
  toward platforms that expose numbers; rejected.
- Proxy reach by search rank: search rank is not popularity (already
  established in ADR-0001); rejected.

## Pros / Cons
Pros: selection works identically for manual and automated sources;
no incentive to scrape closed platforms for metrics. Cons: genuinely
famous memes get no priority; accepted — fame is not evidence of
slot-teaching value, and Mohamed can hand-pick exceptions via manual
import ordering recorded as metadata.

## Scalability
Selection criteria are computed from data stages 3-5 already produce;
no per-platform metric normalization to maintain.

## Amends
Supersedes ADR-0001's rank-by-reach/top-10 clause. ADR-0001's
candidate-pool-before-selection rule stands unchanged. Schema reach
fields become deprecated-optional (proposal, ARCHITECTURE_V2_EN.md
section 9); no CSV change without approval.
