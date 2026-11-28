# Product Marketing Context

Read by every HQ department and by Marketing Skills. Facts here come from the README; items marked _TBD_ need the founder.

## Company
- **Company:** TEIN AI ([tein.ai](https://tein.ai))
- **Tagline:** The cheapest APIs, open source workflows, and more.
- **Stage:** Pre-launch, waitlist open

## Product
- **Name:** Genjustsu — Open Source Workflow
- **One-liner:** Your scene. New characters.
- **What it does:** Replaces people in a video with new characters while keeping the original background, camera motion, timing and full original audio.
- **How:** Colored depth + SAM 3 masks (or a fast face-mesh mode) prepare the clip; Enhancor's Seedance API generates a draft; you approve before a 1080p version. The final export restores the entire original soundtrack.
- **License:** MIT (code and docs). TEIN branding and companion art are excluded.
- **Setup:** One paste into a coding agent installs and launches it locally; no GPU needed.
- **Partner:** Enhancor (Seedance API, human-face support, draft previews, 1080p).

## Audience
- **Primary:** _TBD_ (likely AI video creators, short-form editors, developers building on video APIs)
- **Jobs to be done:** recast a scene without reshooting; make character content from existing footage; prototype video ideas cheaply
- **Alternatives they use today:** _TBD_ (closed face-swap apps, manual VFX/rotoscoping, other video-to-video APIs)

## Differentiators
- Open source and local-first UI; media stays on localhost except provider uploads
- Mandatory full-clip mask review and draft-before-HD, so you do not pay for bad generations
- Original audio restored in every export
- Agent-first: designed to be set up and operated by a coding agent

## Voice
- Plain, confident, technical. Show the result; avoid hype.
- Claims about price ("cheapest") need a dated comparison before publishing.

## Guardrails
- Consent from everyone whose face or voice appears, source and replacement
- Label AI-altered media when published
- No public figures, minors, or deceptive impersonation

## Pricing
- _TBD_
