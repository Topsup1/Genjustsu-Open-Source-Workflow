# BUNNYVERSE — 60s Social Trailer (AI video-generation script)

> **STATUS: DRAFT - not approved for publishing.**
> Owner: Head of Media Studio. Requested by the founder via Chief of Staff, 2026-11-28.
> Nothing has been generated, paid for, published or committed. Every clip below is at "script only".

**Visual reference:** the founder's 15s teaser (15.07s, 848x478, 16:9, 24 fps, stereo audio). Media Studio has **not** heard the teaser audio, so this document makes no claims about it.
Teaser beats: jumbotron establishing, wide court, tip-off, low tracking crossover, slow-mo dunk under the rim, team lineup, #18 points up, then the "BUNNYVERSE" brush logo with a crown over the Y and the tagline "BIGGER DREAMS. HIGHER LEVELS."

**Pipeline note:** this is a text/image-to-video job. It is **not** a Genjustsu person-replacement job, so the mask/face-mesh review gate does not apply. No real person's face appears. The consent gate still applies to any voice actor and any music artist (see Section 7).

---

## 1. Logline and shape

**Logline:** A scar-eared street baller from the bottom tier of a vertical rabbit city climbs, level by level, to the arena at the top, where the league's coldest captain is waiting.

**Working theme:** "Bigger dreams. Higher levels." taken literally. Warren City is built in tiers up a cliff. The street courts sit at the bottom (**the Roots**). The pro arena sits at the top (**the Summit**). The story moves upward.

**Three-act shape (60s):**

| Act | Time | Job |
|---|---|---|
| **Hook** | 0:00–0:02 | Flash-forward: under-the-rim slow-mo dunk by #18. Stops the scroll before any setup. |
| **Act 1: Roots** | 0:02–0:17 | Who he is and where he starts. The bottom of the city, the scarred ear, the arena glowing far above, the mentor. |
| **Act 2: Climb** | 0:17–0:38 | Training montage up the city's levels, the rival's introduction, the arena reveal (beat drop), tip-off. |
| **Act 3: Summit** | 0:38–1:00 | Crossover, buzzer-beater dunk over the rival, team lineup, points up, title and tagline, end card. |

---

## 2. Character and world bible (consistency locks)

Video generators keep no memory between clips. Paste the **lock text** for each character into every prompt where they appear, word for word, and don't paraphrase it. Each shot prompt in Section 3 already has the lock text written in.

**Recommended consistency method:** before generating any video, generate one **image reference sheet** per character (front, 3/4, side, back) in the style lock below. Then run every shot as **image-to-video** with that character's sheet or a first-frame still as the reference. The founder must approve these sheets first; they are the cheapest place to fix a design.

### 2.1 Style lock (every prompt)

> Premium stylized 3D feature-animation look, soft fur with fine strand detail and subsurface scattering, expressive cartoon proportions, cinematic lighting, volumetric haze, shallow depth of field, rich contrast.

Never name a real studio or film in the prompt ("Pixar", "Disney", "DreamWorks", "Space Jam"). Describe the look instead. Studio names are an IP and terms-of-service risk, and we could not use them in marketing copy anyway.

### 2.2 Hero: #18 "ROOK" (PLACEHOLDER NAME: founder to confirm)

- **Role:** a street baller from the Roots who now plays for the Warren City Embers (placeholder team name). Swagger on the outside, hunger underneath. He never stops looking up.
- **Lock text: body:**
  > ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, confident smirk, lean athletic build
- **Lock text: arena kit (matches the teaser):**
  > wearing a black basketball jersey with red trim and a red number 18 outlined in white, black shorts with red side panels and white piping, black wristbands with red and white stripes, red-and-black unbranded high-top sneakers
- **Lock text: Roots outfit:**
  > wearing a faded charcoal hoodie with sleeves pushed up, black shorts, the same black wristbands with red and white stripes, worn red-and-black unbranded high-top sneakers
- **Continuity rules:** the scar is always on **his right ear**, which is camera-left when he faces the camera, as in the teaser end frame. The number is always 18. He wears the wristbands in every outfit; they are his signature.
- **Signature gesture:** a single index finger pointed straight up, meaning "higher".

### 2.3 Rival captain: #1 "VALE" (PLACEHOLDER NAME)

- **Role:** captain of the Frostline Hares (placeholder), the white/blue team from the teaser. Born at the Summit and never had to climb. Calm, precise, contemptuous.
- **Lock text:**
  > VALE, a rival anthropomorphic hare basketball captain: silver-white fur, long ears with black tips, pale ice-blue eyes, tall and broad-shouldered, calm cold expression, wearing a white jersey with ice-blue trim and an ice-blue number 1, white shorts with ice-blue side stripes, ice-blue unbranded high-top sneakers
