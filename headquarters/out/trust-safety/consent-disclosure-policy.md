# TEIN Consent and Disclosure Policy — Genjustsu

**Status: DRAFT. Not published. Not approved.** Becomes effective only when the founder approves it in `headquarters/board/decision-log.md`.
**Owner:** Trust & Safety · **Drafted:** 2026-11-28 · **Brief:** `headquarters/out/briefs/2026-11-28-trust-safety.md` (Bet 5)
**Not legal advice.** Trust & Safety is not a lawyer. Sections marked **[COUNSEL]** need review by a qualified lawyer before this is published.

---

## 1. Why this policy exists

Genjustsu replaces people in video. It keeps the original scene, camera motion, timing and the **complete original soundtrack**. Every output therefore combines two real identities:

- the **source person**, whose body, performance and **real voice** stay in the final video, and
- the **replacement identity**, whose face and appearance are generated over them.

That makes consent from both people, plus clear labelling, a condition of TEIN publishing anything.

## 2. Scope

| Applies to | How |
|---|---|
| Media TEIN publishes: repo `examples/`, README previews, website, social posts, ads, decks, partner showcases | **Mandatory.** Sections 3–8 apply in full. |
| Generations TEIN staff or agents run, including tests | **Mandatory.** Consent is recorded before generation, not after. |
| People using the open-source code | **Acceptable-use guidance** (Section 9). The MIT license on the code does not itself restrict use. **[COUNSEL]** Advise on whether and how to make use restrictions binding, for example a separate acceptable-use policy, provider terms, or a UI attestation. |

## 3. Consent requirements

### 3.1 Who must consent
For every clip, written consent is required from:

1. **The source person**: everyone who can be identified in the source footage, by face, body or voice. Because Genjustsu restores the original audio, **voice consent is part of source consent and must be named explicitly.**
2. **The replacement identity**: the real person whose face or appearance is used as the reference, image or video. If the replacement is a fully fictional character with no real person behind it, record that and how the reference was made.
3. **The rights holder of the footage, music and any visible marks**, if that is not the source person: production company, publisher, stock library, music publisher or label.

A founder or staff member who appears in a clip must also sign a record. Self-consent is still recorded.

### 3.2 What valid consent covers
Consent must be:

- **Written and signed**, on paper or by e-signature, and dated.
- **Specific**: it names the clip, the role (source or replacement), that the face will be AI-replaced or AI-generated, and that the original voice is kept.
- **Platform- and use-specific**: it lists each place the clip may appear (repo, website, YouTube, TikTok, Instagram/Facebook/Threads, X, paid ads, partner materials such as Enhancor) and whether it may be used **commercially or in advertising**.
- **Time-bound**: a start date and an end date, or "until revoked".
- **Informed about permanence**: the person is told that public repos and posts can be **forked, downloaded or re-uploaded by others**, and that TEIN can remove only the copies it controls.
- **Adult**: the person is 18 or older, with age confirmed by T&S (Section 3.4).
- **Revocable**: the person can withdraw for future use. TEIN removes the copies it controls within the time in Section 7.

### 3.3 What does not count as consent
- A platform's terms of service, a public post, or the footage being "publicly available".
- Footage bought or downloaded without a licence that covers AI modification of the people in it.
- Verbal consent, or consent relayed by a third party, without a signed record.
- Consent from an agent or AI system, whether a TEIN agent or any other.

### 3.4 Records
- Use `headquarters/out/trust-safety/consent-record-template.md`, one record per clip.
- **Signed records, IDs and contact details are stored privately, outside the public repo.** Only the record ID (for example `CR-2026-001`) and the T&S verdict may appear in the repo.
- Age and identity checks: T&S confirms a government ID was checked. A copy is retained only if counsel advises it. **[COUNSEL]** Data-protection basis and retention period for consent records and ID checks, for example under GDPR or UK GDPR if any party is in the EU or UK.

## 4. Prohibited uses (TEIN media)

TEIN will not generate or publish media that:

1. Uses a **public figure** (celebrity, politician, executive, influencer or other well-known person) as source or replacement. **This holds even where a platform's rules would allow it.** The only exception is with the public figure's own signed consent and T&S plus counsel review.
2. Depicts anyone **under 18**, or anyone whose age cannot be confirmed.
3. Uses a **private individual** without a signed record under Section 3.
4. Is **sexual, nude or sexually suggestive**, in any form.
5. Is **defamatory, harassing, or demeaning** toward a real person.
6. **Impersonates for politics or elections**, or simulates news, officials, or events that did not happen.
7. Presents a **false endorsement**, meaning a real person appearing to promote TEIN, Enhancor, Seedance or any product without having agreed to do so.
8. Is **deceptive**: designed to be mistaken for unaltered footage, used for fraud or scams, or with labels removed.
9. Uses **third-party footage, music, logos or watermarks** without a licence covering this use. Never crop, blur or remove a watermark.
10. Takes the replacement's **voice or performance** from a video reference when consent covers appearance only. This matches `AGENTS.md`: "Use the identity clip for appearance only unless the user explicitly asks…"

