# Metrics plan

- **Owner:** Growth & Analytics
- **Brief:** `headquarters/out/briefs/2026-11-28-growth-analytics.md` (Bet 4, due 2026-12-04)
- **Written:** 2026-11-28
- **Status:** plan only. Nothing here changes tracking. Every item marked **needs approval** waits for the founder.

## 1. Two populations, kept separate

The tool runs on the user's own machine with the user's own API keys. TEIN sees nothing by default. So every usage metric is split in two:

| Population | What it is | Can we measure it today? |
|---|---|---|
| **Internal** | Runs made by TEIN (founder, Media Studio) on TEIN's own Enhancor and Replicate accounts | Yes, once someone with account access exports billing and reads local `runs/` folders |
| **Community** | Anyone else who cloned or downloaded the repo | No. Only GitHub-side proxies (stars, forks, clones, views) until an opt-in signal exists |

Never add the two together in a report. Internal numbers tell us cost and approval rate. Community numbers tell us adoption.

## 2. North star: active workflow user (AWU, 30 days)

### Precise definition

An **active workflow user** on date D is a distinct **install ID** that has at least one **completed draft** with a completion timestamp in the window (D minus 30 days, D], in UTC.

- **Install ID:** a random UUID made locally the first time setup runs, stored in a local file. It is not derived from an API key, email, IP address, hostname or hardware. Deleting the file resets it. One person with two machines counts twice, and two people sharing one install count once. Accept that error and report it.
- **Completed draft:** an Enhancor Seedance draft request (`is_draft: true`) whose status poll returned `COMPLETED` and whose result was downloaded and restored to `final-preview.mp4`. In code, this is when `seedance_bridge.wait_and_finish` returns normally. Not counted: submissions that `FAILED` or were `CANCELED`, timeouts, HD completions on their own, and mocked unit-test runs.
- **Internal installs** (TEIN team) are flagged and reported separately, not counted as community AWU.
- **Reported as:** "opt-in AWU (floor)". Any opt-in method undercounts, so the number is a minimum, never a total.

### Ways to measure it, from least to most data collected

| Option | What TEIN would receive | Privacy notes | Effort | Needs |
|---|---|---|---|---|
| A. **Do nothing; use proxies** | Unique clones, stars, forks, issues | Nothing new collected | None | Nothing. Cannot measure AWU. |
| B. **Voluntary "I made a draft" link** in the UI after the first completed draft. It opens a tein.ai page with the install ID in the URL; the user chooses to click. | Install ID, click date | User sees and starts it; nothing sent automatically | Small UI change | Founder approval, Product & Engineering |
| C. **Opt-in anonymous ping** (off by default; asked once at setup, with a plain explanation). On each completed draft it sends `{install_id, event: "draft_completed", app_version, mode, date}` to a TEIN endpoint. | One small event per completed draft | No media, prompts, URLs, keys, file names or IPs stored. Public schema in the repo. Shown in `doctor.py`. Turn off with one `.env` line. | Medium: code change, endpoint, privacy note | Founder approval, Trust & Safety review, Product & Engineering |
| D. **Provider-side aggregate from Enhancor.** The workflow already calls Enhancor. If Enhancor could tag requests from this workflow (for example, a client or partner field) and share a monthly count of distinct customer accounts with at least one completed draft, we get AWU without collecting anything ourselves. | One aggregate count per month | No per-user data reaches TEIN | Depends on Enhancor | Partnership ask (Community & Partnerships); whether Enhancor accepts a tag is unknown |

**Recommendation:** start with D, since it needs no data collection by TEIN, and design C as the fallback. Option B is a cheap stopgap if both stall. Every option except A needs founder approval and Trust & Safety sign-off.

## 3. Metric-by-metric plan

Cadence for all rows: weekly, collected Fridays, written to `headquarters/board/scorecard.md` with source and date.