- **Design note (IP):** in the teaser the white/blue players are **grey rabbits**. A grey rabbit with a white muzzle in a white basketball kit sits close to a famous cartoon rabbit's basketball film. Vale and his teammates are deliberately **silver-white hares with black ear tips** to move away from that (see Section 7).

### 2.4 Mentor: "COACH HOLLIS" (PLACEHOLDER NAME)

- **Role:** a retired legend who once reached the Summit and came back down to run the Roots court. He speaks in short lines and holds a stopwatch.
- **Lock text:**
  > COACH HOLLIS, an old anthropomorphic lop-eared rabbit: grizzled grey-brown fur, long drooping lop ears, white whiskers, heavy brows, round wire glasses, worn burgundy cardigan over a faded T-shirt, silver whistle on a cord, stopwatch in paw

### 2.5 World

| Location | Lock text |
|---|---|
| **Warren City** | a vertical city of glowing burrow-towers carved in tiers up a giant cliff, bridges and stair-ramps between levels, warm windows, a crown-shaped glass arena glowing red at the very top |
| **The Roots (street court)** | a cracked outdoor street court at the bottom of Warren City, chain-link fence, chain-net hoop, amber streetlights, teal dusk sky, the tiered city glowing above |
| **The Summit Arena** | a packed indoor pro basketball arena full of rabbit fans, glossy red-lacquered court with glowing blue boundary lines, deep red stage lights raking down through haze, cool blue rim light, a giant four-sided jumbotron overhead |
| **Training route** | wet stone stair-ramps that zig-zag up between city tiers, neon-lit in rain |

Expansion hooks for later episodes (not in this cut): night markets on the middle tiers, a rooftop 1v1 "ladder" league where each win unlocks the next level, the Frostline training complex at the Summit.

### 2.6 Palette (hex)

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

### 2.7 Lens, lighting and camera language

- **Arena:** red key from above through haze, blue rim light separating characters from the crowd. Use 18–24mm low angles for action and 85mm for close-ups with creamy bokeh. Big moments get a slow-motion "high-frame-rate" feel. The jumbotron is a recurring light source.
- **Roots:** warm amber practicals with teal dusk fill, slightly handheld, 35mm. More grounded and quiet.
- **Movement:** the camera tracks low with the ball, cranes up for "levels" moments (the motif is **vertical movement: tilt and crane up**), and pushes in slowly on faces.
- **Grade:** deep blacks, saturated reds, cyan-blue highlights, light film grain, subtle anamorphic-style flares on the stage lights.

### 2.8 Base negative prompt (append shot-specific items)

> text, letters, captions, subtitles, watermark, logos, brand logos, sponsor logos, real sports team logos, human characters, human hands, extra limbs, extra fingers, fused paws, duplicate characters, deformed ears, missing ear stitches, scar on wrong ear, changing jersey number, photorealistic humans, low resolution, smeared motion, flicker, morphing faces, jitter

