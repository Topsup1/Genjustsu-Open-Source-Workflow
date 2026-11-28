# BUNNYVERSE — 60s Social Trailer (Higgsfield generation script, vertical-first)

> **STATUS: DRAFT - not approved for publishing.**
> Internal production document. Owner: Head of Media Studio. Requested by the founder via Chief of Staff, 2026-11-28. Revised the same day with the founder's decisions (Section 0).
> Nothing has been generated, paid for, published or committed. Every clip below is at "script only".

**Brand:** Bunnyverse is its **own brand**. No TEIN or Genjustsu branding, links or mentions appear anywhere in the trailer, captions, posts or end card.

**Visual reference:** the founder's 15s teaser (15.07s, 848x478, 16:9, 24 fps, stereo audio). The founder made the teaser, the Rook character, the logo lettering and the audio on Higgsfield. Media Studio has **not** heard the teaser audio, so this document makes no claims about its content.
Teaser beats: jumbotron establishing, wide court, tip-off, low tracking crossover, slow-mo dunk under the rim, team lineup, #18 points up, then the "BUNNYVERSE" brush logo with a crown over the Y and the tagline "BIGGER DREAMS. HIGHER LEVELS."

**Production note:** this is an AI animation made with image-to-video and text-to-video in Higgsfield. No real person appears on screen, so the person-replacement mask/face-mesh review gate doesn't apply. The consent gate still applies to any voice actor, and music needs a licence (Section 7).

---

## 0. Founder decisions applied (2026-11-28)

| # | Decision | Where it's applied |
|---|---|---|
| 1 | Bunnyverse is a standalone brand. Remove TEIN, tein.ai and Genjustsu. CTAs say "follow" with a `[HANDLE/LINK]` placeholder. | Sections 4.3, 5, 6 |
| 2 | The end card reads **BUNNYGANG**. | Shot 13, Sections 4.3 and 5.3 |
| 3 | The generator is **Higgsfield**. Consistency comes from the founder's existing Higgsfield Rook character. | Section 2.1, all prompts, Section 7 |
| 4 | The character, teaser, logo lettering and audio are founder-created on Higgsfield. | Section 7.3, items 4 and 6 |
| 5 | **Vertical first:** the master is 9:16 (1080x1920) and 16:9 becomes an optional secondary cut. | All shots, Section 5 |

**Tagline choice:** I kept **"BIGGER DREAMS. HIGHER LEVELS."** It doesn't clash with BUNNYGANG: BUNNYGANG reads as the crew and brand you follow, and the tagline is the promise.

**End sequence:**
- 0:55–0:58 is the **BUNNYVERSE** title card with the tagline, matching the teaser's title moment.
- 0:58–1:00 is the **BUNNYGANG** end card with the follow line.
- If the founder wants BUNNYGANG to *replace* the BUNNYVERSE title entirely, drop the first card and hold BUNNYGANG from 0:55 (open question 5).

---

## 1. Logline and shape

**Logline:** A scar-eared street baller from the bottom tier of a vertical rabbit city climbs, level by level, to the arena at the top, where the league's coldest captain is waiting.

**Working theme:** "Bigger dreams. Higher levels." taken literally. Warren City is built in tiers up a cliff. The street courts sit at the bottom (**the Roots**) and the pro arena sits at the top (**the Summit**). The story moves upward, and a vertical frame suits it: crane-ups and tilt-ups read as climbing.

**Three-act shape (60s):**

| Act | Time | Job |
|---|---|---|
| **Hook** | 0:00–0:02 | Flash-forward: under-the-rim slow-mo dunk by #18. Stops the scroll before any setup. |
| **Act 1: Roots** | 0:02–0:17 | Who he is and where he starts. The bottom of the city, the scarred ear, the arena glowing far above, the mentor. |
| **Act 2: Climb** | 0:17–0:38 | Training montage up the city's levels, the rival's introduction, the arena reveal (beat drop), tip-off. |
| **Act 3: Summit** | 0:38–1:00 | Crossover, buzzer-beater dunk over the rival, team lineup, points up, BUNNYVERSE title, BUNNYGANG end card. |

---

## 2. Character and world bible (Higgsfield consistency)

### 2.1 How consistency works in Higgsfield

1. **Rook:** use the founder's **existing Higgsfield Rook character**. It was built from the teaser's Rook reference images, so it is the identity source for every Rook shot. Use whatever character or identity feature the founder used to make it, and check in Higgsfield whether that feature works for video directly or only for images.
2. **Keyframe first:** for every shot that features a character, first make a **9:16 still keyframe** in Higgsfield using the Rook character and the keyframe prompt below. Then animate it with **image-to-video** using the video prompt. This is the most reliable way to keep the scar, the number 18 and the wristbands the same across shots. Do it this way for 12 of the 13 shots.
3. **Text-to-video only** where no character needs to be recognized: Shot 8 (arena crane-down, crowd and teams far away). If the teams drift off-model there, fall back to image-to-video from a keyframe.
4. **Vale and Hollis don't exist in Higgsfield yet.** Make a reference still for each (front and 3/4, 9:16) from the lock text below. Once the founder approves them, either turn them into Higgsfield characters (check in Higgsfield whether your plan supports more than one) or use them as image references when making keyframes. These stills need the founder's spend approval.
5. **Repeat the lock text in every prompt anyway.** The generator has no memory between clips, and the text backs up the reference image.
6. **Camera motion:** each shot names its move in plain words, such as "crane up", "dolly in" or "slow motion". If Higgsfield offers a camera-motion preset that matches, select it *and* keep the words in the prompt. If no preset matches, the prompt text does the work. Preset names and availability per model: check in Higgsfield.
7. **Clip lengths:** generate at **5s or 10s** only. Which video model to use, and whether it supports 10s at 9:16, start/end frames, or a negative-prompt field: check in Higgsfield. If the chosen model caps at 5s, split each 10s shot into two 5s clips, using the last frame of the first clip as the keyframe for the second.

### 2.2 Style lock (every prompt)

> Premium stylized 3D feature-animation look, soft fur with fine strand detail and subsurface scattering, expressive cartoon proportions, cinematic lighting, volumetric haze, shallow depth of field, rich contrast.

### 2.3 Vertical composition lock (every prompt)

> Vertical 9:16 frame, subject centered, generous headroom, key action in the middle of the frame, lower quarter of frame kept to simple floor or background with no important detail.

This keeps faces, the ball and the hoop out of the bands that platform UI covers (Section 5.1). Never name a real studio or film in a prompt.

### 2.4 Hero: #18 "ROOK" (PLACEHOLDER NAME, open question)