| Metric | Definition | Source | Collection method | Owner | Status 2026-11-28 |
|---|---|---|---|---|---|
| Active workflow users (30d) | Section 2 | Option C or D | Not possible yet | Growth & Analytics (definition), Product & Engineering (build) | **Not measurable.** Needs an approved option from section 2. |
| tein.ai waitlist signups (total) | Count of unique emails on the tein.ai waitlist at collection time, after removing duplicates and test entries | The waitlist tool's export or admin count (which tool runs the tein.ai waitlist is unknown to HQ) | Founder shares a weekly count (number only, no emails), or grants read-only access to the waitlist tool or site analytics | Marketing (owns the list), Growth & Analytics (reports) | **Not connected.** |
| Waitlist signups from the repo | Signups whose landing URL carries a repo tag, for example `?utm_source=github&utm_medium=readme` | The waitlist tool, if it stores the landing URL | Add UTM tags to the README tein.ai links (counts as a tracking change, **needs approval**) | Marketing | Not set up. Today the README links go to bare `https://tein.ai`. |
| GitHub stars | `stargazers_count` | GitHub REST `GET /repos/{owner}/{repo}` | Automated weekly read (public) | Growth & Analytics | Measured: 0 |
| GitHub forks | `forks_count` | Same | Same | Growth & Analytics | Measured: 0 |
| Repo page views (14d) | Total and unique views over GitHub's trailing 14-day window | GitHub REST `GET /traffic/views` (needs push access) | Weekly snapshot. GitHub keeps only 14 days, so snapshot at least every 14 days or the data is lost. Store raw JSON in `headquarters/out/growth/data/` (to be created when collection starts). | Growth & Analytics | Measured: 0 / 0 |
| Repo clones / ZIP downloads | Clones: total and unique over 14 days (GitHub traffic). ZIP: "Download ZIP" from the code page is **not counted by any GitHub API**. | `GET /traffic/clones`. For ZIPs, publish a GitHub Release with the ZIP as an asset, then read `assets[].download_count` from `GET /releases`. | Weekly snapshot. Ask Product & Engineering to publish a Release (**needs approval**). | Growth & Analytics; Product & Engineering for releases | Clones measured: 1 / 1 unique. ZIP downloads not measurable (no releases). |
| README-to-setup conversion | Setup completions divided by unique repo viewers, same week | Numerator: opt-in setup event (option C, event `setup_ok` when `doctor.py` passes). Denominator: unique views. | Until C exists, report the **proxy** unique clones ÷ unique views, labelled as a proxy | Growth & Analytics | Proxy cannot be computed: 0 unique views (dividing by zero) |
| Drafts created | Internal: count of job folders with `seedance-response.json`. Community: count of `draft_completed` events (option C) | Internal: local `runs/` folders on TEIN machines, plus the Enhancor dashboard request history. Community: C or D. | Internal: weekly count by Media Studio (a script that counts files, no media read). | Media Studio (internal), Growth & Analytics | Not collected |
| Draft → HD approval rate | Internal: job folders with `hd/response.json` ÷ job folders with a completed draft (`final-preview.mp4`), same cohort week | Local `runs/` folders | Same weekly count as above | Media Studio, Growth & Analytics | Not collected |
| Cost per draft (USD) | Sum of Replicate prediction costs and the Enhancor draft charge for one job, up to and including the draft | Replicate dashboard (per-prediction cost) and Enhancor API dashboard (per-request charge) for TEIN's own accounts | Founder exports both billing views for the period; match by prediction or request ID saved in each job folder | Growth & Analytics (with founder) | **Not measurable.** No billing access, and public prices could not be fully retrieved. See `unit-economics.md`. |
| Cost per approved HD clip (USD) | (All internal draft costs in the period + all HD completion charges) ÷ approved HD clips in the period | Same as above | Same as above | Growth & Analytics | Not measurable. Formula in `unit-economics.md`. |
| Reels published | Count of short-form posts containing workflow output, by platform, with URL | Media Studio publishing log; platform analytics | Media Studio keeps a log (date, platform, URL, consent reference) | Media Studio | Not collected; no log exists |
| Open issues / median first response | Open issues (pull requests excluded). Median hours from issue creation to the first comment by a maintainer, for issues opened in the last 30 days | GitHub REST `GET /issues?state=all` and `/issues/{n}/comments` | Weekly automated read | Community & Partnerships (response), Growth & Analytics (reports) | Measured: 0 issues; median not applicable. One open PR (#1). |

## 4. Collection gaps and what fixes each

| Gap | Fix | Who approves |
|---|---|---|
| No waitlist count | Founder sends the weekly total or grants read-only access to the waitlist tool | Founder |
| No billing data | Founder exports Replicate and Enhancor usage for TEIN's accounts, or grants read-only billing access | Founder |
| No public prices for SAM 3, depth, or Enhancor Seedance in this session | Allow `replicate.com` and `enhancor.ai` in the session's network settings, or the founder pastes the current price lines | Founder |
| Replicate run time not saved | The pipeline saves only the first prediction response, so the final `metrics.predict_time` is lost. Saving the final prediction JSON in each job folder would give exact Replicate run times for internal jobs. This is a local log only, nothing is sent anywhere. | Founder, then Product & Engineering |
| GitHub traffic is lost after 14 days | Snapshot weekly | None (read-only) |
| No community usage signal | Section 2, options B to D | Founder, Trust & Safety |
