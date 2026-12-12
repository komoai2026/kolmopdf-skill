# KolmoPDF Parameter Glossary

Full parameter reference for KolmoPDF tools / Jobs API v1. This file is not auto-loaded; the skill reads it on demand.

## Portable helper CLI

| Operation | Helper command and flags |
| --- | --- |
| Balance | `balance` |
| Status | `status <task_id>` |
| Parse | `parse <file>`; `--table-mode`, `--formula-format`, `--translate`, `--target-lang`, `--output-options`, `--images-as-url`, `--cross-page`, `--enrichment` |
| Translate PDF | `translate <file>`; `--from`, `--to`, `--mode`, `--image-translation`, `--table-translation` |
| Convert | `convert <file>`; `--format` |

All three processing commands accept `--output-dir` and `--upload-id <UUID>`. MCP uses `output_subdir` and `upload_id`. Reuse an upload ID only with the same operation, API key, file and options. After acceptance, query the returned task ID instead.

The helper reads `KOLMOPDF_API_KEY` from its environment. Unless `--output-dir` is set, it writes to `<KOLMOPDF_OUTPUT_DIR>/<task_id>` or `~/kolmopdf-output/<task_id>`.

## Jobs API parse (`POST /api/v1/jobs/parse`) / `kolmopdf_parse_pdf`

| Parameter | Type | Legal values | Default | Billing impact |
| --- | --- | --- | --- | --- |
| `file` / `file_path` | file / string | PDF | — | — |
| `table_mode` | enum | `markdown`, `image` | `markdown` | none |
| `formula_format` | enum | `dollar`, `bracket` | `dollar` | none |
| `enable_translation` | boolean | `true`, `false` | `false` | `true` → 3 pts/page instead of 2 |
| `target_language` | enum | `zh`, `en`, `ja`, `ko`, `fr`, `de`, `es`, `ru`, `pt` | `zh` | only when translation on |
| `output_options` | string[] | `original`, `translated`, `bilingual` | `original` | none |
| `images_as_url` | boolean | `true`, `false` | `false` | none — see download shape below |
| `skip_rotation_detection` | boolean | `true`, `false` | `false` | none |
| `enable_cross_page_merge` | boolean | `true`, `false` | `false` | none |
| `enrichment` | string | `none`, or comma list: `outline`,`summary`,`tables`,`verification` | server default `outline,summary` when configured | **0** extra points |
| `output_subdir` (MCP only) | string | dir name | `<task_id>` | none |

Cost: parse only = `pages × 2`; parse + translate = `pages × 3`. Enrichment is free.

### `enrichment` notes

- Omit field → server defaults (usually outline+summary) **if** server has LLM configured.
- `none` → no sidecars; download matches legacy shape.
- Sidecars never rewrite primary Markdown body.
- Text > 600k chars → AI features skipped; primary download unchanged.

### Download shape

| Case | Download |
| --- | --- |
| No sidecars, `images_as_url=false` | ZIP (md + images) or single md |
| No sidecars, `images_as_url=true` | Single Markdown or ZIP of multiple Markdown files, with public image URLs |
| Sidecars produced (any `images_as_url`) | **ZIP**: primary parse entry + `outline.md` / `summary.md` / `enrichment_meta.json` / … |

Result metadata contains `filename`, `kind`, `content_type`, and ZIP `files`. PDF translation returns a ZIP when both layout modes are requested.

## `kolmopdf_translate_pdf`

| Parameter | Type | Legal values | Default |
| --- | --- | --- | --- |
| `file_path` | string | local path to a `.pdf` | — |
| `source_language` | string | language code | `en` |
| `target_language` | string | language code | `zh` |
| `layout_modes` | string[] | `translated_only`, `side_by_side` | `["translated_only"]` |
| `enable_image_translation` | boolean | `true`, `false` | `false` |
| `enable_table_translation` | boolean | `true`, `false` | `false` |
| `output_subdir` | string | any dir name | `<task_id>` |

Cost: `pages × 2`. No parse-stage enrichment.

## `kolmopdf_convert_markdown`

| Parameter | Type | Legal values | Default |
| --- | --- | --- | --- |
| `file_path` | string | `.md`, `.markdown`, or `.zip` | — |
| `target_format` | enum | `word`, `docx`, `html`, `pdf`, `latex`, `tex` | `word` |
| `output_subdir` | string | any dir name | `<task_id>` |

Extension mapping: `word|docx → .docx`, `html → .html`, `pdf → .pdf`, `latex|tex → .tex`.

Cost: 1 credit/task.

## Language codes

| Code | Language |
| --- | --- |
| `zh` | Chinese |
| `en` | English |
| `ja` | Japanese |
| `ko` | Korean |
| `fr` | French |
| `de` | German |
| `es` | Spanish |
| `ru` | Russian |
| `pt` | Portuguese |

## Local extract layout (MCP)

```
<KOLMOPDF_OUTPUT_DIR or ~/kolmopdf-output>/<task_id>/
├── result.zip                 # when download is ZIP
├── <document>.md              # primary markdown (not outline/summary)
├── outline.md                 # optional sidecar
├── summary.md                 # optional sidecar
├── enrichment_meta.json       # optional
├── images/                    # if present
└── ...
```

MCP ranks Markdown entries by filename and size, preferring the original document over sidecars and translated variants. For a translated result, select the requested variant in the output directory.