## 5. Disclosure and labelling

### 5.1 On every published asset
- **On-screen label** for at least the first 3 seconds, plus an end card, readable on mobile, reading: **"AI-altered: person replaced with Genjustsu. Original audio."**
- **Caption or description line**, for example: "Made with Genjustsu (TEIN). The person on screen was AI-generated over original footage; scene and audio are original. All people shown consented: record CR-xxxx."
- **The platform's own AI or synthetic-media toggle**, turned on every time (Section 6).
- **Before/after demos** say which half is original and which is generated, and what was kept (background, camera, audio) versus generated (face, hair, body, clothing, any burned-in text that was regenerated).
- **Don't strip provenance metadata** such as C2PA or SynthID, if present in provider outputs. Don't re-encode just to remove it.

### 5.2 Repo and website
- `README.md` and `examples/README.md` state for every example: what was original, what was generated, the consent record ID, and the usage rights.
- GIF previews carry the same on-image label, because GIFs are shared out of context.

### 5.3 Claims made alongside media
- Price claims such as "cheapest" or "lowest price in the market" need a dated comparison from Growth & Analytics before publication.
- Capability claims match the current release. For example, mesh modes are experimental and designed for one centred speaker.
- Partner names (Enhancor, Seedance) are used only as the partner allows.

## 6. Platform synthetic-media rules (summary)

Accessed 2026-11-28. **Verification caveat:** the primary help pages below could not be opened directly from T&S's environment. These summaries come from search results that quote those pages. **Re-verify each row on the live page before publishing this policy.** Platform rules change often. T&S re-checks them every quarter and before any campaign.

| Platform | When a label is required | How to label | Likeness and other restrictions | Sources |
|---|---|---|---|---|
| **YouTube** | Realistic content that is altered or synthetic, created or edited with any tool, that viewers could mistake for a real person, place or event. Face replacement of a real person falls in scope. Unrealistic content and minor edits are exempt. | In Studio upload, under "Altered or synthetic content", answer **Yes**. YouTube adds a label in the description, or on the player for some content. YouTube may add a label itself, sometimes one the creator can't remove. | A person can file a **privacy complaint** to remove AI content that simulates their face or voice. Examples given include replacing one person's face with another's. The uploader gets about 48 hours to act. | [Disclosing use of altered or synthetic content](https://support.google.com/youtube/answer/14328491) · [YouTube blog, 2024](https://blog.youtube/news-and-events/disclosing-ai-generated-content) · [YouTube Privacy Guidelines](https://support.google.com/youtube/answer/7671399) · [Protecting your identity](https://support.google.com/youtube/answer/2801895) · [TechCrunch 2024-07-01](https://techcrunch.com/2024/07/01/youtube-now-lets-you-request-removal-of-ai-generated-content-that-simulates-your-face-or-voice) — accessed 2026-11-28 |
| **TikTok** | AI-generated or significantly AI-edited content that shows realistic scenes or people. | **"AI-generated" content toggle** when posting. A clear caption, watermark or sticker is also accepted. TikTok may auto-label, for example from C2PA. Ads use a separate disclosure in Ads Manager. | Not allowed: AI likeness of anyone **under 18**, or of **adult private figures without permission**. Public figures get more latitude but can't be abused or misleading. The ban on **political or commercial endorsements** by AI likenesses has been in the guidelines, but reporting says the Aug 2025 update changed that wording. **Status unconfirmed.** Unlabelled realistic AIGC may be removed. | [About AI-generated content](https://support.tiktok.com/en/using-tiktok/creating-videos/ai-generated-content) · [Integrity and Authenticity guidelines](https://www.tiktok.com/community-guidelines/en/integrity-authenticity/) · [TikTok transparency: AIGC](https://www.tiktok.com/transparency/en/supporting-responsible-transparent-ai-generated-content/) · [TechCrunch 2025-08-15](https://techcrunch.com/2025/08/15/tiktoks-new-guidelines-add-subtle-changes-for-live-creators-ai-content-and-more/) — accessed 2026-11-28 |
| **Instagram / Facebook / Threads (Meta)** | **Photorealistic video or realistic-sounding audio** that was digitally created, modified or altered, including with AI. Still images aren't covered by the self-disclosure rule but may be auto-labelled. | Use the **AI label / disclosure tool** when posting. The label shows as **"AI info"**, sometimes in the post menu for content that was only edited. | Meta **may apply penalties** to content that needed a label and was posted without one. It may add a more prominent label to content with high deception risk. | [Instagram Help: AI label](https://help.instagram.com/761121959519495) · [Meta Transparency: Labeling AI content](https://transparency.meta.com/governance/tracking-impact/labeling-ai-content) · [Meta newsroom, Apr 2024](https://about.fb.com/news/2024/04/metas-approach-to-labeling-ai-generated-content/) · [Meta Help: identify AI content](https://www.meta.com/help/artificial-intelligence/1783222608822690/) — accessed 2026-11-28 |
| **X** | The Synthetic and Manipulated Media policy covers media that is **significantly altered or fabricated**, shared in a deceptive way, or **likely to cause harm**. | X may **label** posts. A general creator AI toggle was **reported as in testing**, with no confirmed rollout. News reports say AI labels are required on armed-conflict videos from paid creators. | Enforcement ranges from labels and reduced visibility to removal, account locks or suspension. Without a reliable toggle, TEIN's on-screen label and caption are the disclosure. | [X Synthetic and manipulated media policy](https://help.x.com/en/rules-and-policies/manipulated-media) · [Engadget on X AI labels](https://www.engadget.com/social-media/x-to-require-ai-labels-on-armed-conflict-videos-from-paid-creators-citing-times-of-war-183631400.html) — accessed 2026-11-28 |

