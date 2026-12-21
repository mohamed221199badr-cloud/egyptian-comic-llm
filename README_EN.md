# Egyptian Comic Templates

Egyptian film-scene comic templates collected from multiple sources into one
unified schema, then a discovery pipeline that finds real published memes
using each template, extracts their texts, and infers reusable semantic
slots — toward a model that picks a template for a situation and rewrites
the caption in Egyptian Arabic.

Notebooks, in run order: schema/data model, re-download collected images
from their original source via a URL+hash manifest (the repo ships no
images), second-source collection with a cooldown guard, meme discovery
pipeline (offline synthetic demo included), and threshold/OCR calibration.

Rules: same unified schema for every source; respect robots.txt and site
terms; on HTTP 429/403 wait 60s, retry once, then stop — no bypass, no
proxy. Free tools only. Film stills and memes are research-only and are
not redistributed. Code licence choice is the owner's pending decision.

Status: 554 records / 551 unique from source one; zero from source two
after an HTTP 429 stop; pipeline design approved 2026-12-21;
no training yet.