- **Identity source:** the founder's Higgsfield Rook character, built from the teaser references.
- **Role:** a street baller from the Roots who now plays for the Warren City Embers (placeholder team name). Swagger on the outside, hunger underneath. He never stops looking up.
- **Lock text: body:**
  > ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, confident smirk, lean athletic build
- **Lock text: arena kit (matches the teaser):**
  > wearing a black basketball jersey with red trim and a red number 18 outlined in white, black shorts with red side panels and white piping, black wristbands with red and white stripes, red-and-black unbranded high-top sneakers
- **Lock text: Roots outfit:**
  > wearing a faded charcoal hoodie with sleeves pushed up, black shorts, the same black wristbands with red and white stripes, worn red-and-black unbranded high-top sneakers
- **Continuity rules:**
  - The scar is on **his right ear**, which is camera-left when he faces the camera, as in the teaser end frame.
  - He always wears #18.
  - He wears the wristbands in every outfit.
- **Signature gesture:** one index finger pointed straight up, meaning "higher". This gesture suits a vertical frame because the finger points into the title space.
- **Roots outfit note:** the Higgsfield Rook character was built in the jersey. Check that the hoodie keyframes keep his face and ear. If the character doesn't hold up in different clothes, keep him in the jersey under an open hoodie.

### 2.5 Rival captain: #1 "VALE" (PLACEHOLDER NAME; redesign is an open question)

- **Role:** captain of the Frostline Hares (placeholder), the white/blue team from the teaser. Born at the Summit and never had to climb. Calm, precise, contemptuous.
- **Lock text (proposed redesign):**
  > VALE, a rival anthropomorphic hare basketball captain: silver-white fur, long ears with black tips, pale ice-blue eyes, tall and broad-shouldered, calm cold expression, wearing a white jersey with ice-blue trim and an ice-blue number 1, white shorts with ice-blue side stripes, ice-blue unbranded high-top sneakers
- **Pending founder decision:** in the teaser the white/blue players are grey rabbits. The silver-white hare redesign is an IP precaution (Section 7.3, item 1). If the founder declines it, replace "silver-white fur, long ears with black tips" with the teaser's grey fur, and T&S re-reviews.

### 2.6 Mentor: "COACH HOLLIS" (PLACEHOLDER NAME)

- **Role:** a retired legend who once reached the Summit and came back down to run the Roots court. He speaks in short lines and holds a stopwatch.
- **Lock text:**
  > COACH HOLLIS, an old anthropomorphic lop-eared rabbit: grizzled grey-brown fur, long drooping lop ears, white whiskers, heavy brows, round wire glasses, worn burgundy cardigan over a faded T-shirt, silver whistle on a cord, stopwatch in paw

### 2.7 World

| Location | Lock text |
|---|---|
| **Warren City** | a vertical city of glowing burrow-towers carved in tiers up a giant cliff, bridges and stair-ramps between levels, warm windows, a crown-shaped glass arena glowing red at the very top |
| **The Roots (street court)** | a cracked outdoor street court at the bottom of Warren City, chain-link fence, chain-net hoop, amber streetlights, teal dusk sky, the tiered city glowing above |
| **The Summit Arena** | a packed indoor pro basketball arena full of rabbit fans, glossy red-lacquered court with glowing blue boundary lines, deep red stage lights raking down through haze, cool blue rim light, a giant four-sided jumbotron overhead with blank glowing screens |
| **Training route** | wet stone stair-ramps that zig-zag up between city tiers, neon-lit in rain |

Expansion hooks for later episodes (not in this cut): night markets on the middle tiers, a rooftop 1v1 "ladder" league where each win unlocks the next level, the Frostline training complex at the Summit.

### 2.8 Palette (hex)

| Use | Hex |
|---|---|
| Arena stage red | `#D7263D` |
| Ember accent (Embers team, highlights) | `#FF5A36` |
| Jersey black | `#121212` |
| Court lacquer red | `#8E1B1B` |
| Rim light / court-line blue | `#2E8BFF` |
| Rival ice blue | `#7FC8FF` |
| Rival white | `#F2F4F7` |
| Rook fur tan | `#C08A5B` |
| Rook muzzle cream | `#EAD2B0` |
| Haze navy (shadows) | `#0B1530` |
| Roots streetlight amber | `#FFB347` |
| Roots dusk teal | `#1E4D5C` |
| Logo / text white | `#FFFFFF` |

### 2.9 Lens, lighting and camera language (vertical)

- **Arena:** red key from above through haze, with blue rim light separating characters from the crowd. Use 18–24mm low angles for action and 85mm for close-ups with creamy bokeh. Big moments get a slow-motion feel.
- **Roots:** warm amber practicals with teal dusk fill, slightly handheld, 35mm. More grounded and quiet.
- **Vertical movement is the motif:** crane up, tilt up, rising tracking shots. Horizontal moves (pans, side dollies) cover less ground in 9:16, so keep them short and let the subject move toward or away from the lens instead.
- **Grade:** deep blacks, saturated reds, cyan-blue highlights, light film grain, subtle flares on the stage lights.

### 2.10 Base negative prompt (append shot-specific items)

> text, letters, captions, subtitles, watermark, logos, brand logos, sponsor logos, real sports team logos, human characters, human hands, extra limbs, extra fingers, fused paws, duplicate characters, deformed ears, missing ear stitches, scar on wrong ear, changing jersey number, photorealistic humans, horizontal letterbox, black bars, low resolution, smeared motion, flicker, morphing faces, jitter

If the Higgsfield model has no negative-prompt field (check in Higgsfield), add a final sentence to the prompt: "Avoid: no text, no logos, no humans, no extra limbs, no flicker, no black bars."

**No text inside generations.** The logos, tagline, cards and labels are all added in the edit.

---

## 3. Shot list (13 shots, exactly 60.0s, 9:16 master)

"Gen" is what to render (5s or 10s); "Use" is the trim that goes into the cut. **I2V** means a keyframe is made with the Rook character (or an approved Vale/Hollis reference) and then animated. **T2V** means text-to-video. Everything is 9:16 at draft resolution and 24 fps (check in Higgsfield which frame rates are available).

