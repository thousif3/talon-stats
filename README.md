# talon-stats

A static dashboard (`index.html`) and its data file (`stats.json`) for my TALON system. Live page: [thousif3.github.io/talon-stats](https://thousif3.github.io/talon-stats/).

## Current state: demo data
Since November 2026 the numbers are **demo data**. A GitHub Action (`.github/workflows/daily-mock-stats.yml`) runs `dev/mock-stats.mjs` once a day and commits invented numbers; the commit messages and the workflow header say so, the three news items are marked as mock, and the top jobs use placeholder companies and `example.com` links. The pipeline counts in `stats.json` and on the page carry no label, so do not read them as real. Earlier commits came from the real exporter, `github-export.mjs`, which pushed a snapshot of the TALON pipeline roughly every hour. If that exporter runs again, it will overwrite the demo files.

## Files
| File | What it is |
|---|---|
| `index.html` | The dashboard page |
| `stats.json` | The data the page reads (demo data today) |
| `github-export.mjs` | Exporter that builds both files from the TALON pipeline and pushes them |
| `dev/mock-stats.mjs` | Seeded generator of demo numbers, seeded by the UTC date |
| `.github/workflows/daily-mock-stats.yml` | Daily demo-data publish at 00:00 UTC |

## `stats.json` shape
Top-level keys: `generatedAt`, `generatedAtET`, `pipeline` (counts), `lastRuns` (timestamps), `aiCosts` (`totalSpent`, `totalCalls`), `recentNews` and `topJobs`.

## Limitations
The page reflects whichever writer ran last. There is no test for either generator.

TALON itself is described in [talon-activity](https://github.com/thousif3/talon-activity); its source is not public.
