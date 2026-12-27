# data — datasets we are evaluating

Datasets we test for suitability in the Egyptian film-comic project.
Tables only: **no meme or film images are stored in this repository**
(copyright / licence). Images are obtained from each dataset's source.

| Folder | Source | Rows | What it is |
|---|---|---:|---|
| `aha_memes_gold/` | QCRI/AHA-MEMES (Hugging Face) | 5,000 | Human-annotated Arabic memes (gold split), text + labels + meta, images excluded |
| `dhliz/` | dhliz.com via Mohamed's Drive `dhliz_data_clean` | 1,315 templates + 603 memes + 977 frames | Egyptian film frames with original captions, memes linked to film/year/actors, images excluded |
| `memexplain/` | QCRI/MemeXplain (Hugging Face) | 5,725 Arabic + 11,040 English | Arabic/English memes with GPT-4o explanations (human-evaluated), text + labels + explanations, images excluded |

See each folder's README for licence, fields, and suitability notes.
