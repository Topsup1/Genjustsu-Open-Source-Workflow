# Token and credit usage audit: 2026-11-29

- **Owner:** Finance & Accounting (AI). For the Chief of Staff. Founder request, 2026-11-29.
- **Machine-readable copy:** `headquarters/out/finance/token-usage-2026-11-29.json`
- **Scope:** HQ start (2026-11-28) to 2026-11-29 ~19:00 UTC.
- **Source for every token figure:** `subagent_tokens`, **as reported by the agent runtime, per run** (tokens processed in that run). The Chief of Staff collected them on 2026-11-29.
- **Not included:** the Chief of Staff main session (it can't be measured from inside the session, so it is **unknown, not included**) and this Finance run (not yet known). Real HQ usage is higher than the measured total.
- **No dollars.** Tokens processed are not billed dollars. The Claude plan limit and USD cost are unknown, and I have not estimated them. All savings figures are **estimates** and are labelled that way.

## Bottom line

1. **2,084,915 tokens measured across 20 runs.** 85.5% went to BunnyVerse, 10.8% to TEIN/Genjustsu and 3.7% to HQ setup.
2. **More than half the total (1,102,494 tokens, 52.9%) came from 7 resumed runs.** Media Studio's trailer agent has now run 6 times (1 fresh start, 5 resumes). Each resume re-read all the earlier context and added about 28,000 to 40,000 tokens to the run before it. The latest resume, applying the Council decisions, used 233,827 tokens. A fresh agent with a short handoff would have needed about 80,000 (estimate).
3. **Paid meters are low.** ElevenLabs is at 567 of 131,000 characters (0.43%) with $0 overage. Higgsfield spend is unknown, and HQ has generated nothing there. No project is near 75% of a known cap.

## 1. Totals

### By department

| Department | Runs | Tokens | Share | Avg per run | Main cost driver |
|---|---|---|---|---|---|
| Marketing | 6 | 739,120 | 35.5% | 123,186 | Four BunnyVerse naming runs, two of them resumes. Web search-crowding scans. Long outputs (`bunnygang-name-options.md` is 59.7 KB). |
| Media Studio | 6 | 879,175 | 42.2% | 146,529 | One agent run 6 times (1 fresh start, 5 resumes): 62,327 → 90,120 → 124,592 → 164,169 → 204,140 → 233,827. The script file it re-reads is 73.6 KB. |
| Advisory Council | 2 | 171,074 | 8.2% | 85,537 | Two sessions on one naming topic. Each read 4 to 6 large files in full. |
| Trust & Safety | 2 | 150,781 | 7.2% | 75,390 | The clearance research (88,021) had to rely on web search. |
| Growth & Analytics | 1 | 67,761 | 3.3% | 67,761 | Close to the per-run floor (see pattern D). |
| HQ Monitor | 1 | 63,135 | 3.0% | 63,135 | Git log plus board reads. Close to the floor. |
| Web fetch helper (CoS tooling) | 2 | 13,869 | 0.7% | 6,934 | Small, single-purpose calls. The runtime did not report what they were for. |
| Chief of Staff (main session) | n/a | unknown, not included | n/a | n/a | Not measurable from inside the session. |
| Finance & Accounting (this run) | n/a | not yet known, not included | n/a | n/a | |
| **Total measured** | **20** | **2,084,915** | **100%** | 104,246 | |

### By project

| Project | Tokens | Share | Runs included |
|---|---|---|---|
| BunnyVerse | 1,781,840 | 85.5% | T&S clearance; Marketing name options, comparison, hero names, rival names and open-questions memo; all 6 Media Studio runs; both Council sessions |
| TEIN / Genjustsu | 226,071 | 10.8% | T&S consent policy and examples review; Growth scorecard and unit economics; Marketing launch plan |
| HQ setup | 77,004 | 3.7% | HQ Monitor first report; web fetch helper (I assigned it here because its purpose was not reported) |

Every run is listed in the JSON with its task, token count, project and whether it was a resume.

### Other meters

| Meter | Used | Limit | Remaining | Unit | Resets | Source and date |
|---|---|---|---|---|---|---|
| ElevenLabs characters (Creator plan) | 567 (0.43%) | 131,000 | 130,433 | characters / month | 2026-12-28 | Connected ElevenLabs account, read by the CoS 2026-11-29 ~19:03 UTC. Overage $0. |
| of which: 3-line name test, eleven_v4 | 208 (57 + 73 + 78) | n/a | n/a | credits | n/a | ElevenLabs price report, relayed by the CoS. About $0.038 total (1.04¢ + 1.33¢ + 1.42¢). |
| of which: 3 Voice Design rounds (Reyo, Coach, Rival Captain) | 359 (derived) | n/a | n/a | characters | n/a | **Derived:** 567 minus 208. ElevenLabs did not itemise this part. |
| ElevenLabs voice slots | 3 | 30 | 27 | voices | n/a | Connected account, 2026-11-29 |
| Higgsfield credits (BunnyVerse trailer) | **unknown** | ~350 | unknown | credits | n/a | Cap from the founder, 2026-11-28 (decision log). The founder hasn't shared usage. HQ has generated nothing. |
| Claude plan usage | unknown | unknown | unknown | n/a | n/a | Not available. Not estimated. |

All ElevenLabs usage is attributed to **Media Studio / BunnyVerse**. The CoS gave the ElevenLabs figures in two units: an account `character_count` of 567, and 208 "credits" for the name test. I have treated them as the same unit. Creator-plan accounting appears to use credits and characters interchangeably for this usage, but that is **unconfirmed**.

**Cap check:** ElevenLabs is at 0.43% (below 75%). Higgsfield can't be checked until the founder shares usage. No 75% warning is due.

## 2. Patterns

**A. Repeated resumes re-read growing context (largest driver).** Each Media Studio run was bigger than the last, by +27,793, +34,472, +39,577, +39,971 and +29,687 tokens. The 5 resumes total 816,848 tokens. Starting fresh each time at the first-run size (62,327) plus reading the current script (about 18,000 tokens, an estimate from 73.6 KB ÷ 4) would have cost about 400,000 (estimate).

**Concrete example:** the 6th run applied the Council decisions to the script, a focused editing task. As a resume it used 233,827 tokens. A fresh agent given a handoff of no more than 300 words, the decisions file section and the script would have used about 80,000 (estimate). That one run could have saved about 150,000 tokens. Marketing's two resumes (124,298 and 161,348) show the same pattern.

**B. Many runs for one decision.** The BunnyVerse naming question used 5 Marketing runs, 2 Council sessions and 1 T&S clearance, about 1,000,000 tokens in total. Every extra run pays the startup floor again (see D), on top of its own work.

**C. Large shared files are read in full by many agents.** The trailer script (73.6 KB) and `bunnygang-name-options.md` (59.7 KB) are inputs to the Council review, the final decisions, the open-questions memo and the name runs. The Council's final decisions alone list 6 files to read. The four largest BunnyVerse files total about 176 KB, roughly 44,000 tokens (estimate), each time all of them are read.

**D. A floor of roughly 60,000 tokens per agent run.** The smallest full-agent runs were 62,327, 62,760, 63,135 and 67,761. The web fetch helper, which loads almost nothing, used about 7,000. The repo files every agent must read (CLAUDE.md or AGENTS.md, role file, board files) are only about 10 to 15 KB, roughly 3,000 to 4,000 tokens. So most of the floor is probably runtime overhead such as system prompt, tool definitions and connected-tool instructions. **This is an inference, not a measurement.** At 20 runs, the floor could explain up to about 1,200,000 tokens (estimate, upper bound).

**E. Web-search-heavy tasks.** The T&S clearance, the Marketing name runs and the open-questions memo all ran search-crowding scans. Marketing's results lived inside long reports, not a reusable findings file, so later runs could search similar ground again.

**F. Long reports.** Deliverables range from 18 to 74 KB. Length costs twice: once to write, and again every time another agent re-reads the file.

## 3. Recommendations, ranked by expected savings

All savings are **estimates** based on the 2026-11-29 pattern. They are not guarantees.

| Rank | Recommendation | How | Est. savings |
|---|---|---|---|
| 1 | **Fresh agent with a short handoff instead of a 3rd or later resume** | Allow at most 1 resume. After that, the agent writes a handoff of no more than 300 words (decisions, open items, file and section pointers) and a new agent starts from it. | 380,000 to 530,000 tokens on a day like this one (about 18 to 25% of measured). Run 6 alone: about 150,000. |
| 2 | **Batch related questions into one brief; use the Council once per real decision** | One Marketing brief covers the hero, rival and team names and the open questions together. Call the Council only for founder-level, hard-to-reverse choices, once, after all inputs are ready. | 150,000 to 300,000 tokens per naming-style decision cycle (2 to 4 fewer runs at about 60,000 to 100,000 each) |
| 3 | **Give agents exact file sections; split large files** | Briefs name sections, for example "trailer script §6 names table only". Split the trailer script into script, shot list and names files, and split name-options by topic. | 50,000 to 150,000 tokens per day at the current pace |
| 4 | **Cap report length** | Body of about 1,500 words with a top summary. Evidence goes in an appendix or separate file that others read only if needed. | 30,000 to 100,000 tokens per day, mostly from smaller re-reads |
| 5 | **Reuse search results saved in files** | Keep one findings file per topic (query, date, URL, one-line result) under `headquarters/out/<dept>/research/`. Agents check it before searching again. | 10,000 to 50,000 tokens per research cycle |
| 6 | **Measure and trim the per-run floor** | Product & Engineering checks what each subagent loads at start, such as tool definitions and connected tools. Use the lean helper pattern for simple lookups. | Unknown until measured. Possibly the biggest lever. |

## 4. Proposed weekly token budgets (proposal, not approved)

These are discipline limits in tokens, not dollar caps. The Claude plan limit and USD cost are unknown, so the budgets can't be tied to money yet. They assume recommendations 1 to 4 are adopted.

| Department | Weekly budget (tokens) | 75% alert | Basis |
|---|---|---|---|
| Marketing | 600,000 | 450,000 | About 6 runs at 100,000 |
| Media Studio | 500,000 | 375,000 | About 5 runs at 100,000, no chained resumes |
| HQ Monitor | 450,000 | 337,500 | 7 daily reports at about 65,000 |
| Trust & Safety | 300,000 | 225,000 | About 3 to 4 reviews |
| Growth & Analytics | 200,000 | 150,000 | Weekly scorecard plus 1 to 2 analyses |
| Advisory Council | 200,000 | 150,000 | About 2 real decisions |
| Legal Counsel | 200,000 | 150,000 | New; no history |
| Product & Engineering | 200,000 | 150,000 | New; no history |
| Finance & Accounting | 150,000 | 112,500 | New; no history |
| Business Advisor | 150,000 | 112,500 | New; no history |
| Community & Partnerships | 100,000 | 75,000 | No runs yet |
| CoS tooling (web fetch helper) | 50,000 | 37,500 | 2 calls used 13,869 |
| **Total** | **3,100,000** | | Day 1 alone used 2,084,915 (measured), but that included setup and the BunnyVerse naming burst. |

- **At 75%:** HQ Monitor flags it in the daily report, and the CoS tells the department lead and the founder.
- **At 100%:** no new runs for that department that week without the founder's OK through the CoS. Finance stops recommending further runs.
- Weeks run Monday to Sunday (UTC). Review after 2 weeks of real data, around 2026-12-13.

### How the HQ Monitor should report usage daily

1. **Log at the source.** Right after each run, the CoS appends one line to a usage log (suggested: `headquarters/board/token-log.csv` with columns `date, department, project, task, tokens, resumed(y/n), resume_count, source`). I have not created this file; it needs CoS agreement.
2. **Add a "Usage" section** to the daily report:
   - one row per department: runs today, tokens today, week-to-date, budget, % used, flag (75% or 100%);
   - project split (TEIN, BunnyVerse, HQ setup);
   - the largest run of the day;
   - any agent resumed twice or more (flag as rule 1);
   - meters: ElevenLabs used/limit and reset date, Higgsfield used/cap, Claude plan (unknown until the founder shares it).
3. Label figures "as reported by the agent runtime, per run". Note that the CoS session isn't included.
4. Keep the section to one table plus up to 3 flags so the report doesn't grow its own floor.

## 5. Needs the founder

1. **Share the Higgsfield usage or billing screen**, with plan, credits left and anything spent on the trailer, so the ~350-credit cap can be reconciled. It also unblocks the plan confirmation that T&S gate 2 needs.
2. **Decide whether to set a Claude usage budget**, and share the plan type and its limits, or the usage page, so token budgets can be tied to a real limit or dollar figure.
3. **Approve or edit the proposed weekly token budgets** and the 75% and 100% rules in section 4.
4. **Approve the "1 resume, then fresh agent" rule** and the report-length cap as HQ working rules. The CoS records them in the decision log.
5. **Confirm the ElevenLabs Creator monthly cost and who pays for it**, and the same for the Claude plan, for the subscriptions register in `headquarters/board/budget.md`.
6. **Set the monthly spend cap** in `headquarters/board/priorities.md`. It is still blank.

Needs a CPA: no for this audit (internal usage tracking, no tax treatment involved). **Yes before** allocating shared costs such as the Claude plan or ElevenLabs between TEIN and the founder's personal BunnyVerse brand: 85.5% of measured tokens went to BunnyVerse, and how cross-brand or cross-entity costs are booked has tax and entity consequences.