| # | Timecode | Use | Gen | Mode | One line |
|---|---|---|---|---|---|
| 1 | 0:00.0–0:02.0 | 2.0s | reuse #11 | — | HOOK: slow-mo dunk from under the rim |
| 2 | 0:02.0–0:07.0 | 5.0s | 5s | I2V | The Roots at dusk; crane up the tiered city |
| 3 | 0:07.0–0:12.0 | 5.0s | 5s | I2V | Close-up of the scarred ear; Rook looks up at the Summit |
| 4 | 0:12.0–0:17.0 | 5.0s | 5s | I2V | Coach Hollis steps into the streetlight and passes the ball |
| 5 | 0:17.0–0:20.5 | 3.5s | 5s | I2V | Rain sprint up the stair-ramps |
| 6 | 0:20.5–0:24.0 | 3.5s | 5s | I2V | Night dribble drill; Hollis clicks the stopwatch |
| 7 | 0:24.0–0:29.0 | 5.0s | 5s | I2V | Vale walks out of the tunnel in ice-blue light |
| 8 | 0:29.0–0:34.0 | 5.0s | 5s | T2V | Arena reveal: jumbotron down to court (BEAT DROP) |
| 9 | 0:34.0–0:38.0 | 4.0s | 5s | I2V | Tip-off |
| 10 | 0:38.0–0:44.0 | 6.0s | 10s | I2V | Low tracking crossover; the defender stumbles |
| 11 | 0:44.0–0:50.0 | 6.0s | 10s | I2V | Slow-mo dunk over Vale; buzzer |
| 12 | 0:50.0–0:54.0 | 4.0s | 5s | I2V | Embers line up behind Rook |
| 13 | 0:54.0–1:00.0 | 6.0s | 10s | I2V | Rook points up; BUNNYVERSE title, BUNNYGANG end card |

**Total used:** 60.0s. **Total per pass:** 12 video renders (about 75s) plus about 12 keyframe stills. Plan for 2–3 draft variations per shot. A variation should start by changing the keyframe, which is cheaper than re-rolling video.

---

### Shot 1 — HOOK — 0:00.0–0:02.0 (2.0s)

- **Description:** a flash-forward to the climax. The camera is under the rim looking straight up. Rook fills the centre of the frame in mid-air and slams the ball through. At 0:01.6 the frame flashes white and hard-cuts to the Roots.
- **Vertical framing:** the hoop sits at the upper-middle of the frame (around y=400–700) and Rook's body runs down the centre column.
- **Source:** **trim the peak 2s of Shot 11 (no extra render).** Only if Shot 11 has no clean peak, make this as its own 5s I2V clip.
- **Keyframe prompt (image, fallback only):**
  > Extreme low-angle view from directly beneath a basketball hoop looking straight up. ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, fierce focused expression, lean athletic build, wearing a black basketball jersey with red trim and a red number 18 outlined in white, black shorts with red side panels and white piping, black wristbands with red and white stripes, red-and-black unbranded high-top sneakers, hangs in mid-air above the rim with the ball raised. Giant jumbotron and deep red stage lights through haze behind, cool blue rim light on his fur. Vertical 9:16 frame, subject centered, generous headroom, key action in the middle of the frame, lower quarter of frame kept to simple background. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, volumetric haze, shallow depth of field, rich contrast.
- **Video prompt (fallback only):**
  > Slow motion. ROOK, the tan rabbit with the stitched right ear in the black number 18 jersey with red trim, slams the basketball down through the net, which whips upward, his ears and fur rippling. Camera: static extreme low angle from beneath the hoop, 18mm lens. Deep red stage lights through haze, cool blue rim light. Vertical 9:16, subject centered. Premium stylized 3D feature-animation look, cinematic lighting, rich contrast.
- **Negative:** base negative + `camera shake, blurry ball, multiple balls`
- **On-screen text:** AI label 0:00–0:03 (Section 4.3).

### Shot 2 — 0:02.0–0:07.0 (5.0s)

- **Description:** the Roots at dusk. Rook shoots alone on a cracked court and the ball rattles through the chain net. The camera cranes up past the hoop and the fence to show the city's tiers climbing the cliff, with the red crown-shaped arena glowing at the top. This shot works best vertically.
- **Vertical framing:** it starts with Rook full-body in the centre, the hoop in the upper third. It ends with the city filling the frame and the arena near the top (around y=300).
- **Camera:** crane up with a tilt up, 24mm. Use a crane-up preset if available (check in Higgsfield).
- **Mode:** I2V from a keyframe of the opening framing. If the model supports an end frame, a second keyframe of the city can lock the ending (check in Higgsfield).
- **Keyframe prompt:**
  > Dusk on a cracked outdoor street basketball court at the bottom of a vertical city. ROOK, an anthropomorphic rabbit basketball player: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, lean athletic build, wearing a faded charcoal hoodie with sleeves pushed up, black shorts, black wristbands with red and white stripes, worn red-and-black unbranded high-top sneakers, stands alone mid-shot releasing a jump shot toward a chain-net hoop. Chain-link fence, amber streetlights, teal dusk sky, glowing tiered burrow-towers rising above. Vertical 9:16 frame, subject centered full body, generous headroom, lower quarter of frame kept to empty cracked court. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, light haze, rich contrast.
- **Video prompt:**
  > ROOK, the tan rabbit with the stitched right ear in a charcoal hoodie and striped black wristbands, finishes his jump shot and the ball rattles through the chain-net hoop. Camera: crane up and tilt up, rising past the hoop and the chain-link fence to reveal Warren City: glowing burrow-towers carved in tiers up a giant cliff, bridges and stair-ramps between levels, warm windows, and a crown-shaped glass arena glowing red at the very top. Amber streetlights, teal dusk sky. Vertical 9:16, smooth rising move. Premium stylized 3D feature-animation look, cinematic lighting, light haze, rich contrast.
- **Negative:** base negative + `daylight, crowds on the street court, cars, readable signs`
- **On-screen text:** the AI label continues to 0:03. Card **"FROM THE ROOTS"** 0:04.0–0:06.5, centre of the safe band (around y=1150–1300).

### Shot 3 — 0:07.0–0:12.0 (5.0s)

- **Description:** a close-up of the stitched ear. Focus moves to Rook's eyes as he looks up. The arena's red glow reflects in his eyes, and his breath shows in the cool air.
- **Vertical framing:** his head and ears fill the upper two-thirds, with the ear tip near y=300. The ball at his hip sits low in the frame.
- **Camera:** slow dolly in, 85mm, with focus shifting from ear to eyes. A slow push-in preset works if available.
- **Mode:** I2V. This is the strongest identity close-up, so use the Rook character reference at full strength.
- **Keyframe prompt:**
  > Close-up portrait at dusk, 85mm lens. ROOK, an anthropomorphic rabbit basketball player: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, lean athletic build, wearing a faded charcoal hoodie with sleeves pushed up and black wristbands with red and white stripes, holds a worn basketball at his hip, head tilted slightly upward. Amber streetlight key, teal dusk fill, shallow depth of field. Vertical 9:16 frame, head and ears centered in the upper two-thirds, generous headroom above the ear tips. Premium stylized 3D feature-animation look, soft fur with fine strand detail and subsurface scattering, cinematic lighting, rich contrast.
