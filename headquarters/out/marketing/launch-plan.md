# Genjustsu: First Public Launch Plan

**DRAFT - not approved for publishing**

- **Owner:** Marketing Director
- **Brief:** `headquarters/out/briefs/2026-11-28-marketing.md` (Bet 1: grow the tein.ai waitlist)
- **Prepared:** 2026-11-28, for Advisory Council review and founder approval (due 2026-12-11)
- **Inputs:** `.agents/product-marketing.md`, `README.md`, `headquarters/board/priorities.md`, `examples/README.md`, the 2026-11-28 weekly brief, and web research (sources in §4 and §11)
- **Skills applied:** launch (ORB framework, readiness gate, Product Hunt playbook), product-marketing (positioning, anti-persona, switching forces), competitors (evidence discipline), marketing-plan (AARRR tagging, hope-is-not-a-strategy rule), social (platform formats, no AI tells)
- **Budget:** $0. No ads, no outreach, no publishing. Everything below is a plan and draft copy only.

Every piece of copy in this file, including the sample posts, is **DRAFT - not approved for publishing**.

---

## 0. Assumptions to confirm (founder)

None of these come from a source. Each changes the plan if wrong.

| # | Assumption | Why it matters | If wrong |
|---|-----------|----------------|----------|
| A1 | **The primary audience is agent-native developers and AI tinkerers.** AI video creators come second (see §2). | It sets the channel order: GitHub, HN and X first; TikTok and Reels later. | If creators come first, short-form video moves to week 1. That makes the T&S consent clearance a hard blocker from day one. |
| A2 | **Joining the tein.ai waitlist gets you early access to TEIN's API platform and future open-source workflows.** Genjustsu itself needs no signup. | Every CTA in the plan points to the waitlist. We have to say truthfully what people get for joining. | If the waitlist promises something else (credits, hosted Genjustsu, pricing), CTA copy and the PH listing must change. |
| A3 | **The launch window is 2027-01-05 to 2027-01-24**, the first three weeks of Q1 2027. December is spent on readiness. | Late December traffic on HN, PH and Reddit is weak. Q1 is also the quarter in `priorities.md`. | If the founder wants December, compress §6 and accept weaker reach. |
| A4 | **The Enhancor relationship is a partnership the founder can disclose publicly.** Whether it is paid, affiliate, referral or equity is unknown. | HN and Reddit will ask why a free tool links to one paid API. Undisclosed affiliate links get launches flagged. | If there is a referral fee, every post must disclose it (T&S to word it). |
| A5 | **No customer quotes, usage numbers or third-party results exist yet.** The repo had 0 stars, 0 forks and 0 issues on 2026-11-28. | Launch copy relies on the product demo, not social proof. | If beta users exist, recruit 3-5 for launch-day comments and quotes, with permission. |
| A6 | **The founder (Sirio Berati) is the public face on HN, PH and X** and can staff launch days in real time. | All three platforms reward a responsive maker. A company account alone underperforms. | If not, pick one HQ human for launch days. An agent must not post replies under a person's name. |
| A7 | **"Cheapest" and "lowest price in the market" stay out of all launch copy** until T&S approves a dated price comparison. | README line 29 says Enhancor is "Current the lowest price in the market; with unrestricted use." Several other providers resell Seedance 2.0 video edit (see §4). | If T&S approves a dated comparison, add it as a proof point with the date attached. |
| A8 | **The waitlist target and spend cap stay TBD.** This plan sets no signup target. | `priorities.md` leaves both blank. Inventing a number would break the "never invent a metric" rule. | Once the founder sets a target, Growth can back-solve the traffic needed per channel. |

**Gaps in `.agents/product-marketing.md` this plan works around (not invented):** primary audience, pricing, alternatives users have today, customer language, proof points, what the waitlist offers, and the nature of the Enhancor relationship.

---

## 1. Readiness gate (launch skill: Simple, Lovable, Complete)

