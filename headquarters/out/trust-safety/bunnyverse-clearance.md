# T&S clearance: BUNNYGANG / Bunnyverse launch (Higgsfield, AI voice, trademark, handles)

Prepared by: Trust & Safety Officer, TEIN. Requested by the founder through the Chief of Staff, 2026-11-28.
Asset under review: `/home/user/Genjustsu-Open-Source-Workflow/headquarters/out/media/bunnyverse-trailer-60s.md` (DRAFT, nothing generated or published yet).

> **I am not a lawyer, and this is not legal advice.** Section 3 is a preliminary knockout search, not a clearance opinion. A trademark attorney has to review the name before anyone files, buys handles or merch, or publishes under it.

## Method and limits (read first)

- **I could not open any page directly.** WebFetch failed with DNS "ENOTFOUND" for `higgsfield.ai`, `elevenlabs.io`, `tmsearch.uspto.gov` and `www.youtube.com`. The sandbox told me to stop trying more hosts after repeated failures, so I did **not** try TikTok, Instagram, WIPO Branddb, EUIPO eSearch or UK IPO directly. To fetch them, those domains have to be allowed in the session's network settings.
- **Every finding below comes from search-engine results** (titles, URLs and snippets), not from reading the pages myself. Each source is listed with its URL and "accessed 2026-11-28 via search results". **Re-read every legal term on the live page before relying on it.**
- None of the trademark data came from the USPTO (TSDR) itself. It comes from the aggregators Justia and Markinton.

## Summary verdicts

| # | Item | Verdict |
|---|---|---|
| 1 | Higgsfield commercial use (character, teaser, logo lettering, audio) | **COULD NOT VERIFY.** Paid plans appear to allow commercial use. The Free plan is disputed and watermarked. The founder's plan is unknown. |
| 2 | AI voice tool commercial terms | **CLEAR WITH CONDITIONS.** ElevenLabs Creator (paid, active), verified 2026-11-29. ElevenLabs paid: commercial OK. ElevenLabs free: no. PlayHT: reportedly shut down, do not use. |
| 3a | "BUNNY GANG" / "BUNNYGANG" trademark | **CONFLICT FOUND.** Live US registration in classes 9, 25 and 41, and the owner has enforced the name before. |
| 3b | "BUNNYVERSE" / "BUNNY VERSE" trademark | **CONFLICT FOUND (unregistered prior uses).** No registration surfaced, but an apparel brand and a game/NFT project already use the name. |
| 4 | Social handles (6) | **COULD NOT VERIFY** (all six) |

**Overall T&S position:**
- **Generation under gate 2: CLEAR WITH CHANGES.** Generation can start once the founder confirms a paid Higgsfield plan (see 1.4).
- **Publishing under the name "BUNNYGANG": BLOCKED** until a trademark attorney has reviewed the conflict in 3a.
- Until then, do not fill in `[HANDLE/LINK]` with a "bunnygang" handle, order merch, or file an application.

---

## 1. Higgsfield commercial use

### 1.1 Findings

| Topic | Finding | Source |
|---|---|---|
| Ownership | The help center says Higgsfield claims no ownership of outputs and doesn't restrict commercial use (ads, social, brand campaigns, products). It sells no separate commercial licence. | [H1], [H2] |
| Commercial use, by plan | **Conflict.** The help center ties commercial rights to the Terms for all users, not to a plan. But the pricing table, as reported by third parties, marks "Commercial use" as **not included on Free**. Third-party guides say **Starter, Plus, Ultra and business plans include commercial use.** Krea's advice is to ask Higgsfield support which document governs before using free-tier output commercially. | [H1], [H3], [H4], [H5] |
| Watermark | Free generations carry a **visible Higgsfield watermark**. Paid plans export without one. Upgrading does **not** clean old files; you have to regenerate them. | [H5], [H6] |
| Plan names and prices | Free, Starter, Plus and Ultra, plus Team and Scale business plans. Prices conflict between sources (for example $15/$49/$129 versus $19/$47/$99). Check `higgsfield.ai/pricing`. | [H3], [H4] |
| Licence back to Higgsfield / training | The Terms were revised around 2026-07-26 after a public backlash (existing users from 2026-08-27; one search summary also cites a page dated 2026-10-23). The content licence is reportedly narrowed to running the service, and promotional use needs consent or public sharing. **Training on user inputs and outputs reportedly remains.** The only consumer opt-out is deleting content or the account; enterprise agreements exclude training. | [H7], [H8], [H9], [H10] |
| Indemnity | IP indemnity is reportedly **Enterprise only**. | [H1] (search summary) |
| Likeness | Users are responsible for third-party copyright, trademark and likeness rights. You may not upload someone else's image without their permission. | [H11] |
| Prohibited content | Unlawful, defamatory and sexually explicit content is prohibited. This comes from a Higgsfield-hosted FAQ; I could not check it against the Terms text. | [H11] |
| Trademarks | I found no specific trademark clause beyond the general "respect third-party rights" language. | [H11] |
| Restricted assets | Higgsfield's Open Works License excludes certain assets and the character likenesses they embody. If the founder used any licensed preset, avatar or "character" asset from Higgsfield's library (rather than their own references), check that asset's licence. | [H12] |
| Audio | The help center says generated audio is covered by the same no-ownership, commercial-OK position. Voice cloning is allowed only for your own voice or with permission. Whether Higgsfield has a standalone music generator is disputed between sources. | [H1], [H13], [H14] |