- **Video prompt:**
  > ROOK, the tan rabbit with the pink cross-stitched scar on his right ear, slowly lifts his gaze toward a distant glowing red arena high above. Focus racks from the stitched scar on his ear to his determined amber eyes, which reflect tiny red lights. Faint breath vapor in cool air. Camera: slow dolly in, 85mm lens. Vertical 9:16, subject centered. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, shallow depth of field.
- **Negative:** base negative + `smiling, wink, open mouth talking`
- **On-screen text:** caption of VO line 2 only.

### Shot 4 — 0:12.0–0:17.0 (5.0s)

- **Description:** Coach Hollis steps from shadow into the streetlight and chest-passes the ball toward the camera. Rook's paws catch it as they enter the bottom of the frame.
- **Vertical framing:** Hollis is framed from the waist up in the centre with headroom for his lop ears. The catch happens at around y=1300, inside the safe band.
- **Camera:** static medium shot with subtle handheld, 35mm.
- **Mode:** I2V from a Hollis keyframe made with the approved Hollis reference.
- **Keyframe prompt:**
  > Night on a cracked outdoor street basketball court with chain-link fence. COACH HOLLIS, an old anthropomorphic lop-eared rabbit: grizzled grey-brown fur, long drooping lop ears, white whiskers, heavy brows, round wire glasses, worn burgundy cardigan over a faded T-shirt, silver whistle on a cord, stands half in shadow at the edge of a pool of amber streetlight, holding a basketball, studying the viewer. Teal night fill, light haze, 35mm lens. Vertical 9:16 frame, waist-up, subject centered, generous headroom. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, shallow depth of field, rich contrast.
- **Video prompt:**
  > COACH HOLLIS, the old grey-brown lop-eared rabbit in wire glasses and a burgundy cardigan, steps forward fully into the amber streetlight, pauses, then firmly chest-passes the basketball toward the lens. Tan furry rabbit paws wearing black wristbands with red and white stripes rise into the lower frame and catch it. Camera: static, subtle handheld, 35mm lens. Vertical 9:16, subject centered. Premium stylized 3D feature-animation look, cinematic lighting, light haze.
- **Negative:** base negative + `young coach, cane, sunglasses, broad smile`
- **On-screen text:** caption of Hollis's VO line.

### Shot 5 — 0:17.0–0:20.5 (3.5s)

- **Description:** montage 1. Rook sprints up wet zig-zag stair-ramps between city tiers in the rain, splashing through neon reflections, and the camera rises with him.
- **Vertical framing:** the zig-zag ramp runs up the frame diagonally. Rook stays in the centre third as he climbs toward the top.
- **Camera:** rising tracking shot from behind and below, 24mm.
- **Mode:** I2V. The back view hides his face, so the keyframe matters for the ear scar and wristbands.
- **Gen:** 5s. **Trim:** use 0.5s–4.0s, cutting on a footfall.
- **Keyframe prompt:**
  > Night, heavy rain, view from below and behind. ROOK, an anthropomorphic rabbit basketball player: tan-golden fur, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, lean athletic build, wearing a faded charcoal hoodie with sleeves pushed up, black shorts, black wristbands with red and white stripes, worn red-and-black unbranded high-top sneakers, mid-stride sprinting up wet stone stair-ramps that zig-zag up between tiers of a vertical city of glowing burrow-towers. Red and teal neon reflections in puddles, rain streaks in the light. Vertical 9:16 frame, subject centered, ramps climbing toward the top of frame. Premium stylized 3D feature-animation look, wet fur with fine strand detail, cinematic lighting, volumetric haze, rich contrast.
- **Video prompt:**
  > ROOK, the tan rabbit with the stitched right ear in a charcoal hoodie, sprints hard up the wet zig-zag stair-ramps, feet splashing through neon reflections, rain streaking. Camera: tracking from behind and below, rising with him, 24mm lens, energetic. Vertical 9:16, subject centered. Premium stylized 3D feature-animation look, wet fur, cinematic lighting, volumetric haze.
- **Negative:** base negative + `umbrella, cars, readable neon signs`
- **On-screen text:** none.

### Shot 6 — 0:20.5–0:24.0 (3.5s)

- **Description:** montage 2. On the Roots court at night, Rook runs a fast between-the-legs dribble drill while sweat flies off his fur. Out of focus behind him, Hollis clicks his stopwatch.
- **Vertical framing:** Rook is full body in the centre, the cones run toward the camera rather than across the frame, and Hollis stands blurred in the upper background.
- **Camera:** low dolly back as Rook advances toward the lens, 35mm. This replaces the side dolly, which wastes space in 9:16.
- **Mode:** I2V.
- **Gen:** 5s. **Trim:** use 1.0s–4.5s.
- **Keyframe prompt:**
  > Low angle at night on a cracked outdoor street basketball court under amber streetlights. ROOK, an anthropomorphic rabbit basketball player: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, lean athletic build, wearing a faded charcoal hoodie with sleeves pushed up, black shorts, black wristbands with red and white stripes, worn red-and-black unbranded high-top sneakers, dribbling low between his legs at the start of a line of orange cones that leads toward the viewer. In soft focus behind him, COACH HOLLIS, an old lop-eared rabbit with grizzled grey-brown fur, round wire glasses and a burgundy cardigan, holds a stopwatch. Vertical 9:16 frame, subject centered full body, generous headroom. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, shallow depth of field, rich contrast.
- **Video prompt:**
  > ROOK, the tan rabbit with the stitched right ear in a charcoal hoodie and striped wristbands, attacks the line of cones toward the camera with a lightning between-the-legs dribble, sweat droplets flying off his fur in the streetlight. Behind him, COACH HOLLIS, the old lop-eared rabbit, clicks his stopwatch. Camera: low dolly back, 35mm lens. Vertical 9:16, subject centered. Premium stylized 3D feature-animation look, cinematic lighting, shallow depth of field.
- **Negative:** base negative + `multiple basketballs, ball passing through body`
- **On-screen text:** caption of Rook's VO reply.

### Shot 7 — 0:24.0–0:29.0 (5.0s)