| Check | Status | Evidence | Action before public push |
|-------|--------|----------|---------------------------|
| Simple: does one job | Pass | "Your scene. New characters." It replaces people while keeping background, camera, timing and audio. | None |
| Lovable: users would choose it | Unknown | No external users yet (A5). Two example clips exist, with consent unrecorded. | Get 3-5 friendly users through one full draft in December (Phase 1/2 internal and alpha) |
| Complete: no glaring stubs | Partial | Clean install tested on macOS ARM64 only. Linux and WSL2 have not been live-tested (README "Tested release"). Mesh modes are experimental and limited to a single centered speaker. | Bet 3 must pass on Linux and WSL2 **before Show HN**. A failed one-paste setup in front of HN is the biggest launch risk. |
| Public demo media cleared | Blocked | `examples/` has no consent record (weekly brief, T&S brief) | No video is used publicly until T&S marks it CLEAR |
| Claims cleared | Blocked | The "Lowest price" README line, the "no GPU needed" capability claim, and the Enhancor partner mention | T&S review (see §8) |

**Verdict:** The product is close to SLC for its chosen scope. Distribution is blocked by three gates: the consent clearance, Linux/WSL2 setup success, and claim review. December is for clearing them. This is not stealth mode: each gate has an owner and a date.

---

## 2. Audience hypotheses (ranked)

These are hypotheses, not research. Each has a cheap test built into the launch sequence.

### Segment 1 (primary): agent-native developers and AI tinkerers
- **Who:** Developers who already work in Claude Code, Codex, Cursor and similar tools, and who try open-source AI projects from GitHub, HN and X. Some build on video APIs.
- **Job to be done:** "Show me a real, end-to-end AI video pipeline I can run and modify today, set up by my agent, without renting a GPU."
- **Why first:** The repo is built for them: MIT license, one-paste agent setup, AGENTS.md and a skill file, a CLI with resume, and an honest validation doc. They tolerate API keys and a terminal. GitHub stars from this group build the credibility that Segment 2 looks for.
- **Pull:** Agent-first setup is unusual and demo-able. The pipeline (depth, SAM 3, Seedance, audio restore) is interesting to read.
- **Anxiety:** "Is it just a wrapper with an affiliate link?" "Will setup break on Linux?" "How much will a run cost me?"
- **Test:** Show HN and the X thread. Signals are stars, setup issues filed, and README-to-tein.ai clicks.

