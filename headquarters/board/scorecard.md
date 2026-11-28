# Scorecard

Maintained by Growth & Analytics. Every number needs a source and a date. Leave a cell blank rather than guess. How each row is defined and collected: `headquarters/out/growth/metrics-plan.md`. Cost rows: `headquarters/out/growth/unit-economics.md`.

| Metric | This week | Last week | Change | Source | Date |
|--------|-----------|-----------|--------|--------|------|
| Active workflow users (30d) | | | | Not measurable. Needs an approved opt-in or Enhancor-side count (metrics-plan section 2). | 2026-11-28 |
| tein.ai waitlist signups (total) | | | | Not connected. Needs a weekly count from the founder or read-only waitlist access. | 2026-11-28 |
| GitHub stars | 0 | | baseline | GitHub API `GET /repos` | 2026-11-28 |
| GitHub forks | 0 | | baseline | GitHub API `GET /repos` | 2026-11-28 |
| Repo page views, 14d (total / unique) | 0 / 0 | | baseline | GitHub traffic API `GET /traffic/views`, window 2026-11-14 to 2026-11-27 | 2026-11-28 |
| Repo clones, 14d (total / unique) | 1 / 1 | | baseline | GitHub traffic API `GET /traffic/clones`, window 2026-11-14 to 2026-11-27 (single clone on 2026-11-20) | 2026-11-28 |
| ZIP downloads | | | | Not measurable. "Download ZIP" is not counted by GitHub. No Releases exist, so no asset download count. | 2026-11-28 |
| Drafts created | | | | Internal: needs a count of local `runs/` folders. Community: not measurable yet. | 2026-11-28 |
| Draft → HD approval rate | | | | Needs the internal run count (same as above) | 2026-11-28 |
| Cost per draft (USD) | | | | Not computable. Demucs is the only price found (about $0.023/run, unverified). Depth, SAM 3 and Enhancor prices are unknown. See unit-economics. | 2026-11-28 |
| Cost per approved HD clip (USD) | | | | Not computable. Same gaps, plus the approval rate. | 2026-11-28 |
| Reels published | | | | No publishing log yet (Media Studio) | 2026-11-28 |
| Open issues / median first response | 0 / n.a. | | baseline | GitHub API `GET /issues?state=all` (1 open PR, #1, excluded) | 2026-11-28 |

Note: the GitHub traffic endpoints need push access. They answered in this session through its GitHub connection. GitHub keeps only 14 days of traffic, so take a snapshot every week.