- **Description:** cut to cold blue. Vale walks out of the players' tunnel toward camera, backlit, with his teammates silhouetted behind him. He stops and tilts his head slightly, unimpressed.
- **Vertical framing:** the tunnel is a symmetric vertical rectangle. Vale is centred from the knees up when he stops, with his ear tips around y=300.
- **Camera:** slow dolly back, 50mm.
- **Mode:** I2V from the approved Vale reference.
- **Keyframe prompt:**
  > Symmetric view down a concrete players' tunnel leading to a bright arena. VALE, a rival anthropomorphic hare basketball captain: silver-white fur, long ears with black tips, pale ice-blue eyes, tall and broad-shouldered, calm cold expression, wearing a white jersey with ice-blue trim and an ice-blue number 1, white shorts with ice-blue side stripes, ice-blue unbranded high-top sneakers, walking toward the viewer, strong ice-blue backlight and haze, teammates in matching white kits as silhouettes behind him. Vertical 9:16 frame, subject centered, generous headroom above the ear tips. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, volumetric haze, rich contrast.
- **Video prompt:**
  > VALE, the tall silver-white hare with black-tipped ears in the white number 1 jersey with ice-blue trim, walks slowly toward camera out of the hazy ice-blue tunnel light, stops, and tilts his head slightly, unimpressed. Silhouetted teammates behind him. Camera: slow dolly back, 50mm lens. Vertical 9:16, subject centered. Premium stylized 3D feature-animation look, cinematic lighting, volumetric haze.
- **Negative:** base negative + `grey fur, brown fur, white gloves, smiling, red lighting`
- **On-screen text:** card **"TO THE SUMMIT"** 0:25.0–0:28.0. The optional name tag "VALE · #1" waits until names are locked.

### Shot 8 — 0:29.0–0:34.0 (5.0s) — BEAT DROP at 0:29.0

- **Description:** matches the teaser opener, rebuilt for vertical. The camera starts tight on the four-sided jumbotron and cranes down through the red light beams to the packed arena and the court, where both teams take their positions.
- **Vertical framing:** the jumbotron fills the upper half at the start. At the end, centre court fills the middle with tiers of crowd above.
- **Camera:** crane down with a tilt down, 24mm.
- **Mode:** **T2V.** No character needs to be recognized here. If the kits drift from black-and-red versus white-and-ice-blue, redo it as I2V from a keyframe.
- **Video prompt:**
  > Grand establishing shot inside a packed indoor pro basketball arena full of anthropomorphic rabbit fans. Camera: starts on a giant four-sided jumbotron with blank glowing screens, then cranes down and tilts down through deep red stage-light beams and haze to reveal a glossy red-lacquered court with glowing blue boundary lines, where two teams take positions: rabbits in black jerseys with red trim, and silver-white hares in white jerseys with ice-blue trim. Cool blue rim light, crowd camera flashes, epic scale, 24mm lens. Vertical 9:16 frame, centered composition. Premium stylized 3D feature-animation look, cinematic lighting, volumetric haze, rich contrast.
- **Negative:** base negative + `readable scoreboard numbers, empty seats, daylight, rabbit-head emblem, logo on jumbotron`
- **On-screen text:** none. Let the drop land.

### Shot 9 — 0:34.0–0:38.0 (4.0s)

- **Description:** tip-off at centre court. Rook and Vale leap for the jump ball and Rook taps it away first.
- **Vertical framing:** a low angle looking up, with both players stacked in the centre column and the ball at the top-middle (around y=350).
- **Camera:** low angle with a slight dolly in, 24mm.
- **Mode:** I2V. The keyframe has both characters, so use the Rook character plus the Vale reference.
- **Gen:** 5s. **Trim:** use 0.5s–4.5s.
- **Keyframe prompt:**
  > Low angle at center court of a packed indoor arena, glossy red-lacquered court with glowing blue lines, deep red stage lights through haze, cool blue rim light. ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, wearing a black jersey with red trim and a red number 18 outlined in white, black shorts with red side panels, black wristbands with red and white stripes, crouched for a jump ball facing VALE, a tall silver-white hare with black-tipped ears in a white jersey with ice-blue trim and an ice-blue number 1. A basketball hangs in the air above them. Vertical 9:16 frame, both players centered, ball near the top. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, volumetric haze, rich contrast.
- **Video prompt:**
  > ROOK, the tan rabbit number 18 with the stitched right ear, and VALE, the silver-white hare number 1, leap for the tip-off. Rook reaches higher and taps the ball away first. Camera: low angle, slight dolly in, 24mm lens. Vertical 9:16, subjects centered. Premium stylized 3D feature-animation look, cinematic lighting, volumetric haze.
- **Negative:** base negative + `human referee, two balls, characters merging`
- **On-screen text:** none.

### Shot 10 — 0:38.0–0:44.0 (6.0s)

- **Description:** matches the teaser crossover. A low dynamic tracking shot follows Rook's crossover; the defender bites hard and stumbles while Rook blows past.
- **Vertical framing:** Rook drives toward and past the lens rather than across the frame. The ball stays in the centre at around y=900–1100. The defender can leave the frame at the side.
- **Camera:** low tracking at ball height, 18mm, with a whip to follow at the end.
- **Mode:** I2V.
- **Gen:** 10s. **Trim:** use 2.0s–8.0s. If the model caps at 5s, make two clips and cut at the crossover.
- **Keyframe prompt:**
  > Low view at ball height on a glossy red-lacquered basketball court with glowing blue lines in a packed arena, deep red stage lights through haze, cool blue rim light. ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, confident smirk, lean athletic build, wearing a black basketball jersey with red trim and a red number 18 outlined in white, black shorts with red side panels and white piping, black wristbands with red and white stripes, red-and-black unbranded high-top sneakers, dribbling low toward the viewer, facing a silver-white hare defender with black-tipped ears in a white jersey with ice-blue trim who is crouched to guard him. Vertical 9:16 frame, Rook centered, generous headroom. Premium stylized 3D feature-animation look, cinematic lighting, volumetric haze, rich contrast.
- **Video prompt:**
  > ROOK, the tan rabbit number 18 with the stitched right ear, hits a lightning-fast crossover dribble. The silver-white hare defender lunges the wrong way and stumbles to the floor. Rook drives past toward the camera and the camera whips to follow him. Camera: low tracking shot at ball height, 18mm lens, motion blur on limbs. Vertical 9:16, Rook centered. Premium stylized 3D feature-animation look, cinematic lighting, volumetric haze.
- **Negative:** base negative + `ball stuck to paw, ball changing size, defender injured, blood`
- **On-screen text:** none.

### Shot 11 — 0:44.0–0:50.0 (6.0s) — dunk, buzzer at 0:48.5

