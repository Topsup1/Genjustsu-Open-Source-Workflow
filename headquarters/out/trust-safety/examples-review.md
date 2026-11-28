# T&S review: `examples/`: per-file consent and risk check

**Date:** 2026-11-28 · **Reviewer:** Trust & Safety · **Brief:** `headquarters/out/briefs/2026-11-28-trust-safety.md`
**Not legal advice.**

## Method and limits
- Read `examples/README.md`, `THIRD-PARTY.md`, `LICENSE`, `README.md`, `AGENTS.md`, `.agents/product-marketing.md`, and the HQ board and weekly files.
- Searched the whole repo for "consent", "likeness", "takedown" and "disclos". **No consent record, licence or rights document for any example exists in the repo.** The weekly brief for 2026-11-28 says the same.
- Viewed the three GIF previews, which show frames from the first seconds of the videos.
- **Could not play the MP4 files**, so their full content and audio weren't checked. `advanced-black-nodes-v6.mp4` has no preview and **was not seen at all**.
- T&S did not try to identify anyone from their face, and doesn't need to: the founder knows where the footage came from. Descriptions below are of what is visible.

## What the previews show
- **`previews/example-1.gif`, `previews/example-2.gif`:** a split-screen before/after.
  - **Top (original):** a woman seated in an interview setting who **appears to be a widely recognized celebrity**. Burned-in caption: "I'm here to give you my 10 principles".
  - **Bottom (generated):** a bearded man in a grey hoodie in the same scene and pose. The caption was regenerated; in example-1 it reads "I'm **n**ere to give…", which shows the caption text was regenerated too.
- **`previews/workflow.gif`:** the same source footage letterboxed on black, with a **logo in the top-left that appears to be a commercial online-course publisher's mark** (it looks like the MasterClass logo).
- **What this means:** the footage looks like professionally produced commercial content, not footage TEIN shot.
- **The voice is kept:** per README, "The final export restores the **entire original source audio**". The full MP4s therefore very likely carry the source person's **real voice** under the generated face. Not verified, because I couldn't play the files.
- **Who the replacement is:** the replacement identity is not documented. `AGENTS.md` refers to "a single Sirio replacement", and the app's reference field is named `sirio`. That suggests, but **does not establish**, that the replacement is the founder. Founder to confirm.
- **Commercial use:** the previews are the first thing on the README, next to "Join TEIN AI" and "Get the Seedance API" calls to action.

## Per-file verdicts

| File | Verdict | Evidence missing | Required change |
|---|---|---|---|
| `examples/1006 (1).mp4` | **BLOCKED** | Source person's consent (face, body, voice); footage and music licence covering AI modification and commercial use; replacement identity's consent; age confirmation. Apparent public figure, which the policy prohibits. | Remove from the repo and from the README now. Remove from git history. Replace with a consented clip. |
| `examples/1006 (1)(3).mp4` | **BLOCKED** | Same as above. | Same as above. |
| `examples/advanced-black-nodes-v8-audio.mp4` | **BLOCKED** | Same as above, plus an apparent third-party logo or watermark and licences for any music in the soundtrack. Full content not inspected. | Same as above. Any rebuilt workflow animation must use consented footage only. |
| `examples/advanced-black-nodes-v6.mp4` | **BLOCKED** | **Not inspected** (no preview, can't play MP4). As the "earlier" version of the same workflow animation it probably uses the same source, which is **unconfirmed**. No consent or rights evidence either way. | Remove. If the founder can show it contains only consented material, resubmit it for review. |
| `examples/previews/example-1.gif` | **BLOCKED** | Same as `1006 (1).mp4`. Apparent public figure visible, and no AI label on the image. | Remove from the repo, the README top banner and the "Watch" section. |
| `examples/previews/example-2.gif` | **BLOCKED** | Same as above. | Same as above. |
| `examples/previews/workflow.gif` | **BLOCKED** | Same as above, plus the apparent third-party logo. | Same as above. |
| `examples/README.md` | **CLEAR WITH CHANGES** | n/a (text only). | Remove entries for removed files. For each future example, state what's original versus generated, the consent record ID and the rights. Add the takedown contact and an AI-altered disclosure line. "Preserved exactly as provided" refers to the files, not to the people in them, so it doesn't count as disclosure. |

## T&S reviews

## T&S review: `examples/` videos and GIF previews (7 media files)
Verdict: BLOCKED
Required changes:
1. **Unpublish now (founder approval, then Product & Engineering):**
   - Delete the 4 MP4s and 3 GIFs from `examples/`.
   - Remove every embed and link to them in `README.md`: the top banner (lines 6–11) and "Watch the workflow and examples" (lines 95–117).
   - Leave a placeholder: "Consented examples coming soon."
2. **Purge them from git history** (for example with `git filter-repo`) and force-push. Ask GitHub to clear cached views if needed. Assume forks and clones already exist: TEIN can't recall those copies.
3. **Founder to tell T&S, privately:**
   - where the source footage came from,
   - whether any licence or permission exists,
   - who the replacement identity is,
   - whether these clips were posted anywhere else (social, tein.ai, Enhancor materials).
   
   If they were, take those down too.
4. **No reuse:** no new clip using this footage, this person or this voice, in any channel.
5. **Replacements:** must follow the consent policy. They need a signed record for the source, the replacement and the rights, plus on-image AI labels.

Needs legal counsel: yes. The previews appear to show a public figure's likeness and real voice in third-party, apparently commercially produced footage, and they're used to market TEIN. That creates possible copyright, right-of-publicity and false-endorsement exposure, a question about how far removal and history purging actually reduce that exposure, and a question about whether any response to the rights holder is needed. Counsel should advise before any public statement about the removal.

## T&S review: `examples/README.md`
Verdict: CLEAR WITH CHANGES
Required changes: the changes in the table above. Keep the existing exclusion language ("Example media and TEIN artwork are excluded from the MIT license…"). It is accurate, but it **does not cure** missing consent.
Needs legal counsel: no (text only, once the media issue is handled).

## Incidental findings (outside `examples/`, same public repo)

## T&S review: `THIRD-PARTY.md`
Verdict: CLEAR WITH CHANGES
Required changes:
- The file says "Two user-selected videos are included under `examples/`" but there are four. Correct the count after the removal, or reword it.
- "User-selected" does not establish rights. Don't describe example media as authorized unless a record exists.

Needs legal counsel: no.

## T&S review: `README.md` claims
Verdict: CLEAR WITH CHANGES
Required changes:
- Line 29, "Current the lowest price in the market; with unrestricted use." Remove it, or back it with a dated comparison from Growth & Analytics.
- On the same line, "unrestricted use" reads as "no content restrictions" for a face-replacement tool, which contradicts the consent policy. Remove it or make it specific, for example "no usage caps", but only if Enhancor confirms that.
- The fix should also be grammatical ("Currently…").
- Line 28, the tagline "The cheapest APIs": same dated-comparison requirement before it's used in marketing.
- Add the Section 9 acceptable-use text from the policy and the takedown contact.
- Mesh-mode capability statements are accurate ("experimental", "one centered speaker"): no change.

Needs legal counsel: no for the wording. Partner wording about Enhancor should be confirmed with Enhancor.

## Evidence the founder needs to supply
For each item: the footage source and licence, the identity of the replacement person and their signed consent, any permission from the source person, the list of every other place these clips were published, and the takedown contact address.