### 1.2 Which plans allow commercial use (plain answer)

- **Starter, Plus, Ultra, Team/Scale (paid): yes,** according to every source found, with no watermark.
- **Free: treat as NO.** The help center language suggests otherwise, but the pricing table excludes commercial use and the outputs are watermarked. Don't publish free-tier output commercially unless Higgsfield support confirms in writing.
- **What matters is the plan at the time each asset was generated.** If the teaser, the Rook character images, the logo lettering or the audio were made on Free, regenerate them on a paid plan before commercial use. That also removes the watermark.

### 1.3 Where the founder checks their plan (2 minutes)

These steps follow the usual Higgsfield layout; menu names may differ slightly.
1. Log in at higgsfield.ai, click the profile/avatar icon, and open **Settings / Subscription** (or **Billing / Manage plan**). Screenshot the plan name, renewal date and "commercial use" line.
2. Open `higgsfield.ai/pricing` and screenshot the commercial-use row for that plan.
3. Open your **generation history**. For the teaser, the Rook character, the logo lettering and the audio, note the creation dates and check that they fall inside a paid billing period (compare with **Billing history / invoices**). Look at the exports themselves for a watermark.
4. Save the current Terms of Use (`higgsfield.ai/terms`) as a PDF with today's date, and put everything in the project folder. Gate 2 and gate 8 need this evidence.

### 1.4 Conditions for generation (gate 2)

- Paid plan confirmed with the evidence above. Any free-tier legacy asset is regenerated on the paid plan.
- **Logo as a trademark.** Higgsfield's terms allow commercial use. But according to the US Copyright Office (Part 2 report, 29 Jan 2025), prompts alone don't make you the author of AI output, so purely AI-generated lettering is probably **not protectable by copyright** [C1]. Trademark rights come from use in commerce, not from copyright, but a competitor could copy an unprotected design. **Recommendation:** have a human designer redraw or substantially modify the final BUNNYGANG (or replacement) wordmark, and keep the working files. *Needs counsel* if the logo will be registered.
- **Training exposure.** Unreleased brand assets uploaded to Higgsfield may be used for model training under the current terms [H7][H9]. If that matters, ask about an enterprise agreement or keep sensitive material off the platform.

**Verdict 1: COULD NOT VERIFY** (plan unknown; terms read only through search snippets). Becomes **CLEAR** once a paid plan is evidenced as above.

---

## 2. AI voice tool

| Tool / plan | Commercial use | Attribution | Voice library / cloning | Source |
|---|---|---|---|---|
| **ElevenLabs Free** (or not signed in) | **No.** No commercial licence. | Required if published: put "elevenlabs.io" or "11.ai" in the title | — | [E1], [E2] |
| **ElevenLabs paid** (Starter and up) | **Yes,** commercial licence included, **except outputs from Beta Services** | Not required | See next row | [E1] |
| **ElevenLabs Voice Library** (community voices) | A secondary ElevenLabs guide says library voices come with a commercial-use licence. Check the Voice Library Addendum (last updated 6 Mar 2026). | — | Only Professional Voice Clones can be shared. **Sharers can remove a voice with a notice period**, so a chosen library voice can disappear mid-series. Cloning without consent leads to bans. | [E3], [E4] |
| **ElevenLabs Voice Design** (voice made from a text description) | Paid-plan commercial licence applies | — | Voice Design voices aren't shareable; they're your own. **Best fit for this script**, which already requires describe-only voices with no clones. | [E3], [E1] |
| **ElevenLabs Music** | Free plan prohibits commercial use of music outputs | — | — | [E5] |
| **PlayHT** | Third-party sources say it was acquired (reportedly by Meta, July 2025) and **shut down on 31 Dec 2025**. I found no official statement. The last terms found are dated 2023-06-01. **Do not use**, and don't rely on old PlayHT outputs without a saved licence. | — | — | [P1], [P2] |
| **Higgsfield audio / voice** (Speak, voiceover) | The help center says generated audio can be used commercially (same plan caveats as Section 1) | Free-plan watermarks may apply | Clone only your own voice or with the person's permission | [H1], [H13], [H14] |

