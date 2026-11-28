# Unit economics: API cost per draft and per approved 1080p clip

- **Owner:** Growth & Analytics
- **Brief:** `headquarters/out/briefs/2026-11-28-growth-analytics.md` (Bet 4)
- **Written:** 2026-11-28
- **Bottom line:** **we cannot give a total cost per draft or per approved clip yet.** Of the four paid prices, only one (Demucs) has even an unverified public figure. Enhancor's Seedance price, the largest item, is unknown. Every figure below is labelled. Nothing here is a measured cost from our own bills.

## 1. Which paid calls one job makes

Read from `README.md`, `docs/MODELS.md`, `docs/ENHANCOR-API.md`, `pipeline.py`, `audio_workflow.py`, `raw_masks.py`, `seedance_bridge.py` and `workflow.py` on 2026-11-28.

### Default mode: Advanced (depth + SAM 3)

| # | Step | Provider and model | Paid call | When it runs | Code |
|---|---|---|---|---|---|
| 1 | Vocal separation | Replicate `cjwbw/demucs` (htdemucs, pinned version `25a17310…`) | 1 prediction | Every job | `audio_workflow.separate` |
| 2 | Colored depth | Replicate `lucataco/depth-anything-video` (latest version) | 1 prediction | Every job in depth modes | `pipeline.depth_replicate` |
| 3 | Segmentation | Replicate `lucataco/sam3-video` (pinned version `408f82fc…`) | 1 prediction | Every job in depth modes | `raw_masks.segment_raw` |
| 3b | RGB repair (optional) | Same SAM 3 model, on the original RGB video | +1 prediction | Only when the agent or user runs `workflow.py repair-rgb` after a bad depth mask | `workflow.py` |
| 4 | Draft | Enhancor Seedance 2.5, `POST /queue` with `is_draft: true`, `resolution: 1080p` | 1 request | When the user submits a draft | `seedance_bridge.submit` |
| 5 | HD | Enhancor `POST /queue` with `draft_id` (completes the accepted draft at 1080p) | 1 request, billed separately per `docs/ENHANCOR-API.md` | Only after explicit HD approval | `seedance_bridge.submit_hd` |

Status polls (`POST /status`, `GET` prediction) are not documented as billed. Replicate file uploads (`POST /v1/files`) and the media host (Tmpfiles, Catbox fallback) are free in the code path as far as the docs say. **Whether Replicate charges for file storage is not confirmed.**

### Other modes

| Mode | Paid calls before the draft |
|---|---|
| Fast face mesh | Demucs only (face tracking runs locally) |
| Advanced + face mesh | Demucs, depth, SAM 3 (same as default) |
| Depth via Hugging Face Space | Demucs and SAM 3 on Replicate; depth uses the public Space's GPU quota (no price published in the repo) |

### Clip size limits that drive cost

- Input capped at **30 seconds** (`pipeline.normalize`), resampled to **24 fps**, longest side at most **960 px**. Up to 720 frames go to depth and SAM 3.
- Omni (`multi_reference`) mode sends a whole-second duration of 4 to 30 seconds to Enhancor.
- Replicate models billed by GPU time will cost more for longer clips. Enhancor per-second pricing, if that is the model, would also scale with length. Both are unconfirmed.

## 2. Published prices found (2026-11-28)