### Segment 2: AI video creators and short-form editors
- **Who:** People who post AI-altered short video and follow r/aivideo, AI video X accounts and ComfyUI workflows. Many already use Viggle, Runway or Wan Animate workflows.
- **Job to be done:** "Recast a clip I shot with a different character, keep my motion and dialogue, and don't waste money on bad generations."
- **Why second:** This group has the strongest pull for a before/after demo, and it is where the waitlist will grow over time. But setup friction (terminal, two API keys, cloudflared) is real. Every public before/after clip also depends on T&S consent clearance (Bet 5) and Media Studio output (Bet 2).
- **Pull:** Draft before HD, so you approve before paying for 1080p. The full original audio is restored. Background and camera motion are kept.
- **Anxiety:** Setup difficulty, cost per clip (Growth's unit-economics work is pending), and output quality against Runway and Viggle.
- **Test:** Reddit posts and short-form reels in weeks 2-3. Signals are saves and shares, waitlist signups by UTM, and "how do I install" questions.

### Segment 3 (later): indie filmmakers and small studios (previs and recasting)
- **Who:** Small teams who want to trial a recast or a character concept on real footage before a reshoot or a VFX spend.
- **Job to be done:** "Prototype a recast cheaply on footage we already have."
- **Why third:** It is a strong fit for the "prototype video ideas cheaply" job. But this group buys on trust and polish, and it overlaps with Autodesk Flow Studio's pitch. It is reached through borrowed channels (newsletters, YouTube creators), which needs outreach the brief does not allow.
- **Test:** Not in this launch. Revisit after the showcase library (Bet 2) has 10 cleared clips.

### Anti-persona (state publicly)
Anyone who wants to swap in public figures, minors, or people who have not consented, or who wants to make deceptive impersonations. The guardrails in `.agents/product-marketing.md` are part of the positioning, not fine print.

---

## 3. Positioning

### Category
**Open-source video character replacement workflow** (shelf: "AI character replacement / video-to-video", subcategory "open-source, agent-operated").

### Positioning statement (internal)
> For AI video creators and developers who want to recast the people in footage they already have, **Genjustsu** is an open-source, agent-operated workflow that replaces the people in a clip and keeps the original background, camera motion, timing and full original soundtrack. Closed apps run your footage through their own pipeline and pricing. Open models like Wan 2.2 Animate expect you to run and tune them on your own GPU. Genjustsu runs as a local UI with hosted models: your coding agent sets it up, you review the full-clip mask and a draft before paying for 1080p, and every export restores the original audio.

### Message pillars (each needs proof; the T&S status is shown)

| Pillar | Claim (draft wording) | Proof source | T&S needed? |
|--------|-----------------------|--------------|-------------|
| Keep your scene | Background, camera motion, timing and the **entire original audio** are preserved | README "What happens" steps 5-9; audio verified byte-for-byte in a macOS test (README "Tested release") | Yes (capability claim) |
| Pay only for what you approve | Mandatory full-clip mask review, then a draft, then an explicitly approved 1080p | README steps 5, 7, 9; AGENTS.md | Yes (light; it describes the product) |
| Your agent sets it up | One paste into a coding agent installs and launches it; no GPU for the default hosted setup | README "Easiest setup"; tested on macOS only | Yes, and limited to "tested on macOS" until Bet 3 passes |
| Open and local-first | MIT code; the UI and media stay on localhost except for provider uploads | README, LICENSE | Yes. Must also disclose that uploads go to public temp hosts (Tmpfiles, and Catbox, which is persistent) |
| Consent-first | Consent from everyone shown, labelled AI media, no public figures or minors | `.agents/product-marketing.md` guardrails; T&S policy (in draft) | Yes. Do not reference the policy until it is published |

### Words to use / avoid
- **Use:** recast, replace, keep your scene, draft first, original audio, open source, local UI, bring your own keys, consented footage.
- **Avoid until cleared:** cheapest, lowest price, unrestricted, deepfake (it frames the product badly and invites misuse), "any video" (mesh modes are limited to one centered speaker), "works everywhere" (macOS-tested only), "no GPU ever" (true for the default hosted setup only).
- **Be upfront about:** it orchestrates **hosted, paid models** (Replicate, Enhancor). It does not run model weights locally. HN will notice within minutes, so say it first.

---

## 4. Competitive alternatives (with sources)

Research date: 2026-11-28. These are vendor claims unless marked otherwise. Per the competitors skill's evidence rules: "not found" means not observed, not absent. Pricing was deliberately left out (Growth owns the cost comparison).

| Alternative | Type | What it does (per source) | Where Genjustsu differs (fair framing) | Where they are stronger (be honest) |
|-------------|------|---------------------------|------------------------------------------|----------------------------------|
| **Wan 2.2 Animate** (Alibaba Tongyi) | Open weights (Apache 2.0), 14B | Has a "replacement" mode that swaps the character in a video for a reference image, with a relighting LoRA; runs locally on GPU or via ComfyUI and Replicate. [HF model card](https://huggingface.co/wan-ai/wan2.2-animate-14b), [paper](https://arxiv.org/html/2509.14055v1), [ComfyUI tutorial](https://docs.comfy.org/tutorials/video/wan/wan2-2-animate), [Replicate](https://replicate.com/wan-video/wan-2.2-animate-animation) | Closest open alternative. Genjustsu is a full workflow around a model: agent setup, mask review gate, draft-to-HD gating and original-audio restore. It needs no local GPU in default mode. | Fully open weights that can run offline. A large ComfyUI community. No dependence on a single paid provider. |
| **Runway Aleph / Aleph 2.0** | Closed, hosted | Prompt- or reference-driven edits to existing video, including swapping subjects; Aleph 2.0 handles clips up to 30s and multi-shot edits. [Runway product page](https://runwayml.com/product/aleph-2), [prompting guide](https://help.runwayml.com/hc/en-us/articles/52150503729171-Aleph-2-0-Prompting-Guide), [Replicate](https://replicate.com/runwayml/aleph-2/readme) | Open source, local UI, inspectable pipeline, explicit draft gate, source audio restored | Polished UI, no setup, broad editing beyond character replacement |
| **Runway Act-Two** | Closed, hosted | Transfers a driving performance onto a character reference (image or video); Standard plan or higher; single character per input. [Runway help](https://help.runwayml.com/hc/en-us/articles/42311337895827), [multi-character note](https://help.runwayml.com/hc/en-us/articles/41748090660499-Creating-Multi-Character-Dialogues-with-Act-Two) | Genjustsu keeps the original scene and background. Act-Two drives a new character render from a performance. | Mature performance capture with no setup |
| **Viggle (Mix / Multi)** | Closed app plus API | "Mix" replaces a character in a video using a character image; "Multi" swaps several characters. [TechRadar explainer](https://www.techradar.com/computing/artificial-intelligence/what-is-viggle-everything-you-need-to-know-about-the-ai-animation-tool-and-meme-generator), [Viggle blog](https://viggle.ai/blog/viggle-animate-character-replacement-from-a-repainted-frame) | Open source, review gates, original audio, background preserved | Consumer-friendly, mobile app, meme community, multi-character |
| **Luma Modify Video (Ray2 and successors)** | Closed, hosted plus API | Restyles footage and keeps motion and performance; strength levels; ~10s upload limit per docs. [Luma announcement](https://lumalabs.ai/news/introducing-modify-video), [docs](https://docs.lumalabs.ai/docs/modify-video) | Genjustsu targets identity replacement with a mask gate rather than whole-scene restyling | Strong restyle range, an API, newer Ray3 versions with character reference |
| **Autodesk Flow Studio** (formerly Wonder Studio) | Closed, browser, freemium | Replaces an actor with a **CG character**, with lighting, mocap, camera track and clean plates for Maya, Blender and Unreal. [Autodesk product page](https://www.autodesk.com/products/flow-studio), [TechRadar hands-on](https://www.techradar.com/pro/software-services/5-ways-autodesk-flow-studio-improves-on-traditional-vfx-workflows) | Genjustsu replaces with generated characters from image or video references. It does not produce 3D or CG assets. | A professional VFX pipeline with 3D exports; much better for Segment 3 |
| **FaceFusion** | Open source, local | Face swap and enhancement for photos and video, run locally. [Ecosyste.ms listing](https://awesome.ecosyste.ms/projects/github.com%2Ffacefusion%2Ffacefusion), [SourceForge mirror](https://sourceforge.net/projects/facefusion.mirror/) | Genjustsu replaces the whole identity, including hair, through generation, not only the face | Free to run, offline, an established community |
| **Seedance 2.0 video edit via other API resellers** (WaveSpeedAI, Picsart, and others) | Hosted API | Seedance 2.0 video edit with reference images for subject swaps. [WaveSpeedAI docs](https://wavespeed.ai/docs/docs-api/bytedance/seedance-2.0/video-edit), [Picsart API](https://picsart.com/api-platform/models/seedance-2.0-video-edit) | Genjustsu adds the preparation (depth, SAM 3 or mesh), the review gates and the audio restore around the model call | Same underlying model family; possibly lower prices. **This is why "cheapest" needs a dated comparison (A7).** |
| **Manual VFX / rotoscoping, or reshooting** | Status quo | n/a | Hours instead of days, and no reshoot | Full creative control and broadcast quality |

**Implications for messaging**
1. Wan 2.2 Animate is the comparison HN and r/StableDiffusion will raise first. Prepare a short honest answer: "Wan Animate is a great open model if you have the GPU and want to tune it. Genjustsu is a workflow your agent runs end to end on hosted models, with review gates and audio restore. You could add Wan as a backend." Product & Engineering should confirm whether that last sentence is true before anyone uses it.
2. Do not publish comparison or "vs" pages during this launch. Revisit after launch with dated data (competitors skill).
3. Do not claim to be the only open-source option. It is not.

---

## 5. Channel plan (ORB)

All CTAs lead to **owned** channels: the tein.ai waitlist first, GitHub stars and watches second.

| Channel | ORB | Role | Segment | Format | Gate before use |
|---------|-----|------|---------|--------|-----------------|
| **tein.ai waitlist** | Owned | Conversion endpoint | All | Waitlist page with UTM capture | Confirm what joining gives (A2); Growth confirms UTMs are captured |
| **GitHub repo and README** | Owned | Credibility plus a click-out to tein.ai | 1, 2 | README refresh, release v1.0, topics, social preview image | T&S on README claims (line 29 especially); cleared preview GIFs only |
| **Hacker News (Show HN)** | Rented | Developer reach, stars | 1 | Plain "Show HN" post plus a founder first comment | Linux/WSL2 setup passing (Bet 3); Enhancor disclosure (A4) |
| **Product Hunt** | Rented | Early-adopter reach, a credibility badge | 1, 2 | Listing, gallery, ~60s demo video, maker comment | T&S-cleared demo video; Media Studio assets |
| **Reddit** | Rented | Community proof, Segment 2 test | 1, 2 | Value-first posts that follow each sub's rules (self-promo ratio, flair) | Cleared clips; read each sub's rules first |
| **X** | Rented | Founder narrative, developer and creator reach | 1, 2 | Build thread, demo clips, replies | Cleared clips; no em dashes or AI tells (social skill) |
| **Short-form video** (TikTok, Reels, Shorts) | Rented | Segment 2 reach, showcase | 2 | 15-30s before/after with AI label | T&S consent plus per-platform synthetic-media labels (T&S policy); Media Studio |
| **Borrowed** (newsletters, YouTubers, ComfyUI/agent communities) | Borrowed | Later amplification | 2, 3 | Pitches | **Not in this launch.** The brief forbids outreach. List only. |

### 5.1 GitHub and README (owned, week 0)
- Add a short "What this is / what it is not" block above setup: local UI plus hosted paid models; bring your own Enhancor and Replicate keys; tested on macOS (add Linux and WSL2 after Bet 3).
- Add "Ethical use" near the top that links to the T&S consent policy once published.
- Remove or reword the line-29 price claim, pending T&S.
- Add an "Estimated cost per draft / per 1080p" line **only once** Growth's `unit-economics.md` is sourced and dated.
- Add repo topics (for example `video-to-video`, `character-replacement`, `ai-video`, `coding-agent`, `seedance`, `sam3`), a social preview image (Media Studio), and a tagged v1.0 release with notes.
- Add a UTM to the tein.ai links: `?utm_source=github&utm_medium=readme&utm_campaign=launch-2027-01` (Growth to confirm the scheme).

### 5.2 Hacker News: Show HN (rented)
- **Draft title:** `Show HN: Genjustsu – open-source workflow to recast people in video, set up by your coding agent`
- **First comment (founder, draft outline):** what it does in two sentences; the honest architecture (local FastAPI UI, hosted Demucs, depth, SAM 3 on Replicate, Seedance via Enhancor); why the review gates exist (paid generations are not retried automatically); what is tested (macOS, and Linux and WSL2 if passed) and what is not (Catbox route, mesh modes experimental); the Enhancor relationship disclosure (A4); consent rules; and a request for feedback on setup.
- **Timing:** a weekday morning US Eastern. One submission only, no vote solicitation (HN rules).
- **Do not** link the waitlist as the main URL. Link the GitHub repo. The waitlist lives in the README.

### 5.3 Product Hunt (rented)
- **Draft tagline:** "Your scene. New characters. Open-source video recasting."
- **Draft description:** "Genjustsu replaces the people in your clip and keeps the original background, camera motion, timing and full audio. Your coding agent installs it locally. Review the mask and a draft before paying for 1080p. MIT licensed, bring your own API keys."
- **Gallery:** the cleared before/after, a workflow walkthrough, an agent-setup screen recording, and a mask review screen (Media Studio).
- **Launch day:** the founder replies to every comment. Direct people to the GitHub repo and the waitlist. Ask the existing network to visit, not to upvote on command (PH guidelines).
- Schedule PH **after** HN, so HN feedback can fix the listing.

### 5.4 Reddit (rented)
Candidate subs (rules unchecked; verify the self-promotion policy of each before posting): r/aivideo, r/StableDiffusion, r/comfyui, r/ClaudeAI or r/ChatGPTCoding (agent-setup angle), r/opensource, r/SideProject. **Skip** r/VideoEditing and r/Filmmakers for now (strict, Segment 3).
- Post angle per sub: r/aivideo gets the cleared before/after plus the "draft before HD" process. r/StableDiffusion and r/comfyui get the pipeline write-up (depth, SAM 3 mask, Seedance) and how it compares to Wan Animate. The agent subs get "my coding agent installs and runs a full video pipeline".
- One sub per day, founder account, answer every comment, label AI media.

### 5.5 X (rented)
- A founder build thread on HN day. Demo clips through week 2-3. Replies in AI video and agent-tooling conversations (listening via the social skill's listening reference).
- **Draft thread opener (DRAFT - not approved for publishing):**
  > I open-sourced the workflow I use to recast people in video. You upload a clip and a character reference, review the full mask, approve a draft, and only then pay for 1080p. The original soundtrack is restored in every export. Your coding agent installs it in one paste. MIT. [repo link]
  >
  > [cleared before/after clip, labelled AI-altered]
- Following posts: how the mask gate works (screen recording); why the audio is restored rather than generated; the honest stack and costs (once Growth has numbers); consent rules; and a link to the waitlist for what TEIN ships next.

### 5.6 Short-form video (rented, Segment 2)
- 15-30s vertical. Hook in the first second, captions on, AI label on screen plus each platform's AI-content toggle (per the T&S policy).
- Formats: (a) before/after split screen; (b) "watch me approve a mask" process clip; (c) "my coding agent set this up" 20s screen capture. Format (c) needs no human likeness and is the safest first reel.
- Cadence is tied to Bet 2 (3 reels per week) **only after** T&S clearance.

---

## 6. Three-week sequence

**Pre-launch (2026-12-01 to 2027-01-04): clear the gates**
| Work | Owner | Depends on |
|------|-------|-----------|
| Consent policy plus `examples/` verdicts | Trust & Safety | Due 2026-12-04 |
| Claims review (README line 29, "no GPU", pillars in §3, Enhancor mention) | Trust & Safety | This plan |
| One-paste setup passes on Linux and WSL2 | Product & Engineering | Bet 3 |
| Metrics plan, UTMs, cost per draft | Growth & Analytics | Due 2026-12-04 |
| Consented footage shoot plus first 3 before/afters | Media Studio | T&S consent template |
| README refresh, release notes, PH and HN drafts | Marketing | T&S claims review |
| 3-5 friendly users run one full draft (internal and alpha phase) | Founder plus Marketing | Setup passing |
| Confirm A1-A8 | Founder | This plan |

**Go/no-go (2027-01-04):** all three gates in §1 green. If the consent gate is not green, run the **no-face variant**: launch with the agent-setup screen recording and mask-review UI clips only, and defer before/after content to week 3.

**Week 1 (2027-01-05 to 01-11): owned foundation plus soft open (developer-first)**
- Mon: Publish the README refresh plus the v1.0 GitHub release. Announce to the existing waitlist if one exists (email draft via the `emails` skill, separate brief).
- Tue-Thu: X build thread #1 (agent setup). First Reddit post in the agent subs. Fix any setup issues within 24h.
- Fri: Review issues and feedback. Patch the README and troubleshooting.
- **Exit signal:** at least some setup reports from strangers (successful or failed) and no unresolved install blockers. No numeric target, per A8.

**Week 2 (2027-01-12 to 01-18): Show HN plus the community push**
- Tue or Wed: **Show HN.** The founder staffs comments for about 8 hours. X thread #2 the same day.
- Thu-Fri: Reddit r/StableDiffusion or r/comfyui (pipeline write-up), then r/aivideo (cleared before/after). First short-form reel (format c, no likeness).
- Throughout: log every question and objection into a "customer language" doc. This feeds `.agents/product-marketing.md` through the product-marketing skill's Learnings section.

**Week 3 (2027-01-19 to 01-25): Product Hunt plus showcase**
- Mon: Finalize the PH listing using HN feedback.
- Tue: **Product Hunt launch** (12:01am PT start). The founder handles all-day replies. X and Reddit (r/SideProject, r/opensource) point to PH.
- Wed-Fri: 2-3 cleared before/after reels (Bet 2). A post-launch "what we learned" X thread. A follow-up note to new waitlist signups.
- **Retro (2027-01-26):** Growth scorecard plus Marketing retro. Decide the next launch moment (for example, Linux/WSL2 support, multi-person mesh, or a new workflow).

---

## 7. Asset list and dependencies

| # | Asset | Used in | Owner | Media Studio | Trust & Safety | Status |
|---|-------|---------|-------|--------------|----------------|--------|
| 1 | README refresh ("what it is / isn't", ethical use, UTMs, cost line) | GitHub | Marketing | n/a | Claims review | To draft |
| 2 | v1.0 release notes | GitHub, HN | Marketing plus P&E | n/a | Claims review | To draft |
| 3 | GitHub social preview image (1280x640) | GitHub, link unfurls | Media Studio | Brief needed | Brand only | To brief |
| 4 | Hero before/after clip (15-30s, 16:9 and 9:16, AI label) | PH, X, Reddit, reels | Media Studio | **Yes:** consented source plus consented replacement identity | **Yes:** consent record plus label | Blocked on consent |
| 5 | Agent-setup screen recording (60-90s, no faces) | HN comment, X, PH, reel format (c) | Media Studio | Yes | Light (check no keys or PII on screen) | To brief; **safest first asset** |
| 6 | Mask-review and draft-approval UI clip (20-30s) | X, PH gallery, Reddit | Media Studio | Yes | Yes if a face is visible | To brief |
| 7 | PH demo video (~60s) | Product Hunt | Media Studio | Yes | Yes | To brief |
| 8 | PH gallery images (4-5) plus thumbnail (240x240) | Product Hunt | Media Studio | Yes | Yes | To brief |
| 9 | Show HN title plus founder first comment | HN | Marketing | n/a | Enhancor disclosure, claims | Outline in §5.2 |
| 10 | PH tagline, description, maker comment | Product Hunt | Marketing | n/a | Claims | Draft in §5.3 |
| 11 | X threads (3) plus single posts | X | Marketing | Clips from 4-6 | Claims plus labels | Opener in §5.5 |
| 12 | Reddit posts (4-5, per-sub variants) | Reddit | Marketing | Clips | Claims plus labels | To draft after the rules check |
| 13 | Reels (3 in week 2-3) | TikTok, Reels, Shorts | Media Studio | Yes | **Yes, per clip** | Blocked on consent, except format (c) |
| 14 | Objection and FAQ sheet (wrapper? cost? GPU? Wan? consent? Linux?) | All launch-day replies | Marketing | n/a | Yes | To draft |
| 15 | Waitlist announcement and nurture emails | Owned | Marketing (`emails` skill) | n/a | Claims | Separate brief |
| 16 | Existing `examples/` GIFs in README | GitHub | n/a | Possible re-cut | **T&S verdict required; remove if BLOCKED** | Awaiting T&S |

---

## 8. Hand-offs

### To Media Studio (creative brief summary; full brief on approval)
- **Goal:** show "your scene, new characters" in under 3 seconds, and show the review gates in under 30.
- **Needed (priority order):** #5 agent-setup screen recording (no faces); #6 mask-review UI clip; #3 social preview image; #4 hero before/after (consented people only, on both source and replacement); #7 PH demo video; #8 PH gallery; #13 three reels.
- **Specs:** 16:9 and 9:16 cuts, captions burned in, an on-screen "AI-altered" label on any generated clip, original audio (that is the product), and no API keys, URLs or job IDs visible.
- **Constraint:** nothing with a human likeness enters production for public use until T&S provides the consent template and clears the people involved.

### To Trust & Safety (review requests)
1. **Price claims:** README line 29 ("Current the lowest price in the market; with unrestricted use") and the TEIN tagline "The cheapest APIs". Recommend removing from launch surfaces unless a dated comparison exists. Seedance 2.0 video edit is also sold by WaveSpeedAI and Picsart (sources in §4).
2. **Capability claims:** "no GPU needed" (default hosted setup only); "entire original audio restored" (verified on macOS); "one paste installs it" (macOS-tested only); "media stays on localhost except provider uploads" (also uploads to public temp hosts, and Catbox is persistent).
3. **Partner claim:** naming Enhancor, linking "Get the Seedance API", and any financial relationship disclosure wording (A4).
4. **Media:** verdicts on all `examples/` files; per-platform synthetic-media labelling for X, TikTok, Instagram and YouTube; consent records for every clip in §7.
5. **Competitor mentions:** confirm the fair-comparison wording in §4 before any of it appears publicly (only in HN or Reddit replies; no comparison pages).

### To Growth & Analytics
See §9. Also needed: a UTM scheme, confirmation that the tein.ai waitlist captures UTMs and referrer, and GitHub traffic access (repo admin).

---

## 9. Metrics Growth should track

North star (from `priorities.md`): **active workflow users** (completed at least one draft in the last 30 days). Growth defines how to measure it privately (Growth brief). Launch metrics below ladder up to it. **No targets are set** (A8). Report baseline, launch week and launch +2 weeks.

| Stage (AARRR) | Metric | Source | Notes |
|---------------|--------|--------|-------|
| Acquisition | GitHub unique visitors, views, top referrers | GitHub Traffic API (needs admin; 14-day window, so export daily during launch) | Baseline 2026-11-28: 0 stars, 0 forks |
| Acquisition | Stars, forks, watchers per day | GitHub API | Shows which channel moved the repo |
| Acquisition | HN: rank peak, points, comments | HN item page (manual) | Qualitative: top objections |
| Acquisition | PH: daily rank, upvotes, comments | PH listing (manual) | |
| Acquisition | Reddit and X: views, saves and shares, link clicks per post | Native analytics | Comments are worth more than likes |
| Acquisition | Short-form: views, average watch time, shares | Native analytics | Only once reels ship |
| Activation (waitlist) | **tein.ai waitlist signups by `utm_source`** | Waitlist export | **Primary Bet 1 metric** |
| Activation (waitlist) | README to tein.ai click-through | UTM'd links / tein.ai analytics | Tests whether the README CTA works |
| Activation (product) | Git clones / ZIP downloads | GitHub Traffic API | Proxy for install intent |
| Activation (product) | Setup success vs. failure reports, by OS | Issues labelled `setup`, plus an opt-in survey | Feeds Bet 3 |
| Activation (product) | First drafts completed | Opt-in only (Growth to propose a privacy-safe method) | Cannot be seen directly in a local-first tool |
| Revenue proxy | Enhancor signups attributable to the README link | Enhancor referral data, **if available** (A4) | Do not assume it exists |
| Quality | Cost per draft and per approved 1080p | Growth `unit-economics.md` | Needed before any cost claim |
| Trust | Misuse reports, takedown requests, consent questions | Issues, email | T&S owns response |

**Reading the results after the retro (decision rules, not targets)**
- High stars but low waitlist click-through: the README CTA or the waitlist offer is unclear (A2). Fix copy before the next push.
- High setup failure reports: pause promotion and fix Bet 3 first.
- Reddit or short-form drive more waitlist signups than HN: Segment 2 is the stronger segment. Re-rank §2 and shift effort to the showcase library.

---

## 10. Risks

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| Setup breaks on Linux or WSL2 in front of HN | Medium-high (untested) | Bet 3 gate; macOS-only wording until it passes |
| "Wrapper plus affiliate" backlash | High on HN | Say it first: hosted models, BYO keys, disclose Enhancor (A4) |
| Deepfake or misuse framing | High | Consent-first messaging, anti-persona stated, T&S policy linked, no public figures in any demo |
| Using uncleared example clips | Present today | Hold all likeness media until T&S verdicts; no-face variant ready |
| Price claim challenged with a cheaper Seedance reseller | High if claimed | Do not claim (A7) |
| Holiday timing | Low after the A3 shift | Launch in January |
| Founder unavailable on launch days | Unknown | A6; reschedule rather than run unstaffed |

---

## 11. Sources (accessed 2026-11-28)

- Wan 2.2 Animate: https://huggingface.co/wan-ai/wan2.2-animate-14b, https://arxiv.org/html/2509.14055v1, https://docs.comfy.org/tutorials/video/wan/wan2-2-animate, https://replicate.com/wan-video/wan-2.2-animate-animation, https://www.alibabacloud.com/blog/alibaba-unveils-ai-model-for-character-animation-and-replacement_602554
- Runway Aleph 2.0: https://runwayml.com/product/aleph-2, https://help.runwayml.com/hc/en-us/articles/52150503729171-Aleph-2-0-Prompting-Guide, https://replicate.com/runwayml/aleph-2/readme, https://petapixel.com/2025/07/29/runways-new-model-can-transform-existing-video-footage-using-just-a-prompt
- Runway Act-Two: https://help.runwayml.com/hc/en-us/articles/42311337895827, https://help.runwayml.com/hc/en-us/articles/41748090660499-Creating-Multi-Character-Dialogues-with-Act-Two
- Viggle: https://www.techradar.com/computing/artificial-intelligence/what-is-viggle-everything-you-need-to-know-about-the-ai-animation-tool-and-meme-generator, https://viggle.ai/blog/viggle-animate-character-replacement-from-a-repainted-frame
- Luma Modify Video: https://lumalabs.ai/news/introducing-modify-video, https://docs.lumalabs.ai/docs/modify-video
- Autodesk Flow Studio: https://www.autodesk.com/products/flow-studio, https://www.techradar.com/pro/software-services/5-ways-autodesk-flow-studio-improves-on-traditional-vfx-workflows
- FaceFusion: https://awesome.ecosyste.ms/projects/github.com%2Ffacefusion%2Ffacefusion, https://sourceforge.net/projects/facefusion.mirror/
- Seedance 2.0 video edit resellers: https://wavespeed.ai/docs/docs-api/bytedance/seedance-2.0/video-edit, https://picsart.com/api-platform/models/seedance-2.0-video-edit

Note: several search results came from competitor marketing blogs (for example Magic Hour, CapCut Dreamina), and some were dated 2027. They were not used as sources.

---

**DRAFT - not approved for publishing**