- **Description:** matches the teaser dunk. Rook takes off and rises over Vale. The camera is under the rim, in slow motion. He hammers it down, the rim shakes, the buzzer sounds, and the crowd erupts.
- **Vertical framing:** this is the best moment in the trailer for vertical. The hoop is at the top-centre (y around 350–650), Rook rises up the centre column, and Vale's arm reaches in from the lower side.
- **Camera:** extreme low angle under the rim, 18mm, with a speed ramp from real time into slow motion at takeoff and back to real time on impact. Apply the ramp in the edit. Higgsfield may offer a slow-motion style; check in Higgsfield.
- **Mode:** I2V.
- **Gen:** 10s. **Trim:** use 1.5s–7.5s. Its peak 2s also becomes Shot 1. If the model caps at 5s, make two clips: takeoff, then a second clip from the takeoff clip's last frame for the slam.
- **Keyframe prompt:**
  > Extreme low angle from beneath a basketball hoop in a packed indoor arena, giant jumbotron with blank glowing screens and deep red stage lights through haze above, cool blue rim light. ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, fierce expression, lean athletic build, wearing a black basketball jersey with red trim and a red number 18 outlined in white, black shorts with red side panels and white piping, black wristbands with red and white stripes, red-and-black unbranded high-top sneakers, rising toward the rim with the ball cocked back, VALE, a tall silver-white hare with black-tipped ears in a white jersey with ice-blue trim and an ice-blue number 1, leaping to block from below. Vertical 9:16 frame, hoop top-center, Rook centered. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, volumetric haze, rich contrast.
- **Video prompt:**
  > Slow motion. ROOK, the tan rabbit number 18 with the stitched right ear, soars over VALE, the silver-white hare number 1, who leaps to block and misses. Rook slams the ball through the hoop, net whipping, rim shaking, crowd erupting in camera flashes. Camera: static extreme low angle from beneath the hoop, 18mm lens. Vertical 9:16, subject centered. Premium stylized 3D feature-animation look, cinematic lighting, volumetric haze, rich contrast.
- **Negative:** base negative + `ball missing the hoop, broken backboard, glass shards, readable scoreboard`
- **On-screen text:** none.

### Shot 12 — 0:50.0–0:54.0 (4.0s)

- **Description:** matches the teaser lineup, rebuilt for vertical. Rook walks toward the camera with Embers teammates falling in close behind him, stacked in depth rather than side by side. A Frostline player is blurred in the background.
- **Vertical framing:** Rook is centred, framed from the knees up. Teammates sit over each shoulder in depth.
- **Camera:** slow dolly back, 35mm, at chest height.
- **Mode:** I2V.
- **Gen:** 5s. **Trim:** use 0.5s–4.5s.
- **Keyframe prompt:**
  > On a glossy red-lacquered basketball court in a packed arena, hoop and deep red stage lights through haze behind, cool blue rim light. ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, confident smirk, wearing a black basketball jersey with red trim and a red number 18 outlined in white, black shorts with red side panels and white piping, black wristbands with red and white stripes, walking toward the viewer, three brown rabbit teammates in matching black jerseys with red trim close behind his shoulders in depth, a silver-white hare in a white jersey with ice-blue trim blurred far behind. Vertical 9:16 frame, Rook centered knees-up, generous headroom. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, shallow depth of field, rich contrast.
- **Video prompt:**
  > ROOK, the tan rabbit number 18 with the stitched right ear, walks toward camera with swagger as his three teammates in black and red jerseys fall in behind him, chests out. Camera: slow dolly back, 35mm lens, chest height. Vertical 9:16, Rook centered. Premium stylized 3D feature-animation look, cinematic lighting, shallow depth of field.
- **Negative:** base negative + `teammates with number 18, teammates with scarred ears, identical clones`
- **On-screen text:** caption "Watch me."

### Shot 13 — 0:54.0–1:00.0 (6.0s) — BUNNYVERSE title, BUNNYGANG end card

- **Description:** matches the teaser end frame. Rook raises one finger straight up and holds it while the crowd roars. The title and end card are composited in the edit.
- **Vertical framing:** Rook is framed chest-up in the lower-middle of the frame (head around y=900–1150), and his finger reaches up into clean dark space at y=300–700, where the logo sits.
- **Camera:** slow dolly in, 50mm.
- **Mode:** I2V. The teaser end frame is the best reference for the pose, so build the 9:16 keyframe from the Rook character with that pose.
- **Gen:** 10s. **Trim:** use 2.0s–8.0s. The point-up lands at about 0:54.5 in the cut and the hold covers both cards. If the model caps at 5s, use 5s and hold the last 1s as a freeze under the end card.
- **Keyframe prompt:**
  > Chest-up shot in a packed indoor arena, glowing hoop and deep red stage lights through haze far behind, cool blue rim light, cheering anthropomorphic rabbit fans out of focus. ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, confident smirk, lean athletic build, wearing a black basketball jersey with red trim and a red number 18 outlined in white, black wristbands with red and white stripes, looking at the viewer with his arm starting to rise. Vertical 9:16 frame, Rook centered in the lower-middle of frame, large clean dark space in the upper third. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, volumetric haze, shallow depth of field, rich contrast.
- **Video prompt:**
  > ROOK, the tan rabbit number 18 with the stitched right ear, slowly raises one index finger straight up toward the rafters and holds the pose, breathing hard, as the crowd roars behind him. Camera: slow dolly in, 50mm lens. Vertical 9:16, Rook centered low in frame, clean dark space in the upper third. Premium stylized 3D feature-animation look, cinematic lighting, volumetric haze, shallow depth of field.