`replicate.com` and `enhancor.ai` **could not be reached from this session** (DNS blocked by the session's network allowlist). Web search worked, but returns summaries, not the pages. So nothing below was read directly from a provider page.

| Item | Price | Type | Source | Date |
|---|---|---|---|---|
| Replicate `cjwbw/demucs`, per run | **about $0.023 per run (about 43 runs per $1), "varies depending on your inputs"** | **Unverified estimate.** Search-engine excerpt of the Replicate model page; page not opened. A third-party blog quoted about $0.02. | https://replicate.com/cjwbw/demucs | 2026-11-28 |
| Replicate `lucataco/depth-anything-video`, per run | **Unknown.** Search excerpts state Nvidia T4 hardware and "typically complete within 4 minutes", but no price. | Not found | https://replicate.com/lucataco/depth-anything-video | 2026-11-28 |
| Replicate `lucataco/sam3-video`, per run | **Unknown.** Search found no figure. | Not found | https://replicate.com/lucataco/sam3-video | 2026-11-28 |
| Replicate hardware rate (needed to turn T4 run time into dollars) | **Unknown.** Pricing page not reachable. | Not found | https://replicate.com/pricing | 2026-11-28 |
| Enhancor Seedance 2.5 draft | **Unknown.** No public Enhancor price appeared in search. The dashboard needs a login (`docs/ENHANCOR-API.md` notes the 2.5 schema "was not independently retrievable" either). | Not found | https://enhancor.ai, https://app.enhancor.ai/api-dashboard | 2026-11-28 |
| Enhancor Seedance 2.5 HD completion (1080p) | **Unknown** | Not found | Same | 2026-11-28 |

Other resellers publish Seedance 2.5 prices (for example Segmind, Atlas Cloud, CometAPI, Apiframe). **They are not our provider, so their prices are not Enhancor's and are not used here.** They matter only for checking the README's "lowest price in the market" claim (section 5).

## 3. Cost formulas (fill in when prices or bills arrive)

Let:

- `D` = Demucs cost per job, `P` = depth cost per job, `S` = SAM 3 cost per run
- `r` = share of jobs needing an RGB repair (one extra SAM run)
- `E_d` = Enhancor draft charge, `E_h` = Enhancor HD completion charge
- `k` = drafts per prepared job (more than 1 if users submit variations; each variation needs a new prepared job per `seedance_bridge.submit`, so it repeats the Replicate steps too)
- `a` = draft-to-HD approval rate (approved HD clips divided by completed drafts)

**Cost per draft (Advanced mode)** = `D + P + S × (1 + r) + E_d`

**Cost per draft (Fast face mesh)** = `D + E_d`

**Cost per approved 1080p clip** = `(cost per draft) / a + E_h`

The `/ a` term matters most. Rejected drafts are paid for, so at a 50% approval rate every approved clip carries the cost of two drafts. Failed or cancelled provider runs may also be billed, which this formula ignores; it is unconfirmed.

### What we can fill in today

| Term | Value | Basis |
|---|---|---|
| `D` | about $0.023 | Unverified estimate (section 2) |
| `P` | unknown | No price found |
| `S` | unknown | No price found |
| `r` | unknown | No internal run log. The single documented live run (`docs/VALIDATION.md`, 2026-10-06) needed one RGB repair, but one run is not a rate. |
| `E_d`, `E_h` | unknown | No price found |
| `a` | unknown | No internal run log |

**Result: cost per draft and cost per approved clip are not computable today.** Filling in only `D` would give a misleading floor, so this report does not.

## 4. How to get real numbers (better than published prices)

1. **Billing export (fastest, most accurate).** One live draft-to-1080p run was made on 2026-10-06 (`docs/VALIDATION.md`). The founder's Replicate dashboard (per-prediction cost) and Enhancor API dashboard (per-request charge) for that day give the actual cost of one Omni draft plus one HD completion, including one RGB repair. A screenshot or CSV of those lines is enough. **Needs founder.**
2. **Network allowlist.** Allow `replicate.com` and `enhancor.ai` in the session settings so the three Replicate model pages, `replicate.com/pricing` and Enhancor's public pricing (if any) can be read and cited directly. **Needs founder.**
3. **Save Replicate run times locally.** The code saves only the *first* Replicate prediction response (`audio-prediction.json`, `sam-raw-request.json`), not the final one, and saves nothing for depth. The final response contains `metrics.predict_time`. Saving it would let us compute Replicate cost per internal job from the hardware rate. It is a local log, nothing is sent anywhere, but it is a code change. **Needs founder approval, then Product & Engineering.**
4. **Internal run log.** Media Studio counts, per week, job folders with a draft response, a completed draft and an HD response. That gives `k`, `r` and `a`. No media needs to be opened.

## 5. Pricing claims to hold until verified

- `README.md` says Enhancor is "Current the lowest price in the market; with unrestricted use." **We have no data to support this today.** Recommend Marketing does not repeat it in launch copy until Enhancor's per-second price is on file, with a dated comparison against named alternatives. "Unrestricted use" also needs Enhancor's terms on file. (Separately, "Current" looks like a typo for "Currently".)
- `docs/MODELS.md` already says "no free-inference claim is made". Keep that wording.