**Requirements (also gate 8):**
1. Use a **paid** plan, generate the voices with **Voice Design** (or Higgsfield's design-from-description), and don't use a library voice for recurring characters.
2. No cloning or "sounds like" any real actor, athlete or public figure. The script already says this; keep it.
3. Avoid beta models for final VO. Screenshot the plan, the terms and the voice ID, and put them in the project folder.

**Verdict 2: CLEAR WITH CONDITIONS.** Founder confirmed the tool is **ElevenLabs** (2026-11-29). Plan **verified 2026-11-29 via the connected ElevenLabs account: Creator tier (paid), status active**, 131,000 characters/month, 0 used, 0 of 30 voice slots used. Paid plan meets the commercial-use condition. Remaining conditions: voices made with Voice Design; no library or cloned voices; no beta models; voice IDs and terms saved.

---

## 3. Trademark: preliminary knockout search

**This is not a clearance opinion.** USPTO, EUIPO, WIPO and UK IPO were **not reachable** from this session. Results come from aggregators and need checking in official records.

### 3.1 Hits

| Mark | Owner | Status | Classes / goods | Filed / registered | Relevance | Source |
|---|---|---|---|---|---|---|
| **BUNNY GANG** (word), SN 90152461, **Reg. 6542666** | Nathen Maxwell (Encino, CA), bassist of Flogging Molly; band "The Bunny Gang" | **LIVE** (per Markinton, page updated 2026-01-05) | **9** (sound recordings and similar), **25** (clothing), **41** (entertainment) | Filed 2020-09-01; registered 2021-11-02 | **HIGH.** Same words; covers entertainment and apparel, which is exactly the planned brand's lane. The one-word spelling doesn't avoid this. | [T1], [T2] |
| BUNNY GANG, SN 85715341, Reg. 4476797 | Nathen Maxwell | **DEAD** (cancelled under Section 8, 2020-09-11) | Live musical performances (cl. 41) | Filed 2012-08-28; registered 2014-02-04 | Shows continuous use since at least 2012 | [T3], [T2] |
| Enforcement history | Maxwell's lawyers sent a **cease-and-desist** to a San Diego band called "Bunny Gang" in 2012 | — | — | 2012 | **The owner enforces this name.** | [T4], [T5] |
| "The BunnyGang" NFT project | Unknown | Unregistered; launched Jan 2022 (paid listing); a play-to-earn game was "planned"; current status unknown | NFTs / games (cl. 9, 41 area) | 2022 | Medium. Possible unregistered (common-law) prior use. | [T6] |
| "BUNNYGANG" (one word), separate filing | — | **None found** | — | — | — | [T1] |
| **BUNNYVERSE** (registration) | — | **None found** in search results | — | — | — | [T7] |
| "Bunnyverse" (Psycho Bunny) | Psycho Bunny Inc. (apparel) | Unregistered name for its NFT holder community (2023 blog) | Apparel/community (cl. 25/35/9 area) | 2023 | Medium. An established apparel brand uses the exact word. | [T8], [T9] |
| "BunnyVerse" (game developer) | Unknown | Unregistered; credited with **"The Search For Warren"**, an NFT tower-battle game with a "BNV" token | Games (cl. 9/28/41) | Unknown | Medium. **Note:** the trailer's placeholder city is "Warren City". Rename it if "Bunnyverse" ever goes public. | [T10] |
| BUNNY UNIVERSE, SN 97929553 | Not shown | Pending (not yet assigned to an examiner) | Printed matter about securities | Filed 2023-05-10 | Low (unrelated goods) | [T11] |
| EU / UK / WIPO | — | The search found no "Bunny Gang" or "Bunnyverse" entries in UK IPO journal results; **EUIPO and WIPO databases were not searched** | — | — | Unknown | [T12] |

### 3.2 Verdicts

- **BUNNY GANG / BUNNYGANG: CONFLICT FOUND.** A live US registration covers classes 9, 25 and 41 for the same words, and the owner has enforced the name before. In my non-lawyer view, launching an animated entertainment brand with apparel under "BUNNYGANG" in the US carries significant opposition and infringement risk. **Needs legal counsel: yes.**
- **BUNNYVERSE / BUNNY VERSE: CONFLICT FOUND (prior unregistered uses).** No registration surfaced. Use by an apparel brand and a game/NFT project creates risk, mainly in classes 25 and 9/41. It's internal-only for now, which is fine. **Needs counsel before any public use.**

### 3.3 Exact manual search steps (for the founder or counsel)

1. **USPTO:** go to `https://tmsearch.uspto.gov`. Search each of `BUNNYGANG`, `BUNNY GANG`, `BUNNYVERSE`, `BUNNY VERSE` and wildcards `BUNNY*GANG*`, `BUNNY*VERSE*`. Turn on "include dead". For each hit, open TSDR (`https://tsdr.uspto.gov`, search "6542666" first) and note the status, owner and classes.
2. **WIPO Global Brand Database:** `https://branddb.wipo.int`. Search the same terms under Brand name, all offices.
3. **EUIPO:** `https://euipo.europa.eu/eSearch` (trade marks). Also TMview (`https://www.tmdn.org/tmview`), which covers the EU and national offices.
4. **UK IPO:** `https://trademarks.ipo.gov.uk/ipo-tmtext`. Do a word search.
5. Screenshot every results page with the date.

**Recommendation:** pick 2–3 alternative names now (avoid "Bunny Gang" sound-alikes such as "Bunny Gangz" or "BunnyGng") and have a **trademark attorney run a full search and give a clearance opinion** on the preferred one before handles, logo work or filing.

---

## 4. Social handles

I couldn't reach any of the platforms. Searches for these handles returned nothing that identifies the accounts [S1], [S2], [S3]. "The Bunny Gang" band has a Facebook page (`facebook.com/BunnyGangBand`), and the mark owner's band may hold related handles [S4]. I have **not** confirmed that.

| Handle | Status | Verdict |
|---|---|---|
| tiktok.com/@bunnygang | Unknown | **COULD NOT VERIFY** |
| tiktok.com/@bunnyverse | Unknown | **COULD NOT VERIFY** |
| instagram.com/bunnygang | Unknown | **COULD NOT VERIFY** |
| instagram.com/bunny___gang | **Founder's existing account** (founder-reported 2026-11-28) | IN USE BY FOUNDER. The name is already public, so the trademark review in Section 3 is now urgent. |
| instagram.com/bunnyverse | Unknown | **COULD NOT VERIFY** |
| youtube.com/@bunnygang | Fetch blocked | **COULD NOT VERIFY** |
| youtube.com/@bunnyverse | Unknown | **COULD NOT VERIFY** |

**30-second manual check** (logged out, in a private browser window):
1. Open each URL above.
2. **TikTok:** "Couldn't find this account" means it's probably free. **Instagram:** "Sorry, this page isn't available" means it's probably free. **YouTube:** a 404 page means it's probably free.
3. Then confirm inside each app: start creating a new account or changing your username, type the handle, and the app tells you whether it's available. (Banned or deactivated handles can show as missing and still be unavailable.)

**Fallback variants (ranked, all UNVERIFIED).** Don't claim any "bunnygang" variant until counsel has cleared the name (Section 3).

| Rank | For "bunnygang" | For "bunnyverse" |
|---|---|---|
| 1 | thebunnygang | thebunnyverse |
| 2 | bunnygang.official (IG only; TikTok and YouTube allow periods with limits) | bunnyverse.official |
| 3 | bunnygangtv | bunnyversetv |
| 4 | bunnygang_hq | bunnyverse_hq |
| 5 | bunnygangball | bunnyverseanimation |

---

## 5. Other notes on the script (brief)

- **Disclosure:** the on-screen label "AI-generated animation", the caption line and the platform AI toggles are **acceptable**. Keep all three. The label is accurate for fully generated video with AI voices.
- **Section 7.3 IP items** (resemblance to the famous rabbit-basketball film, NBA-style red/black kit, rabbit-head emblem): mitigations are noted and reasonable. Concept-level review of these is **outside this brief** and will be part of the pre-publish verdict at gate 10.

## 6. What the founder should do next

1. **Stop using "BUNNYGANG" publicly** (no handle claims, merch, filings or posts) until a **trademark attorney** has reviewed US Reg. 6542666. Prepare 2–3 alternative names for the attorney to search. **Needs counsel: yes.**
2. **Screenshot your Higgsfield plan, billing history and current Terms** (Section 1.3). If anything (teaser, Rook, lettering, audio) was made on Free, regenerate it on a paid plan.
3. **Name the voice tool.** Recommended: ElevenLabs on a paid plan, using Voice Design, no library or cloned voices, no beta models. Don't use PlayHT. Save the plan and terms screenshots.
4. Have a **human designer finish the final wordmark** so the brand owns protectable artwork. Ask counsel about this if you plan to register it.
5. **Run the 30-second handle check** for the *cleared* name only, then claim matching handles on all three platforms on the same day.
6. If "Bunnyverse" ever goes public, get it cleared separately, and rename "Warren City" (it collides with the BunnyVerse game "The Search For Warren").
7. To have T&S re-run this with live page reads, allow these domains in the session's network settings: higgsfield.ai, elevenlabs.io, tmsearch.uspto.gov, tsdr.uspto.gov, branddb.wipo.int, euipo.europa.eu, tmdn.org, trademarks.ipo.gov.uk, tiktok.com, instagram.com, youtube.com.

## T&S review: BUNNYGANG brand and trailer clearance
Verdict: **BLOCKED** for publishing under the BUNNYGANG name. **CLEAR WITH CHANGES** for generation once a paid Higgsfield plan is evidenced.
Required changes:
- Trademark attorney review of BUNNY GANG Reg. 6542666, or a cleared replacement name.
- Evidence of a paid Higgsfield plan, and regeneration of any free-tier assets.
- Paid voice tool with designed (not cloned or library) voices, with terms saved.
- Human-finished wordmark.
- Handles claimed only after the name is cleared.
Needs legal counsel: **yes.** Trademark conflict and clearance before use or filing; protectability of the AI-assisted logo; and, optionally, the Higgsfield training licence if the brand assets are sensitive.

## Sources (all accessed 2026-11-28, via search-engine results; pages not fetched directly)

- [H1] Higgsfield Help Center, "Who owns my generations and can I use them commercially?": https://higgsfield.ai/creator-hub/help-center/account-and-privacy/who-owns-my-generations-and-can-i-use-them-commercially
- [H2] Higgsfield Terms of Use: https://higgsfield.ai/terms
- [H3] Higgsfield blog, pricing explained: https://higgsfield.ai/blog/higgsfield-pricing-explained
- [H4] Krea, Higgsfield pricing and free plan 2026: https://www.krea.ai/blog/what-is-higgsfield-ai-pricing-free-plan-and-alternatives-in-2026
- [H5] Higgsfield Help Center, "What does the free plan include": https://higgsfield.ai/creator-hub/help-center/plans/what-does-the-free-plan-include
- [H6] Higgsfield Help Center, watermark and how to remove: https://higgsfield.ai/creator-hub/help-center/credits-and-usage/watermark-and-how-to-remove
- [H7] MindStudio, Higgsfield terms backlash: https://mindstudio.ai/blog/higgsfield-terms-of-service-backlash
- [H8] Higgsfield blog, Terms of Use / Privacy Policy update: https://higgsfield.ai/blog/terms-of-use-privacy-policy-update
- [H9] Startup Fortune, 2026-07-24: https://startupfortune.com/higgsfield-ai-tells-creators-they-own-their-videos-but-quietly-claims-a-perpetual-worldwide-license-to-train-on-them/
- [H10] AI Tool Curator, Higgsfield terms changes: https://www.aitoolcurator.com/learn/higgsfield-guide/terms-privacy-policy-update/
- [H11] Higgsfield Help Center, DMCA / legal inquiry: https://higgsfield.ai/creator-hub/help-center/business-and-partners/how-do-i-submit-a-dmca-notice-or-legal-inquiry ; Higgsfield-hosted FAQ: https://geo.higgsfield.ai/higgsfield-ai-potential-concerns-faq
- [H12] Higgsfield Open Works License 1.0 (No Likeness): https://higgsfield.ai/licences/owl-p-nl-1.0
- [H13] Higgsfield blog, Higgsfield Audio: https://higgsfield.ai/blog/higgsfield-audio
- [H14] Higgsfield blog, Speak 2.0 voice creation: https://higgsfield.ai/blog/Speak-2.0-Your-Guide-to-Voice-Creation
- [C1] US Copyright Office, Part 2 AI report release (2025-01-29): https://copyright.gov/newsnet/2025/1060.html
- [E1] ElevenLabs Help, "Can I publish the content I generate on the platform?": https://elevenlabs.io/docs/help-center/legal/can-i-publish-the-content-i-generate-on-the-platform
- [E2] ElevenLabs Terms of Service (non-EEA): https://elevenlabs.io/terms-of-use
- [E3] ElevenLabs Voice Library Addendum: https://elevenlabs.io/vla
- [E4] ElevenLabs voice guide: https://elevenlabs.io/voice-guide
- [E5] ElevenLabs Eleven Music v1 Terms (archived 2025-11-21): https://elevenlabs.io/archived-eleven-music-v1-terms
- [P1] AnySpeech, PlayHT alternatives (shutdown, Dec 2025): https://anyspeech.io/playht-alternatives
- [P2] PlayHT Terms of Service: https://play.ht/terms
- [T1] Markinton, BUNNY GANG 90152461: https://markinton.com/trademark/bunny-gang-90152461
- [T2] Justia, owner Maxwell, Nathen: https://trademarks.justia.com/owners/maxwell-nathen-2425124
- [T3] Justia, BUNNY GANG 85715341: https://trademarks.justia.com/857/15/bunny-85715341.html
- [T4] San Diego Reader (2012), "blurt bunny": https://sandiegoreader.com/news/2012/oct/10/blurt-bunny
- [T5] NBC San Diego, Bunny Gang: https://www.nbcsandiego.com/sounddiego/bunny-gang/1936918/?amp=1
- [T6] RugDoc, The Bunny Gang NFT: https://rugdoc.io/project/the-bunny-gang/
- [T7] Search for "bunnyverse" trademark (no record); nearest: Justia BUNNY UNIVERSE: https://trademarks.justia.com/979/29/bunny-97929553.html
- [T8] Psycho Bunny blog, "Bunnyverse" (2023-01-25): https://www.psychobunny.com/blogs/psycho-bunny-blog/bunnyverse
- [T9] PRWeb, Psycho Bunny NFT release (2022): https://www.prweb.com/releases/2022/9/prweb18884367.htm
- [T10] Skich, "The Search For Warren" by BunnyVerse: https://skich.app/games/search-for-warren
- [T11] Justia, BUNNY UNIVERSE 97929553: https://trademarks.justia.com/979/29/bunny-97929553.html
- [T12] UK IPO Trade Mark Journal search results (no hit), e.g.: https://www.ipo.gov.uk/t-tmj/tm-journals/2026-015/WO0000001843207.html
- [S1] Search "bunnygang tiktok instagram youtube" (no account identified); example result: https://www.favikon.com/blog/who-is-bunny-hedaya
- [S2] Search for the bunnyverse handles (no account identified); example result: https://beacons.ai/i/blog/bunny-hedaya-bio
- [S3] Search "@bunnygang" (no platform account identified): https://rugdoc.io/project/the-bunny-gang/
- [S4] Hemifran artist page (lists facebook.com/BunnyGangBand): https://hemifran.com/artist/The%20Bunny%20Gang/

---
## Update 2026-11-29 (Chief of Staff, from founder screenshots)

**Gate 2, Higgsfield plan: CLEAR for new generation.** Founder's Higgsfield account "bunnyverse" is on the **Ultra Plan** (paid), 387 credits left. Still open: confirm the original teaser, Rook character images, logo and audio were made while on a paid plan (check generation dates against billing history).

**Instagram @bunny___gang (founder screenshot): facts for the attorney and T&S**
- Display name **"BUNNY VERSE"**; bio "STRIVE TO BE GREAT / BUNNY VERSE COMING SOON / STAY TUNED"; category "Community"; Instagram shows the "AI-generated profile" label.
- **472 posts, 1,831 followers, 61 following.** Linked: Threads (bunny__gang handle) and a Facebook page "Greatness4u".
- Profile image: the #18 hero rabbit in a red/black kit. A story highlight is named **"BG"**.
- So both "bunny gang" (handle) and "BUNNY VERSE" (display name, bio) are already in public use.

**New T&S flags (review before the trailer posts to this account):**
1. A pinned post appears to show a photo and quote of a well-known real basketball player. Using a real person's image in a brand account's posts needs rights (photo licence) and must not imply endorsement. Founder to confirm the source; consider unpinning until checked.
2. Some posts/highlights appear to show real people training (e.g. "Shooting flat: before/after"). If these are not the founder or people who agreed, get permission or remove.
T&S did not identify anyone from their face; these are descriptions of what is visible.
