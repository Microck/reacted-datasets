# Reacted Datasets

Full public datasets behind **[reacted.micr.dev](https://reacted.micr.dev)** — labelled X (Twitter) reactions to AI use in video game development.

## Studies included

| Study | Folder | Posts | Accounts | Window (UTC) | Overall split (Pro / Mixed / Anti / None) |
|---|---|---:|---:|---|---|
| **Alva Majo & Claude Code** | [`alva-majo/`](alva-majo/) | 864 | 796 | 2026-12-09 – 2026-12-10 (cutoff 16:49 UTC) | 533 / 18 / 201 / 112 |
| **Big Walk** | [`big-walk/`](big-walk/) | 2,477 | 2,138 | 2026-11-10 – 2026-11-18 (cutoff 2026-11-25) | 1,100 / 160 / 517 / 700 |

## Formats

Each study folder provides the same tables in three standard formats:
- **`.parquet`** — typed columnar format for `pandas`, `polars`, DuckDB, R, and Hugging Face `datasets`.
- **`.csv`** — UTF-8 flat tables for Excel, Google Sheets, and quick inspection (`;` separates multi-value list columns).
- **`.jsonl`** — newline-delimited JSON with native arrays.

## Files per study

- `posts.{parquet,csv,jsonl}` — One row per post: `post_id`, `url`, `author_id`, `author_handle`, `author_name`, `created_at`, `channel`, `lang`, `likes`, `replies`, `views`, `text`, `side` (`pro` / `mixed` / `anti` / `none`), `arguments`, plus all post-level rubric annotations (`code_yes_art_no` in `alva-majo`).
- `authors.{parquet,csv,jsonl}` — One row per unique account: `author_id`, `handle`, `display_name`, `bio`, `location`, and `traits` (bio, avatar, and verified LGBTQ+/pride-flag labels).
- `aggregates.csv` — Exact group totals and side splits shown in the Data tab on [reacted.micr.dev](https://reacted.micr.dev).
- *(Alva Majo only)* `side-review-manual.csv`, `args-review-manual.json`, and `code-yes-art-no.txt` — audit override logs from Claude Opus 5.5, DeepSeek V4.1 Flash, and manual owner review.

## Quick start (Python)

```python
import pandas as pd

alva_posts = pd.read_parquet("alva-majo/posts.parquet")
alva_authors = pd.read_parquet("alva-majo/authors.parquet")
bigwalk_posts = pd.read_parquet("big-walk/posts.parquet")
```

## Labelling methodology

- **Alva Majo:** First-collection posts (734) and authors (682) were labelled by GPT-6.2 Sol, side-checked by Gemini Neon, re-read by Claude Opus 5.5, and spot-corrected by hand. Second-collection posts (130) and authors (114) were labelled by Claude Opus 5.5. All 864 posts then went through two full DeepSeek V4.1 Flash audit passes plus manual owner adjudication on borderline cases.
- **Big Walk:** All 2,477 posts and 2,138 authors were labelled by GPT-6.2 Sol, with Claude Opus 5.5 verifying all LGBTQ+ and pride-flag candidates.

## License

Annotations, rubrics, override logs, and aggregates are released under **CC BY 4.0**. Original X post texts remain the property of their respective authors and subject to X's Terms of Service.
