# AI Dashboard Medium Drafts

## What this repo is
Screenshot-based technical writeup of the [AI Landscape Dashboard](https://nosnow111.github.io/ai-landscape/) for Medium publication.

- **`technical_medium.html`** — single-page article with text headers + section screenshots
- **`medium_images/`** — PNGs captured from `docs/technical.html` via `screenshot_sections.py`
- **GitHub Pages URL:** `https://nosnow111.github.io/ai_dashboard_medium_drafts/technical_medium.html`

## Source of truth
The source is `docs/technical.html` in the `ai-landscape` repo at `~/GITHUB_AI/ai-landscape/`.

`technical_medium.html` is a **derivative**: it mirrors section titles/subtitles from `technical.html` and shows screenshots of each section's content. It is NOT auto-generated — it needs manual updates when `technical.html` changes.

## When technical.html changes

Two things need updating:

### 1. Text — section titles and subtitles in technical_medium.html
Edit `technical_medium.html` directly: update section `<h2>` and subtitle `<p>` text to match the new `technical.html` section headings.

### 2. Screenshots — regenerate affected sections
Run from `~/GITHUB_AI/ai-landscape/`:
```bash
# Start a local server on port 8742 (if not already running):
python -m http.server 8742 --directory docs &

# Regenerate specific sections (comma-separated section IDs):
python screenshot_sections.py --sections rag,crossval,roadmap

# Regenerate all sections:
python screenshot_sections.py
```

Images write directly to `~/GITHUB_medium/ai_dashboard_medium_drafts/medium_images/`.

After regenerating, commit and push this repo:
```bash
cd ~/GITHUB_medium/ai_dashboard_medium_drafts
git add medium_images/ technical_medium.html
git commit -m "Update screenshots and text for v1.x.x"
git push
```

## Section IDs (for --sections flag)
| ID | Section title |
|---|---|
| `overview` | System Overview |
| `pipeline` | Pipeline Architecture |
| `agents` | Agent Architecture |
| `spec` | Spec-Driven Content Generation |
| `rag` | Web-Search Grounding |
| `crossval` | Dual-Model Cross-Validation |
| `fallback` | Fallback Chain Architecture |
| `parallel` | Parallel Execution & Coordination |
| `reliability` | Reliability Patterns |
| `schedule` | Refresh Schedule & Cost Model |
| `deployment` | Deployment Architecture |
| `methodology` | Design Methodology (all 4 sub-sections) |
| `methodology-spec` | 12-1 Spec-Driven Design |
| `methodology-research` | 12-2 Research-First vs Iterative Generation |
| `methodology-different` | 12-3 What We'd Do Differently |
| `methodology-principles` | 12-4 Design Principles Summary |
| `claudemd` | CLAUDE.md (both sub-sections) |
| `claudemd-overview` | 13-1 Overview & Section Skeleton |
| `claudemd-practices` | 13-2 Best Practices |
| `roadmap` | Production Readiness Roadmap |
| `key-rotation` | API Key Rotation (all 4 sub-sections) |
| `key-rotation-tiers` | 15-1 Strategy Overview |
| `key-rotation-openai` | 15-2 OpenAI Automated Flow |
| `key-rotation-anthropic` | 15-3 Anthropic Semi-Automated Flow |
| `key-rotation-safety` | 15-4 Safety Notes & Commands |

## Version tracking
When bumping the dashboard version (e.g. v1.3.0), update:
- The `<span class="badge">` text in `technical_medium.html` header (currently shows the article version label)
- The intro paragraph in `technical_medium.html` if the section count changes (currently "15 sections below")

## Key decisions
- **No auto-generation** — `technical_medium.html` is intentionally hand-maintained so Medium article text can be edited independently of the live site
- **Screenshots not committed to ai-landscape repo** — they live here because they're publishing artifacts, not pipeline outputs
- **Local server on port 8742** — `screenshot_sections.py` hardcodes this port; don't use it for anything else
