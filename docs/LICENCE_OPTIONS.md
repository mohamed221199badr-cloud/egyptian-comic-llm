# Licence decision — pending owner approval

Status: **no LICENSE file exists yet.** A public repo without a licence
is all-rights-reserved by default. This note prepares the decision; it
does not make it. Decide before portfolio use.

Two different rights layers must not be confused:

1. **Code and original documentation** (notebooks, schema, ADRs) — the
   owner's to licence.
2. **Film stills and memes** — copyrighted by their studios/creators,
   research-only, never redistributed, and not covered by any code
   licence. The repo contains no images for this reason; data tables
   carry source URLs and hashes only. Collected caption/dialogue text
   in tables should be treated the same way until reviewed.

## Options for the code

| Option | Effect | Fits when |
|---|---|---|
| MIT | Anyone may use/copy/modify, keep copyright notice, no warranty | Maximum portfolio openness, simplest |
| Apache-2.0 | Like MIT plus explicit patent grant and NOTICE handling | Want patent clarity for a larger project |
| GPL-3.0 | Derivatives must stay open under GPL | Want to force forks to stay open |
| No licence (current) | All rights reserved; viewing/forking on GitHub only | Not ready to grant reuse; weak for portfolio claims of open source |

Recommendation to decide, not a decision: MIT or Apache-2.0 for the
code, with an explicit README carve-out that data tables' source
material and all images remain research-only. Whichever is chosen,
add the LICENSE file and a one-line README statement in the same commit.