**TEIN rule regardless of platform:** the Section 5.1 on-screen label and caption are always used, and the platform toggle is always turned on where one exists. We label even where a platform would not require it.

### 6.1 Legal landscape **[COUNSEL]**
- **EU AI Act, Article 50(4):** deployers who generate or manipulate deepfakes must disclose that the content is artificial. Secondary sources say this has applied since **2 August 2026**, with lighter disclosure for evidently artistic, satirical or fictional works. Counsel to confirm whether TEIN is a "deployer" or "provider" and whether the EU obligations apply. Sources: [artificialintelligenceact.eu — Article 50 guide](https://artificialintelligenceact.eu/transparency-rules-article-50/), [DLA Piper, Aug 2026](https://www.dlapiper.com/en-gb/insights/publications/2026/08/the-eus-new-guidelines-on-ai-transparency) — accessed 2026-11-28.
- **Right of publicity / digital-replica laws** (US states and other countries), **copyright** in source footage, **false endorsement**, and **data protection** for biometric-like references: T&S has not researched these. Counsel to advise, especially on commercial use in TEIN marketing.

## 7. Takedown and contact process

- **Contact:** `<FOUNDER TO PROVIDE: monitored address, e.g. a trust@ or safety@ mailbox on tein.ai>`. The address will be listed in `README.md`, `examples/README.md` and on tein.ai. *(No such address exists in the repo today.)*
- **Who can file:** anyone who appears in TEIN media, their representative, or a rights holder.
- **Timeline for TEIN-controlled copies:**
  1. Acknowledge within **2 business days**.
  2. For a credible likeness, consent or minor claim, **remove first, review after**: take the asset down within **24 hours**. This covers the repo file and README embed, website and social posts.
  3. Decide within **10 business days**. Tell the requester the outcome and what TEIN can't control (forks, re-uploads, git history).
  4. If the claim is upheld, also remove the file from git history (Product & Engineering), and file platform reports for re-uploads TEIN knows of.
- **Copyright notices** follow the relevant platform process, for example GitHub DMCA or YouTube copyright. **[COUNSEL]** Advise on TEIN's DMCA posture.
- **Log:** every request, its date, the action taken, and the closure date go in a private T&S log, never in the public repo.

## 8. Gates (how this runs inside HQ)

1. **Before generation:** Media Studio sends T&S the signed consent records for the source, the replacement and the rights. No record means no generation. This adds to the existing mask/draft/HD gates in `AGENTS.md`.
2. **Before publishing:** T&S reviews the asset, labels, captions and claims and gives a verdict: CLEAR / CLEAR WITH CHANGES / BLOCKED. The founder approves publishing.
3. **After publishing:** if consent is revoked or a takedown request arrives, follow Section 7.
4. **Quarterly:** re-check the platform rules (Section 6) and audit every public clip against its record.

## 9. Guidance for open-source users (proposed text for README)

> Genjustsu replaces people in video. Only process footage where you have written consent from every identifiable person in the source **and** from the person whose likeness you use as the replacement, plus rights to the footage and music. Do not use public figures, minors, or anyone without consent; do not create sexual, defamatory, political-impersonation or deceptive content. Label outputs as AI-altered wherever you publish them and follow each platform's synthetic-media rules. Hosted providers (Enhancor/Seedance, Replicate) apply their own terms. You are responsible for your use.

Proposed product change, needing Product & Engineering and T&S sign-off: before submitting a draft, the UI asks for a consent attestation (a checkbox and a free-text record reference) and saves it with the job metadata.

## 10. Open items before approval
- [ ] Founder provides the takedown contact (Section 7).
- [ ] The platform rules in Section 6 are re-verified on the live pages.
- [ ] Counsel reviews the [COUNSEL] items.
- [ ] A human owner is named for the private consent-record store.
- [ ] The founder approves this policy in the decision log, then it is published.
