# ADR-0005: Pluggable source adapter layer for stage 2

Status: Accepted (2026-12-21, approved by Mohamed)

## Decision
Stage 2 (discovery) is a source adapter layer behind one interface:
search by template image, return normalized candidates (candidate URL,
image URL, caption text when present, raw metadata, source name,
search rank). Each adapter declares its own rate limit, stop rule,
cooldown, and access basis (robots.txt / terms / official API / manual
provision) before first run. Adding a source requires no change to
stages 3-7. First shipped adapter (design): manual import — candidates
Mohamed provides, normalized by the adapter. Automated adapters are
disabled by default and enabled one at a time with Mohamed's word.
On HTTP 429: stop immediately, checkpoint, wait, resume only after
declared cooldown (default: with Mohamed's explicit word). Never rotate
IPs, proxies, sessions, or user-agents; never switch origin to evade a
block.

## Why
One-site discovery is fragile: the only probed source (dhliz.com)
returned HTTP 429 to robots.txt itself, twice, yielding zero. A
contract-first layer lets stages 3-7 be proven with manual candidates
today, and each future source is judged on declared access basis and
measured candidate quality, not hope.

## Alternatives
- Reverse-image adapter first: best theoretical recall, no verified
  zero-budget terms-clean route; scraping search results rejected.
- Keyword/platform adapter first: each site still needs declaration and
  probe; closed platforms expose neither content nor reach to crawlers.
- Hardcode one site, generalize later: stages 3-7 would absorb that
  site's quirks and every new source becomes a refactor.

## Pros / Cons
Pros: pipeline runs with zero automated access; per-source politeness
and stop rules are explicit and auditable; new sources are additive.
Cons: manual import costs Mohamed's time and biases toward memes he
can find; mitigated by recording source per row and treating automated
adapters as measured upgrades, not assumptions.

## Scalability
Pool target and rate limits are per-adapter config; parallelism capped
per source, never per worker, so scaling templates cannot flood a site.
Checkpoint/resume is part of the contract, so long runs survive stops.

## Amends
Extends ADR-0001 (pool rule unchanged) and v1 stage 2; tightens v1
429 handling from wait-retry-once to stop-checkpoint-wait-resume for
pipeline adapters.