- **Negative:** base negative + `two fingers, peace sign, fist, rude gesture, title text`
- **On-screen text:**
  - 0:55.0–0:58.0 **BUNNYVERSE** logo (founder's brush lettering, crown over the Y) at y=300–650, with the tagline **"BIGGER DREAMS. HIGHER LEVELS."** beneath it.
  - 0:58.0–1:00.0 **BUNNYGANG** end card: the wordmark in the same brush style at y=300–650, then **"Follow [HANDLE/LINK]"** and **"AI-generated animation"** at y=1150–1400.
  - The **BUNNYGANG lettering doesn't exist yet.** The founder should make it the same way the BUNNYVERSE lettering was made, so the two match. Don't rely on a video generator to render it in-shot.

---

## 4. Sound and text

### 4.1 Voiceover script (timed; VO choice still open)

The VO is sparse so the trailer works muted, and every line is captioned. If the founder chooses no VO, the captions and cards carry the story and the lines below become text only.

| Time | Speaker | Line |
|---|---|---|
| 0:03.0–0:06.0 | ROOK (low, close-mic) | "Down here, they tell you to keep your ears low." |
| 0:08.0–0:11.0 | ROOK | "Mine never listened." |
| 0:12.5–0:16.0 | HOLLIS (gravel, slow) | "Every level up costs something, kid. You ready to pay?" |
| 0:21.5–0:23.0 | ROOK (breathing hard) | "Every day." |
| 0:25.0–0:28.0 | VALE (quiet, cold) | "Nobody climbs this high from the Roots." |
| 0:29.0–0:44.0 | — | No VO. Music and crowd carry the arena section. |
| 0:50.5–0:53.0 | ROOK | "Watch me." |
| 0:55.0–0:58.0 | NARRATOR (optional, or ROOK) | "Bigger dreams. Higher levels." |

**Voice options:**
- A contracted voice actor, with a release on file (T&S gate).
- A licensed AI voice whose terms allow commercial use.
- No VO at all.

Don't clone or imitate any real person's voice.

### 4.2 Music and SFX direction

The founder made the teaser audio on Higgsfield. Media Studio hasn't heard it. If any of it is reused, the founder confirms which parts, and T&S confirms the plan's commercial-use terms (7.3, item 6). New music is original or licensed, with no sound-alikes of known tracks. It should be a hybrid score: 808 sub, trap hi-hats, brass/orchestral hits and choir pads, at about 140 BPM (half-time feel).

| Section | Time | Music | SFX |
|---|---|---|---|
| Hook | 0:00–0:02 | One massive brass and 808 hit on the dunk, then near-silence on the white flash at 0:01.6 | Rim clang, net whip, slow-mo whoosh |
| Roots | 0:02–0:17 | Solo felt piano, low sub drone, vinyl texture. Quiet and lonely. | Distant city hum, ball bounce echo, chain-net rattle (0:05), breath |
| Montage | 0:17–0:24 | Drums enter on the cut to Shot 5; hi-hats double at 0:20.5; riser from 0:22 | Rain, splashing footsteps, sneaker squeaks, stopwatch click (0:23.5) |
| Rival | 0:24–0:29 | Riser cuts to silence at 0:24.0; cold synth pad; reverse-cymbal swell into 0:29 | Echoing tunnel footsteps, crowd muffled through concrete |
| Arena | 0:29–0:38 | **BEAT DROP at 0:29.0** (full beat, brass stabs) | Crowd swell on the drop, PA reverb, whistle and ball toss at tip-off (0:35) |
| Action | 0:38–0:44 | Beat continues; 808 slide on the crossover | **Sneaker squeaks 0:39–0:41**, defender thud, crowd "OHHH" (0:42) |
| Dunk | 0:44–0:50 | Music cuts out at takeoff (0:45.0), leaving heartbeat and breath; **biggest hit on impact 0:46.5** | Rim shake, **buzzer at 0:48.5**, **crowd eruption 0:46.5–0:50** |
| Title / end | 0:50–1:00 | Choir and brass outro; hit on the BUNNYVERSE slam (0:55.0); second, lighter hit on BUNNYGANG (0:58.0); ring out | Crowd chant under, logo whooshes |

### 4.3 Text cards and labels (all added in the edit, 9:16 positions)

| Time | Text | Position (1080x1920) |
|---|---|---|
| 0:00–0:03 | **AI-generated animation** (small, white at 80% opacity) | Top-left inside the safe band, around x=200, y=240 |
| 0:03–0:58 | Captions for each line (white fill, black outline, static, no background pill) | y around 1150–1400 |
| 0:04.0–0:06.5 | **FROM THE ROOTS** | y around 1150–1300 |
| 0:25.0–0:28.0 | **TO THE SUMMIT** | y around 1150–1300 |
| 0:55.0–0:58.0 | **BUNNYVERSE** logo and **BIGGER DREAMS. HIGHER LEVELS.** | y around 300–750 |
| 0:58.0–1:00 | **BUNNYGANG** · **Follow [HANDLE/LINK]** · **AI-generated animation** | Wordmark y around 300–650; text y around 1150–1400 |

T&S to confirm that "AI-generated animation" is the right label wording for this asset.

---

## 5. Formats: 9:16 master, 15s cutdown, optional 16:9

### 5.1 9:16 master (1080x1920): safe zones

- **Generate natively at 9:16.** Every keyframe and video prompt in Section 3 is written for a vertical frame. Don't crop from 16:9.
- **Safe zones** (cross-platform worst case for TikTok, Reels and Shorts):
  - Keep clear 220px at the top, 500px at the bottom, 180px on the left and 180px on the right.
  - All text and key action goes inside the **720x1200 band from x=180–900, y=220–1420**.
- **Typical positions:**
  - Logos and wordmarks: y about 300–650.
  - Cards and captions: y about 1150–1400.
  - Faces and ball: the middle of the band.
- **Bottom of the frame:** the lowest 500px is covered by the caption, music and CTA stack on all three apps. The vertical composition lock keeps that area to floor or background only.
- **Right edge:** the right 180px is covered by the like/comment/share rail. Keep Vale's arm in Shot 11 and the defender in Shot 10 entering from the **left** where possible.
- Check the final cut against a safe-zone overlay before posting, because app UIs change.

### 5.2 15s cutdown (9:16)

| Time | Source | Note |
|---|---|---|
| 0:00.0–0:02.0 | Shot 1 | Hook dunk with the AI label |
| 0:02.0–0:04.0 | Shot 3 (last 2s) | Scarred ear, looks up. Caption "FROM THE ROOTS" |
| 0:04.0–0:05.5 | Shot 6 (1.5s) | Drill, on the beat |
| 0:05.5–0:07.0 | Shot 7 (1.5s) | Vale's head tilt. Caption "TO THE SUMMIT" |
| 0:07.0–0:09.0 | Shot 10 (2s) | Crossover, with the beat drop at 0:07.0 |
| 0:09.0–0:12.0 | Shot 11 (3s) | Dunk and buzzer |
| 0:12.0–0:13.5 | Shot 13 | Point up with BUNNYVERSE and the tagline |
| 0:13.5–0:15.0 | Shot 13 hold | BUNNYGANG, "Follow [HANDLE/LINK]" and the AI label |

VO in the cutdown is only "Watch me." (0:08.5) and the tagline. Music uses the same hits, re-timed.

### 5.3 Optional 16:9 secondary cut (YouTube, X, web)

- A 16:9 crop from the 1080x1920 master would only be about 1080x608, which is too soft.
- **Option A (no extra spend):** place the 9:16 master in the centre of a 1920x1080 canvas over a blurred, darkened copy of itself. Move the cards and logo to 16:9 positions.
- **Option B (extra spend, needs founder approval):** re-generate the six key shots (2, 3, 8, 11, 13, plus 10) at 16:9. Make 16:9 keyframes with the same Rook character and change the composition line to "Horizontal 16:9 frame, rule-of-thirds, wide negative space". The remaining shots use the Option A treatment.
- In 16:9, the end card can sit the BUNNYVERSE logo and the BUNNYGANG wordmark side by side, or keep them sequential as in the master.

---

## 6. Posting copy (DRAFT)

**Caption:**
> From the Roots to the Summit. #18 is coming.
> BUNNYVERSE. Bigger dreams. Higher levels.
> Follow [HANDLE/LINK] and join the Bunnygang.
> AI-generated animation.

**Hashtags (8):** `#Bunnyverse #Bunnygang #AIAnimation #AIVideo #AIGenerated #3DAnimation #BasketballAnimation #Trailer`
(Don't use league, team or player hashtags.)

**Pinned comment CTA:**
> Rook or Vale? Pick a side. Follow [HANDLE/LINK] for Chapter 1.

On every platform, turn on the **AI / synthetic content toggle**: TikTok "AI-generated", Meta "AI info", YouTube "Altered or synthetic content". These are animated characters and probably exempt in places, but our rule is to label anyway.

---

## 7. Production checklist, gates and IP risks

### 7.1 Gates (in order)

1. [ ] **Founder answers the remaining open questions** (Section 8): names, rival redesign, VO, spend cap.
2. [ ] **T&S reviews this script** for the IP items in 7.3, and checks that the founder's Higgsfield plan allows commercial use, *before* any generation.
3. [ ] **Founder approves the Higgsfield budget** for the keyframe stills and the Vale and Hollis references, then approves those references.
4. [ ] **Founder approves the Higgsfield budget** for the draft video pass: 12 renders, about 75s, times the number of variations, with the model and resolution named. Nothing runs without this.
5. [ ] Draft pass at draft resolution, 9:16. Media Studio reviews **every clip end to end** for:
   - character drift (scar side, number 18, wristbands);
   - extra limbs or paws, flicker, stray text or logos, and any rabbit-head emblem;
   - anything important falling in the bottom 500px or the right 180px.

   Failed clips are regenerated only within the approved budget.
6. [ ] Rough cut with temp music. **The founder reviews the draft cut.**
7. [ ] **Founder approves final-resolution (HD) renders per clip.**
8. [ ] VO talent release or AI-voice licence on file, and music confirmed as founder-created on Higgsfield or licensed (**T&S**).
9. [ ] BUNNYGANG wordmark made by the founder. Final edit: labels, captions, safe-zone overlay check, exports for the 9:16 master and the 15s cutdown (plus the optional 16:9).
10. [ ] **T&S pre-publish verdict** (CLEAR / CLEAR WITH CHANGES / BLOCKED), then **the founder approves publishing.**
11. [ ] Publish with the platform AI toggles on and the on-screen label present.

### 7.2 Per-clip status

| Shot | Real person? / consent | Mask review | Keyframe | Draft video | HD | Publish |
|---|---|---|---|---|---|---|
| 1–13 | No real person on screen; N/A. VO talent consent **pending** VO decision | N/A (not a person-replacement job) | Not started: needs budget approval | Not started | Not approved | **DRAFT - not approved for publishing** |

### 7.3 IP and brand risks for Trust & Safety

1. **Comparison to a famous cartoon rabbit basketball film (highest risk).** Anthropomorphic rabbits playing pro basketball invite comparison to a well-known studio franchise. The teaser's grey rabbits in white/blue kits are the closest match.
   - *Proposed mitigation (founder decision pending):* redesign the rivals as silver-white hares with black ear tips.
   - Also: no white gloves, no catchphrases or carrot gags, and no studio or film names in prompts or copy.
2. **Red/black kit compared with a real NBA team.** A black jersey with red trim and red numbers on a red-themed court resembles a real NBA franchise's colour identity.
   - Don't copy any real team's striping, pinstripes, wordmark style or animal-head logo.
   - Consider an original Embers chest mark.
   - Prompts say "unbranded" and the negatives block team logos.
3. **Rabbit-head emblem on the teaser's jumbotron** (and possibly at centre court). A rabbit-head silhouette mark could be confused with a well-known adult-entertainment brand's rabbit logo.
   - Shot 8's negatives block it.
   - Any team or league marks should be designed on purpose, and T&S reviews them.
4. **BUNNYVERSE logo lettering (and the BUNNYGANG lettering still to be made):** founder-created on Higgsfield.
   - **T&S check:** confirm that the founder's Higgsfield plan grants commercial use, including use as a logo or trademark.
   - Separately, check that the crown-over-the-Y motif doesn't closely resemble an existing crown mark.
5. **The "Bunnyverse" and "Bunnygang" names.** No clearance search has been done on either. Run a trademark search and check social-handle availability before publishing, and before the founder fills in `[HANDLE/LINK]`.
6. **Teaser, Rook character and teaser audio:** founder-created on Higgsfield.
   - **T&S check:** confirm that the founder's Higgsfield plan grants commercial use of these outputs, and of new generations made from them.
   - Re-check if the plan or Higgsfield's terms change before publishing.
7. **Sneakers, sponsors, arena.** Keep everything unbranded. Check every frame for hallucinated swooshes, stripes and readable signage.
8. **Voice and music.** No real-person voice cloning. Any new music is founder-made on Higgsfield or licensed, with no sound-alikes.
9. **Disclosure.** T&S signs off on the "AI-generated animation" label wording.

---

## 8. Open questions for the founder (still unanswered)

1. **Names:** do you keep or replace the placeholders "Rook" (#18), "Vale" (#1), "Coach Hollis", the "Warren City Embers", the "Frostline Hares", "Warren City", "the Roots" and "the Summit"?
2. **Rival redesign:** do you accept moving the white/blue team from grey rabbits to silver-white hares with black ear tips, as an IP precaution?
3. **Voiceover:** do you want a voice actor, a licensed AI voice, or no VO (captions and cards only)?
4. **Higgsfield spend cap:** what is the cap for keyframes plus the draft video pass, how many variations per shot, and which Higgsfield video model and draft resolution?
5. **End card (new, small):** should BUNNYGANG follow the BUNNYVERSE title as written (0:55 title, 0:58 end card), or replace the BUNNYVERSE title entirely?