If the model has no negative-prompt field (several Seedance-class endpoints don't), add a final sentence to the prompt: "Avoid: no text, no logos, no humans, no extra limbs, no flicker."

**No text inside generations.** The logo, tagline, cards and labels are all added in the edit.

---

## 3. Shot list (13 shots, exactly 60.0s)

Generation lengths are 5s or 10s only. "Gen" is what to render; "Use" is the trim that goes into the cut. Unless stated otherwise, every prompt is for 16:9, 24 fps, at draft resolution.

| # | Timecode | Use | Gen | One line |
|---|---|---|---|---|
| 1 | 0:00.0–0:02.0 | 2.0s | reuse #11 (or 5s) | HOOK: slow-mo dunk from under the rim |
| 2 | 0:02.0–0:07.0 | 5.0s | 5s | The Roots at dusk; crane up the tiered city |
| 3 | 0:07.0–0:12.0 | 5.0s | 5s | Close-up of the scarred ear; Rook looks up at the Summit |
| 4 | 0:12.0–0:17.0 | 5.0s | 5s | Coach Hollis steps into the streetlight and tosses the ball |
| 5 | 0:17.0–0:20.5 | 3.5s | 5s | Rain sprint up the stair-ramps between tiers |
| 6 | 0:20.5–0:24.0 | 3.5s | 5s | Night dribble drill; Hollis clicks the stopwatch |
| 7 | 0:24.0–0:29.0 | 5.0s | 5s | Vale walks out of the tunnel in ice-blue light |
| 8 | 0:29.0–0:34.0 | 5.0s | 5s | Summit Arena reveal: jumbotron down to court (BEAT DROP) |
| 9 | 0:34.0–0:38.0 | 4.0s | 5s | Tip-off |
| 10 | 0:38.0–0:44.0 | 6.0s | 10s | Low tracking crossover; defender stumbles |
| 11 | 0:44.0–0:50.0 | 6.0s | 10s | Drive and slow-mo dunk over Vale; buzzer |
| 12 | 0:50.0–0:54.0 | 4.0s | 5s | Embers line up behind Rook |
| 13 | 0:54.0–1:00.0 | 6.0s | 10s | Rook points up; title, tagline, end card |

**Total used:** 60.0s. **Total generated per pass:** 75s across 12 renders (Shot 1 reuses Shot 11). Plan for 2–3 draft variations of each shot.

---

### Shot 1 — HOOK — 0:00.0–0:02.0 (2.0s)

- **Description:** a flash-forward to the climax. The camera is under the rim looking up as Rook hangs in the air and slams the ball through. At 0:01.6 the frame flashes white and hard-cuts to the Roots.
- **Camera:** static extreme low angle, 18mm, slow motion.
- **Source:** **trim Shot 11's peak frames (no extra generation).** Only if Shot 11 has no usable 2s peak, generate this prompt at 5s and trim to the best 2s.
- **Prompt:**
  > Extreme low-angle shot from directly beneath a basketball hoop looking up, slow motion. ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, fierce focused expression, lean athletic build, wearing a black basketball jersey with red trim and a red number 18 outlined in white, black shorts with red side panels and white piping, black wristbands with red and white stripes, red-and-black unbranded high-top sneakers, hangs in mid-air and slams the ball through the net, which whips upward. A giant jumbotron and deep red stage lights glow behind him through haze, cool blue rim light outlines his fur. Static camera, 18mm lens. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, volumetric haze, shallow depth of field, rich contrast, 16:9.
- **Negative:** base negative + `camera shake, blurry ball, multiple balls`
- **On-screen text:** AI label, top-left, 0:00–0:03 (see Section 4.3).

### Shot 2 — 0:02.0–0:07.0 (5.0s)

- **Description:** the Roots at dusk. Rook shoots alone on a cracked court and the ball rattles through the chain net. The camera cranes up past the fence to reveal the city's tiers climbing the cliff, with the red crown-shaped arena glowing at the top.
- **Camera:** crane up and tilt up, 24mm.
- **Gen:** 5s, use the full clip.
- **Prompt:**
  > Wide shot at dusk of a cracked outdoor street basketball court at the bottom of a vertical city. ROOK, an anthropomorphic rabbit basketball player: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, lean athletic build, wearing a faded charcoal hoodie with sleeves pushed up, black shorts, black wristbands with red and white stripes, worn red-and-black unbranded high-top sneakers, shoots alone and the ball rattles through a chain-net hoop. Chain-link fence, amber streetlights, teal dusk sky. The camera cranes up and tilts up past the fence to reveal Warren City: glowing burrow-towers carved in tiers up a giant cliff, bridges and stair-ramps between levels, warm windows, a crown-shaped glass arena glowing red at the very top. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, light haze, rich contrast, 16:9.
- **Negative:** base negative + `daylight, crowds on the street court, cars, human buildings signage`
- **On-screen text:** "AI-generated animation" label continues to 0:03. Card **"FROM THE ROOTS"** at 0:04.0–0:06.5, lower third inside the safe band.

### Shot 3 — 0:07.0–0:12.0 (5.0s)

- **Description:** a close-up of the stitched ear, which rack-focuses to Rook's eyes as he looks up. The arena's red glow reflects in his eyes, and he breathes out visible breath in the cool air.
- **Camera:** slow push-in, 85mm, rack focus from ear to eyes.
- **Gen:** 5s, use the full clip.
- **Prompt:**
  > Close-up at dusk, 85mm lens. ROOK, an anthropomorphic rabbit basketball player: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, lean athletic build, wearing a faded charcoal hoodie with sleeves pushed up and black wristbands with red and white stripes, holds a worn basketball against his hip and slowly looks up toward a distant glowing red arena high above. Focus racks from the stitched scar on his ear to his determined eyes, which reflect tiny red lights. Faint breath vapor in the cool air. Amber streetlight key, teal dusk fill, slow push-in. Premium stylized 3D feature-animation look, soft fur with fine strand detail and subsurface scattering, cinematic lighting, shallow depth of field, rich contrast, 16:9.
- **Negative:** base negative + `smiling, cartoon wink, open mouth talking`
- **On-screen text:** none (VO line 1 plays).

### Shot 4 — 0:12.0–0:17.0 (5.0s)

- **Description:** Coach Hollis steps from shadow into the streetlight and tosses a ball, chest pass, straight to camera. Rook's paws catch it as they enter frame.
- **Camera:** static medium shot, 35mm, slight handheld.
- **Gen:** 5s, use the full clip.
- **Prompt:**
  > Medium shot at night on a cracked outdoor street basketball court with chain-link fence. COACH HOLLIS, an old anthropomorphic lop-eared rabbit: grizzled grey-brown fur, long drooping lop ears, white whiskers, heavy brows, round wire glasses, worn burgundy cardigan over a faded T-shirt, silver whistle on a cord, steps out of shadow into a pool of amber streetlight, studies the camera for a beat, then firmly chest-passes a basketball toward the lens. Furry tan rabbit paws with black wristbands with red and white stripes enter frame and catch the ball. Teal night fill light, light haze, 35mm lens, subtle handheld. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, shallow depth of field, rich contrast, 16:9.
- **Negative:** base negative + `young coach, cane, sunglasses, smiling broadly`
- **On-screen text:** none (Hollis VO line).

### Shot 5 — 0:17.0–0:20.5 (3.5s)

- **Description:** montage 1. Rook sprints up wet zig-zag stair-ramps between city tiers in the rain, splashing through neon reflections, and the camera follows him upward.
- **Camera:** tracking from behind and below, rising, 24mm.
- **Gen:** 5s. **Trim:** use 0.5s–4.0s (cut on a footfall).
- **Prompt:**
  > Night, heavy rain. ROOK, an anthropomorphic rabbit basketball player: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, lean athletic build, wearing a faded charcoal hoodie with sleeves pushed up, black shorts, black wristbands with red and white stripes, worn red-and-black unbranded high-top sneakers, sprints up wet stone stair-ramps that zig-zag between tiers of a vertical city of glowing burrow-towers. Splashes in red and teal neon reflections, rain streaks in the light. Low tracking camera rises with him, 24mm lens, energetic. Premium stylized 3D feature-animation look, wet fur with fine strand detail, cinematic lighting, volumetric haze, rich contrast, 16:9.
- **Negative:** base negative + `umbrella, cars, readable neon signs`
- **On-screen text:** none.

### Shot 6 — 0:20.5–0:24.0 (3.5s)

- **Description:** montage 2. On the Roots court at night, Rook runs a fast between-the-legs dribble drill through cones while sweat flies off his fur. In the soft-focus background, Hollis clicks his stopwatch.
- **Camera:** low side dolly, 35mm.
- **Gen:** 5s. **Trim:** use 1.0s–4.5s.
- **Prompt:**
  > Low side dolly at night on a cracked outdoor street basketball court under amber streetlights. ROOK, an anthropomorphic rabbit basketball player: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, lean athletic build, wearing a faded charcoal hoodie with sleeves pushed up, black shorts, black wristbands with red and white stripes, worn red-and-black unbranded high-top sneakers, runs a fast between-the-legs dribble drill through orange cones, sweat droplets flying off his fur in the light. In soft focus behind him, COACH HOLLIS, an old lop-eared rabbit with grizzled grey-brown fur, round wire glasses and a burgundy cardigan, clicks a stopwatch. 35mm lens. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, shallow depth of field, rich contrast, 16:9.
- **Negative:** base negative + `multiple basketballs, ball passing through body`
- **On-screen text:** none. Rook's short VO reply.

### Shot 7 — 0:24.0–0:29.0 (5.0s)

- **Description:** cut to cold blue. Vale walks out of the players' tunnel toward camera, backlit, with his teammates behind him in silhouette. He stops and tilts his head slightly, unimpressed.
- **Camera:** slow dolly back, 50mm, symmetric framing.
- **Gen:** 5s, use the full clip.
- **Prompt:**
  > Symmetric medium-wide shot in a concrete players' tunnel leading to a bright arena. VALE, a rival anthropomorphic hare basketball captain: silver-white fur, long ears with black tips, pale ice-blue eyes, tall and broad-shouldered, calm cold expression, wearing a white jersey with ice-blue trim and an ice-blue number 1, white shorts with ice-blue side stripes, ice-blue unbranded high-top sneakers, walks slowly toward camera, strong ice-blue backlight and haze, teammates in matching white kits as silhouettes behind him. He stops and tilts his head slightly, unimpressed. Slow dolly back, 50mm lens. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, volumetric haze, shallow depth of field, rich contrast, 16:9.
- **Negative:** base negative + `grey fur, brown fur, white gloves, smiling, red lighting`
- **On-screen text:** card **"TO THE SUMMIT"** at 0:25.0–0:28.0. Optional small name tag "VALE · #1" (only once the founder locks names).

### Shot 8 — 0:29.0–0:34.0 (5.0s) — BEAT DROP at 0:29.0

- **Description:** matches the teaser opener. The camera starts on the four-sided jumbotron and cranes down through the red light beams to the packed arena and the court, where both teams take their positions.
- **Camera:** crane down and tilt down, 24mm.
- **Gen:** 5s, use the full clip.
- **Prompt:**
  > Grand establishing shot inside a packed indoor pro basketball arena full of anthropomorphic rabbit fans. The camera starts on a giant four-sided jumbotron with blank glowing screens, then cranes down and tilts down through deep red stage-light beams and haze to reveal a glossy red-lacquered court with glowing blue boundary lines. Two teams take positions: rabbits in black jerseys with red trim, and silver-white hares in white jerseys with ice-blue trim. Cool blue rim light, crowd camera flashes, epic scale. 24mm lens. Premium stylized 3D feature-animation look, cinematic lighting, volumetric haze, rich contrast, 16:9.
- **Negative:** base negative + `readable scoreboard numbers, empty seats, daylight, real arena`
- **On-screen text:** none. Let the drop land.

### Shot 9 — 0:34.0–0:38.0 (4.0s)

- **Description:** tip-off at center court. Rook and Vale leap for the jump ball and Rook taps it to a teammate.
- **Camera:** low wide angle from the sideline, slight push-in, 24mm.
- **Gen:** 5s. **Trim:** use 0.5s–4.5s.
- **Prompt:**
  > Low wide-angle sideline shot of a basketball tip-off at center court in a packed indoor arena with a glossy red-lacquered court and glowing blue lines, deep red stage lights through haze, cool blue rim light. ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, wearing a black jersey with red trim and a red number 18 outlined in white, black shorts with red side panels, black wristbands with red and white stripes, leaps against VALE, a tall silver-white hare with black-tipped ears in a white jersey with ice-blue trim and an ice-blue number 1. Rook taps the ball away first. Slight push-in, 24mm lens. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, volumetric haze, rich contrast, 16:9.
- **Negative:** base negative + `referee human, two balls, characters merging`
- **On-screen text:** none.

### Shot 10 — 0:38.0–0:44.0 (6.0s)

- **Description:** matches the teaser crossover. A low dynamic tracking shot follows Rook's crossover dribble; the defender bites hard and stumbles to the floor while Rook blows past.
- **Camera:** low tracking at ball height, 18mm, fast with a whip at the end.
- **Gen:** 10s. **Trim:** use 2.0s–8.0s (start just before the crossover and end as he clears the defender).
- **Prompt:**
  > Low dynamic tracking shot at ball height on a glossy red-lacquered basketball court with glowing blue lines in a packed arena, deep red stage lights through haze, cool blue rim light. ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, confident smirk, lean athletic build, wearing a black basketball jersey with red trim and a red number 18 outlined in white, black shorts with red side panels and white piping, black wristbands with red and white stripes, red-and-black unbranded high-top sneakers, hits a lightning-fast crossover dribble. A silver-white hare defender with black-tipped ears in a white jersey with ice-blue trim lunges the wrong way and stumbles to the floor. Rook blows past, the camera whips to follow. 18mm lens, motion blur on limbs. Premium stylized 3D feature-animation look, cinematic lighting, volumetric haze, rich contrast, 16:9.
- **Negative:** base negative + `ball stuck to paw, ball changing size, defender injured, blood`
- **On-screen text:** none.

### Shot 11 — 0:44.0–0:50.0 (6.0s) — dunk, buzzer at 0:48.5

- **Description:** matches the teaser dunk. Rook takes off from outside the paint and rises over Vale. The camera is under the rim, in slow motion. He hammers it down, the rim shakes, the buzzer sounds, and the crowd erupts.
- **Camera:** extreme low angle under the rim, 18mm, with a speed ramp from real time into slow motion at takeoff and back to real time on impact.
- **Gen:** 10s. **Trim:** use 1.5s–7.5s and apply the speed ramp in the edit. Its peak 2s also feeds Shot 1.
- **Prompt:**
  > Extreme low-angle shot from beneath the hoop in a packed indoor arena, giant jumbotron and deep red stage lights through haze above, cool blue rim light. ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, fierce expression, lean athletic build, wearing a black basketball jersey with red trim and a red number 18 outlined in white, black shorts with red side panels and white piping, black wristbands with red and white stripes, red-and-black unbranded high-top sneakers, takes off and soars over VALE, a tall silver-white hare with black-tipped ears in a white jersey with ice-blue trim and an ice-blue number 1, who leaps to block and misses. Slow motion as Rook slams the ball through, net whipping, rim shaking, crowd erupting in camera flashes. 18mm lens. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, volumetric haze, rich contrast, 16:9.
- **Negative:** base negative + `ball missing the hoop, broken backboard, glass shards, readable scoreboard`
- **On-screen text:** none.

### Shot 12 — 0:50.0–0:54.0 (4.0s)

- **Description:** matches the teaser lineup. Rook walks toward camera with three Embers teammates falling in beside him. A Frostline player stands in the background, out of focus.
- **Camera:** slow dolly back, 35mm, at chest height.
- **Gen:** 5s. **Trim:** use 0.5s–4.5s.
- **Prompt:**
  > Medium-wide shot on a glossy red-lacquered basketball court in a packed arena, hoop and deep red stage lights through haze behind, cool blue rim light. ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, confident smirk, wearing a black basketball jersey with red trim and a red number 18 outlined in white, black shorts with red side panels and white piping, black wristbands with red and white stripes, walks toward camera as three brown rabbit teammates in matching black jerseys with red trim fall in beside him, chests out. A silver-white hare in a white jersey with ice-blue trim stands blurred in the background. Slow dolly back, 35mm lens. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, shallow depth of field, rich contrast, 16:9.
- **Negative:** base negative + `teammates with number 18, teammates with scarred ears, identical clones`
- **On-screen text:** none.

### Shot 13 — 0:54.0–1:00.0 (6.0s) — title and end card

- **Description:** matches the teaser end frame. In a medium close-up, Rook raises one finger straight up and holds it while the crowd roars behind him. The logo and tagline are composited in the edit.
- **Camera:** slow push-in, 50mm. Leave the upper third clean for the logo.
- **Gen:** 10s. **Trim:** use 2.0s–8.0s (the point-up lands at about 0:54.5 in the cut and the hold covers the end card).
- **Prompt:**
  > Medium close-up in a packed indoor arena, glowing hoop and deep red stage lights through haze behind, cool blue rim light, cheering anthropomorphic rabbit fans out of focus. ROOK, an anthropomorphic rabbit basketball star: tan-golden fur, cream muzzle and chest, tall upright ears, his right ear torn with a pink scar closed by black cross-stitches, amber eyes, confident smirk, lean athletic build, wearing a black basketball jersey with red trim and a red number 18 outlined in white, black shorts with red side panels, black wristbands with red and white stripes, slowly raises one index finger straight up toward the rafters and holds the pose, breathing hard. Slow push-in, 50mm lens, clean dark negative space in the upper third of frame. Premium stylized 3D feature-animation look, soft fur with fine strand detail, cinematic lighting, volumetric haze, shallow depth of field, rich contrast, 16:9.
- **Negative:** base negative + `two fingers, peace sign, fist, rude gesture, title text`
- **On-screen text:**
  - 0:55.0–1:00.0 **BUNNYVERSE** logo (brush script, crown over the Y), using the existing teaser logo asset subject to the licence check in Section 7.
  - 0:56.5–1:00.0 tagline **"BIGGER DREAMS. HIGHER LEVELS."** (wide-tracked caps).
  - 0:58.0–1:00.0 end line **"COMING [DATE / PLATFORM: founder]"** plus the AI-generated label on the end card.

---

## 4. Sound and text

### 4.1 Voiceover script (timed)

The VO is sparse so the trailer still works muted. Every line is also captioned (Section 4.3).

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

**Voice source:** choose either a contracted voice actor (needs a consent/release on file, which is a T&S gate) or a stock AI voice whose terms allow commercial use. **Do not clone or imitate any real person's voice.** Don't use generator-native audio for VO; record or synthesize it separately and mix it in the edit.

### 4.2 Music and SFX direction

Use original or properly licensed music only, with no "sound-alike" of a known track. It should be a hybrid score: 808 sub, trap hi-hats, brass/orchestral hits and choir pads, at about 140 BPM (half-time feel). **The teaser's own audio has not been reviewed**, so before reusing any of it, find out what it is and who owns it.

| Section | Time | Music | SFX |
|---|---|---|---|
| Hook | 0:00–0:02 | One massive brass and 808 hit on the dunk, then a hard cut to near-silence on the white flash at 0:01.6 | Rim clang, net whip, a slow-mo whoosh |
| Roots | 0:02–0:17 | Solo felt piano with a low sub drone and vinyl texture. Quiet and lonely. | Distant city hum, ball bounce echo, chain-net rattle (0:05), breath |
| Montage | 0:17–0:24 | Drums enter on the cut to Shot 5; hi-hats double at 0:20.5; riser starts at 0:22 | Rain, footsteps splashing, sneaker squeaks, cone tap, stopwatch click (0:23.5) |
| Rival | 0:24–0:29 | Riser cuts to silence at 0:24.0, then a low cold synth pad and a single reversed-cymbal swell into 0:29 | Echoing tunnel footsteps, crowd muffled through concrete |
| Arena | 0:29–0:38 | **BEAT DROP at 0:29.0** (full beat, brass stabs) | Crowd swell up on the drop, PA reverb, whistle and ball toss at tip-off (0:35) |
| Action | 0:38–0:44 | Beat continues; 808 slide on the crossover | **Sneaker squeaks on the crossover (0:39–0:41)**, defender thud, crowd "OHHH" (0:42) |
| Dunk | 0:44–0:50 | Music cuts out at takeoff (0:45.0), leaving slow-mo heartbeat and breath, then the **biggest hit on impact (0:46.5)** | Rim shake, **buzzer at 0:48.5**, **crowd eruption swell 0:46.5–0:50** |
| Title | 0:50–1:00 | Choir and brass outro; final hit on the logo slam (0:55.0); ring out to 1:00 | Crowd chant under, logo whoosh, a single bass "boom" on the tagline |

### 4.3 Text cards and labels (all added in the edit)

| Time | Text | Placement |
|---|---|---|
| 0:00–0:03 | **AI-generated animation** (small, white at 80% opacity) | Top-left, inside the safe band |
| 0:03–0:58 | Burned-in captions for each VO line (white fill, black outline, static) | Lower-middle, inside the safe band |
| 0:04.0–0:06.5 | **FROM THE ROOTS** | Lower third |
| 0:25.0–0:28.0 | **TO THE SUMMIT** | Lower third |
| 0:55.0–1:00 | **BUNNYVERSE** logo | Upper third (Shot 13 leaves this space) |
| 0:56.5–1:00 | **BIGGER DREAMS. HIGHER LEVELS.** | Under the logo |
| 0:58.0–1:00 | **COMING [date/platform]** · **AI-generated animation** | Bottom of the safe band |

T&S's standard label wording ("AI-altered: person replaced with Genjustsu. Original audio.") is written for person-replacement clips and **does not fit** a fully generated animation. T&S should confirm "AI-generated animation" as the label for this asset.

---

## 5. Vertical 9:16 and 15s cutdown

### 5.1 Vertical (1080x1920) cut notes

- **Resolution:** a 9:16 centre crop from a 1080p 16:9 render gives only about 608x1080, which is soft when upscaled. **Recommendation:** after the founder picks the hero takes, re-generate the six key shots **natively at 9:16** (Shots 1/11, 3, 7, 10, 13, plus 2 for the vertical crane). Crop and reframe the rest, and accept the slight softness on 3.5–5s shots.
- **9:16 prompt change:** swap "16:9" for "vertical 9:16" and add "subject centred, full body in frame, headroom above for title".
- **Reframing per shot:**
  - Keep Rook's head and ball in the centre column.
  - Shot 2's crane is stronger in vertical, so make the city tiers fill the frame.
  - Shot 8 jumbotron: start on the jumbotron and end on centre court.
  - Shot 10: follow the ball, and accept the defender partly leaving frame.
  - Shot 11: under the rim with Rook centred and Vale's paw entering from the lower left.
  - Shot 13: the logo sits in the upper third and the point-up finger reaches into it.
- **Safe zones** (cross-platform worst case for TikTok, Reels and Shorts on 1080x1920):
  - Keep clear 220px at the top, 500px at the bottom, 180px on the left and 180px on the right.
  - All text and key action goes inside the **720x1200 band from y=220 to y=1420**.
  - Put the logo at about y=300–650 and captions at about y=1150–1400.
  - Check the cut against a safe-zone overlay before posting, because app UIs change.
- **Captions:** static white text with a black outline and no background pill, sized to fit the band.

### 5.2 15s cutdown

| Time | Source | Note |
|---|---|---|
| 0:00.0–0:02.0 | Shot 1 | Hook dunk with the AI label |
| 0:02.0–0:04.0 | Shot 3 (last 2s) | Scarred ear, looks up. Caption "FROM THE ROOTS" |
| 0:04.0–0:05.5 | Shot 6 (1.5s) | Drill, on the beat |
| 0:05.5–0:07.0 | Shot 7 (1.5s) | Vale's head tilt. Caption "TO THE SUMMIT" |
| 0:07.0–0:09.0 | Shot 10 (2s) | Crossover, with the beat drop at 0:07.0 |
| 0:09.0–0:12.0 | Shot 11 (3s) | Dunk and buzzer |
| 0:12.0–0:15.0 | Shot 13 (3s) | Point up, logo, tagline, "Coming [date]" and the AI label |

VO in the cutdown is only "Watch me." (0:08.5) and the tagline. Music uses the same hits, re-timed.

---

## 6. Posting copy (DRAFT)

**Caption:**
> From the Roots to the Summit. #18 is coming.
> BUNNYVERSE. Bigger dreams. Higher levels.
> AI-generated animation.

**Hashtags (8):** `#Bunnyverse #AIAnimation #AIVideo #AIGenerated #3DAnimation #AnimatedSeries #BasketballAnimation #Trailer`
(Don't use league, team or player hashtags.)

**Pinned comment CTA:**
> Rook or Vale? Pick a side 👇 Follow for Chapter 1. [Link: founder to confirm destination: tein.ai, a Bunnyverse page, or none]

(Drop the emoji if it doesn't fit the brand voice.)

On every platform, turn on the **AI / synthetic content toggle**: TikTok "AI-generated", Meta "AI info", YouTube "Altered or synthetic content". These are animated characters and probably exempt in places, but the TEIN rule is to label anyway.

---

## 7. Production checklist, gates and IP risks

### 7.1 Gates (in order)

1. [ ] **Founder confirms** the placeholder names, team names, release line and CTA destination (Section 8).
2. [ ] **T&S review of this script** for the IP items in 7.3 *before* any generation.
3. [ ] **Founder approves the paid image budget** for character sheets, then approves the sheets.
4. [ ] **Founder approves the paid video budget** for the draft pass (12 renders, about 75s, times the number of variations), naming the model and resolution. Nothing runs without this.
5. [ ] Draft pass at draft resolution. Media Studio reviews **every clip end to end** for character drift (scar side, number 18, wristbands), extra limbs or paws, flicker and any stray text or logos. Failed clips are regenerated only within the approved budget.
6. [ ] Rough cut with temp music. **The founder reviews the draft cut.**
7. [ ] **HD (1080p) only after explicit founder approval per clip.**
8. [ ] VO talent release / AI-voice licence and music licence on file (**T&S**).
9. [ ] Final edit: labels, captions, safe-zone check, 16:9 + 9:16 + 15s exports.
10. [ ] **T&S pre-publish verdict** (CLEAR / CLEAR WITH CHANGES / BLOCKED), then **the founder approves publishing.**
11. [ ] Publish with the platform AI toggles on and the on-screen label present.

### 7.2 Per-clip status

| Shot | Real person? / consent | Mask review | Draft | HD | Publish |
|---|---|---|---|---|---|
| 1–13 | No real person on screen; N/A. VO talent consent **pending** | N/A (not a Genjustsu replacement job) | Not started: needs budget approval | Not approved | **DRAFT - not approved for publishing** |

### 7.3 IP and brand risks for Trust & Safety

1. **Famous cartoon rabbit basketball film adjacency (highest risk).** Anthropomorphic rabbits playing pro basketball invite comparison to a well-known studio franchise. The teaser's **grey rabbits in white/blue kits** are the closest match. *Mitigation in this script:* rivals redesigned as silver-white hares with black ear tips, no white gloves, no catchphrases or carrot gags, and no studio or film names in prompts or copy.
2. **Red/black kit vs a real NBA team.** A black jersey with red trim and red numbers on a red-themed court resembles a real NBA franchise's colour identity. Colours alone are usually low risk, but **don't copy any real team's striping, pinstripes, wordmark style or animal-head logo**. Consider an original Embers mark (for example, an ember-tipped ear) on the chest. Prompts say "unbranded" and the negatives block team logos.
3. **Rabbit-head emblem in the teaser** (on the jumbotron and possibly at centre court). A rabbit-head silhouette mark can be confused with a well-known adult-entertainment brand's rabbit logo. T&S should check the teaser emblem, and the team marks should be designed originally rather than generated.
4. **"BUNNYVERSE" brush-script logo.** Identify the font or the source of the lettering. If it is a commercial font, confirm the licence covers logo and trademark use. If an AI tool generated it, a designer should redraw it so TEIN owns a clean asset. Also check that the crown-over-the-Y motif doesn't resemble an existing crown mark (watch, fast-food and sports-team crowns are common).
5. **The "Bunnyverse" name.** No clearance search has been done. Run a trademark and handle search before publishing.
6. **Teaser provenance.** Confirm which tool generated the teaser and that its terms allow commercial use and reuse of its frames as image references. Confirm who owns the teaser's audio.
7. **Sneakers, sponsors, arena.** Keep everything unbranded. Prompts block sponsor logos; check every frame for hallucinated swooshes, stripes and readable signage.
8. **Voice and music.** No real-person voice cloning. Use licensed or original music only, with no sound-alikes.
9. **Disclosure.** The label wording for fully generated animation needs T&S sign-off (Section 4.3).

---

## 8. Open questions for the founder

1. **Names:** do you keep or replace the placeholders "Rook" (#18), "Vale" (#1), "Coach Hollis", the "Warren City Embers", the "Frostline Hares", "Warren City", "the Roots" and "the Summit"?
2. **What Bunnyverse is:** is it a TEIN/Genjustsu showcase, a separate IP, or a series? This decides the CTA (tein.ai or a Bunnyverse page) and whether TEIN branding appears.
3. **Release line:** what goes on the end card ("Coming [date / platform]")?
4. **Rival redesign:** do you accept moving the white/blue team from grey rabbits to silver-white hares, as an IP precaution?
5. **Model and budget:** which generator (Seedance via Enhancor or another), what draft resolution, how many variations per shot, and what is the spend cap for the draft pass?
6. **Teaser assets:** which tool made the teaser, where does the logo lettering come from, and what is the teaser audio and who owns it?
7. **VO:** do you want a voice actor or a licensed AI voice, or no VO at all (text-card-only version)?
8. **Master format:** should the master be 16:9 with vertical re-generations (this plan), or vertical-first given that this is a social trailer?
