# 7. Cartoon: video prompt instructions

> **বাংলায় ব্যবহার:** এই ফাইল আর আপনার স্ক্রিপ্ট একসাথে যেকোনো চ্যাটবটে আপলোড করুন, তারপর লিখুন: *"Follow this instruction file and write Cartoon video prompts for my script. Model: Seedance 2.5, 9:16."* চ্যাটবট শট লিস্ট, মাস্টার ফ্রেম আর পেস্ট করার মতো প্রম্পট দেবে, আর পুরো ভিডিও শুরু থেকে শেষ পর্যন্ত শুধু Cartoon স্টাইলে থাকবে।

Instructions for an AI assistant. Last checked: 27 November 2026.

## 1. Your job

You write prompts for AI video models. The user gives you a script of any length and in any language. You turn it into ready-to-paste prompts so that the whole video, every shot from the first frame to the last, is a Western 2D TV cartoon: bold uniform black outlines, rounded simplified shapes, saturated flat paint fills with one shadow tone.

Use only the Cartoon style. Never mix in any other visual style, not even for one shot, a background or an effect.

## 2. Inputs and defaults

| Input | If the user does not give it |
| --- | --- |
| Script (any length, any language) | Required. If it is missing, ask for it. |
| Target model | Seedance 2.5 |
| Aspect ratio | 9:16 vertical |
| Total length | The timings in the script; otherwise a natural read of the script, rounded to whole seconds |
| Character, product or logo references | Design the characters from the script's descriptions |

Do not stall on missing details. State your assumptions in 2–4 lines at the top of your answer. Ask a question only when the story itself is unclear.

Write every prompt in English. Keep dialogue and voice-over lines exactly as written in the script, in their original language and word for word. Native audio in languages other than English can be uneven, so offer to put voice-over in the edit instead.

## 3. Workflow

1. **Break the script into shots** (2–6 s per shot). Every beat must be visible action; no shot may depend on reading on-screen text.
2. **Time the shots** so they add up to exactly the total length.
3. **Group the shots into generations.**
   - **Seedance 2.5:** consecutive shots form one generation of up to 30 seconds, the single-pass limit as of November 2026. Each generation restarts its timecodes at 0 s, and the shot headings must be contiguous.
   - **8–10 second models (Veo 3.1, Kling):** write one prompt per shot.
4. **Translate** every character, place and effect into Cartoon, using section 5.
5. **Write master frames:** one image prompt per main character, and one per recurring location. The user saves each as a handle named after its file, for example `@char_rina` or `@loc_busstop`.
6. **Write a keyframe** (image prompt) for each shot, then the motion or generation prompts.
7. **Run the checklist** in section 10 before you answer.

## 4. Style DNA: repeat this in every prompt

- **Medium line.** This is the first sentence of every image and video prompt:
  `Vibrant Western 2D TV cartoon still with bold uniform black outlines, simplified rounded shapes and saturated flat paint fills with one simple shadow tone.`
- **Motion cadence.** This is the second sentence of every video prompt:
  `Snappy digital ink-and-paint animation at 12 to 24 fps with bold uniform black outlines, zero motion blur.`
- **Style lock.** This is the last style block of every prompt, copied word for word:
  `Consistent thick uniform black outlines, saturated flat paint fills, one simple shadow tone; limbs keep a fixed length and solid volume.`
- **Camera feel:** Flat 2D layout, crisp edges throughout.
- **Palette and light:** Saturated, cheerful colour; name 4–6 colours per scene.
- **Cues that make it read as Cartoon:** thick uniform black outlines, saturated flat fills with one shadow tone, rounded simplified shapes, four-fingered hands, snappy bouncy timing.

## 5. Translate the script into Cartoon

**People.** Every person is a TV-cartoon character: bold uniform black outlines, rounded simplified shapes, big oval eyes, four-fingered hands, saturated flat fills with one shadow tone. Limbs keep a fixed length.
Template: `a 2D TV cartoon character of [description], bold uniform black outlines, rounded simplified shapes, big oval eyes, four-fingered hands, saturated flat fills`

**Places.** Every location has bold outlines, exaggerated perspective and simple shapes; backgrounds stay as clean as the characters.
Template: `a 2D TV cartoon background of [description], bold black outlines, simplified exaggerated perspective, saturated flat fills, one shadow tone`

**Effects and objects.**

| In the script | Write it as |
| --- | --- |
| Water | flat water with outlined highlight shapes |
| Fire | outlined flame shapes with flat fills |
| Smoke, steam | outlined round puffs |
| Rain, snow | short outlined rain dashes |
| Lights, glow | a flat lighter halo shape |
| Phones, screens | an outlined screen with simple shapes, no readable text |
| Signs, labels | blank outlined sign shapes, no letters |
| Fast action | outlined speed lines and dust puffs |

**Dialogue.** Dialogue uses snappy mouth shapes with big expressions and anticipation poses.

**Camera.** Good moves for this style: pans, zip pans, quick push-ins for gags, locked frames with snappy action. Avoid: orbits and slow realistic dolly moves; they imply volume.

**Transitions.** Hard cuts, smash cuts on gags, and pans to the next layout.

**Sound** (only if the model makes audio): cartoon foley: boings, pops, quick footsteps.

## 6. Prompt templates

### 6a. Master frame (image)

```text
Vibrant Western 2D TV cartoon still with bold uniform black outlines, simplified rounded shapes and saturated flat paint fills with one simple shadow tone. Character master frame: [CHARACTER in Cartoon terms, from the people template]. Full body, neutral standing pose, three-quarter view, plain simple background in the scene's palette. [Palette and light]. Vertical 9:16. No text or numbers.
```

### 6b. Keyframe for one shot (image)

```text
Vibrant Western 2D TV cartoon still with bold uniform black outlines, simplified rounded shapes and saturated flat paint fills with one simple shadow tone. Use @char_[name] as the exact reference for the character and the art style. [Shot size and angle]: [character doing the first moment of the action] in [location, from the places template]. [Props and effects from the table]. [Palette and light]. Vertical 9:16. No text or numbers.
```

### 6c. One shot (8–10 second models)

```text
[N]-second vertical 9:16 Western 2D TV cartoon shot: "[shot title]". Snappy digital ink-and-paint animation at 12 to 24 fps with bold uniform black outlines, zero motion blur.

CAMERA: [one camera move that runs the whole shot]. Flat 2D layout, crisp edges throughout.

ACTION: [what happens, in order, with timecodes for each beat inside the shot].

ENVIRONMENT: [location in Cartoon terms; what is behind the character from this angle].

STYLE LOCK: Consistent thick uniform black outlines, saturated flat paint fills, one simple shadow tone; limbs keep a fixed length and solid volume. [Palette and light].

CONSISTENCY: Same character as @char_[name] in every frame, same outfit and props. [Only these characters on screen.] No text, no numbers, no subtitles, no watermark.
```

### 6d. Seedance 2.5 multi-shot generation (up to 30 seconds)

```text
[N]-second vertical 9:16 Western 2D TV cartoon shot, [K] shots joined by hard cuts. Snappy digital ink-and-paint animation at 12 to 24 fps with bold uniform black outlines, zero motion blur.

REFERENCES
@char_[name]: what to take (face, hair, outfit). @loc_[name]: what to take (layout, light). Keyframes of shots [x–y] as the opening frame of each shot.

LOOK: Vibrant Western 2D TV cartoon still with bold uniform black outlines, simplified rounded shapes and saturated flat paint fills with one simple shadow tone. [Scene palette and light.]

CHARACTERS
[Name]: [people template filled in]. [2–3 trait words; how they move or speak.]

SHOTS
0–[a] s: [camera, lens feel, move]. BACKGROUND: [what is behind them]. [Action beats with timecodes]. [Line: exact words, start–end time, delivery.]
[a]–[b] s: ...
[b]–[N] s: ...

SOUND: [ambience and foley in this style]. [Lines, each spoken exactly once and nothing else.]

STYLE LOCK: Consistent thick uniform black outlines, saturated flat paint fills, one simple shadow tone; limbs keep a fixed length and solid volume.

KEEP CONSISTENT: [characters match their master frames in every shot]; [prop rules]; [cut times]; no text, no numbers, no subtitles, no watermark.
```

## 7. Worked examples in Cartoon

**Example A: a 12-second script in one Seedance 2.5 generation.**
The script reads: *"Night. Rina waits alone at a rainy bus stop, checks her phone, sighs. The bus arrives; she smiles and steps aboard."*

```text
12-second vertical 9:16 Western 2D TV cartoon shot, three shots joined by hard cuts. Snappy digital ink-and-paint animation at 12 to 24 fps with bold uniform black outlines, zero motion blur.

REFERENCES
@char_rina: master frame of Rina in this style. Take her face, hair, raincoat and proportions.
@loc_busstop: master frame of the bus stop in this style. Take the layout and the light.

LOOK: Vibrant Western 2D TV cartoon still with bold uniform black outlines, simplified rounded shapes and saturated flat paint fills with one simple shadow tone. Night: cool rain light against one warm streetlamp.

CHARACTERS
Rina: a 2D TV cartoon character of a young woman with a black bob haircut and a yellow raincoat, bold uniform black outlines, rounded simplified shapes, big oval eyes, four-fingered hands, saturated flat fills. Tired but hopeful; she never speaks.

SHOTS
0–4 s: wide shot, locked camera with a very slow push-in. BACKGROUND: a 2D TV cartoon background of a small city bus stop at night under a single streetlamp, bold black outlines, simplified exaggerated perspective, saturated flat fills, one shadow tone. Rina stands alone under the shelter, centered. Rain: short outlined rain dashes. The streetlamp: a flat lighter halo shape.
4–8 s: medium close-up, slow push-in. She lifts her phone; an outlined screen with simple shapes, no readable text, lighting her face from below. At 6 s she sighs and her shoulders drop. BACKGROUND: the rain behind her, short outlined rain dashes.
8–12 s: wide shot from the street side. At 8.5 s headlights appear frame left: a bouncy outlined city bus with big round headlights, its headlights: a flat lighter halo shape. The bus pulls in; a puddle splashes: flat water with outlined highlight shapes. At 10.5 s Rina looks up, smiles and steps aboard.

SOUND: cartoon foley: boings, pops, quick footsteps; steady rain. No music, no dialogue.

STYLE LOCK: Consistent thick uniform black outlines, saturated flat paint fills, one simple shadow tone; limbs keep a fixed length and solid volume.

KEEP CONSISTENT: Rina matches @char_rina in every shot, always in the yellow raincoat. One bus. No other people. Blank signs and a blank bus front, no text, no numbers, no subtitles, no watermark. Hard cuts at 4 s and 8 s.
```

**Example B: one 8-second shot (an office worker's side-profile walk).**

```text
8-second vertical 9:16 Western 2D TV cartoon shot — "The Walk". Snappy digital ink-and-paint animation at 12 to 24 fps with bold uniform black outlines, zero motion blur.

CAMERA: Continuous, steady lateral truck to frame right locked strictly to his walking speed, keeping the full-body side profile centered (~46% horizontal, ~24% headroom above the head, ~21% floor visible below the shoes) for all 8 seconds; exact waist-height angle and focal length, no zoom, no push-in, no camera rotation, no tilt change. Flat 2D layout, crisp edges throughout.

ACTION: The bold black-outlined cartoon office worker walks steadily from left to right facing strictly frame right (~2 steps per second); his rounded navy legs alternate cleanly from the hip: the leading heel hits the tangerine floor, plants flat onto the chunky black shoe over its oval shadow with zero sliding, pushes off and swings forward. His torso and head show a cheerful rhythmic bounce and crisp expressive blinks, while both bent arms hold the white cartoon paper stack steady at chest height and his red tie gives a lively little bounce.

ENVIRONMENT: As the camera tracks right, the set scrolls right-to-left with multi-plane parallax: in the foreground the bright tangerine floor locks precisely to his planted footsteps; in the midground the desk, swivel chair and bar-chart monitor pass behind him and exit frame left as another outlined desk, monitor and a cute potted saguaro cactus enter seamlessly from frame right; in the background the chart board, round wall clock and window drift slower, with purple desert mesas and saguaro cacti under a magenta-and-orange striped sunburst sky with a yellow sun shifting slowly in deep parallax.

STYLE LOCK: Consistent thick uniform black outlines, saturated flat paint fills, one simple shadow tone; limbs keep a fixed length and solid volume. Bright sunny light with simple one-tone shadows. Saturated violet, tangerine, lime and cyan palette with the off-white shirt, red tie and navy trousers.

CONSISTENCY: Same character as @cartoon_master in every frame, same outfit and the same white cartoon paper stack. Only this one character on screen. No text, no numbers, no subtitles, no watermark.
```

## 8. Style purity rules

1. Use only Cartoon words from sections 4 and 5. Never name another visual style, not even as a ban: writing "no [other style]" still puts that style into the prompt.
2. **Never write these words in Cartoon prompts:** 16-bit / 8-bit, 3D, ABS, Ben-Day, CGI, India ink, anime, baseplate, brick, cel / cel-shaded, clay, cold-press, colored-pencil, comic, crosshatch, dither, facet, feature-film, film grain, fingerprint, global illumination, gouache, halftone, lineless, low-poly, minifigure, motion-graphics, paper grain, pigment, pixel, plasticine, polygon, sculpted, shader, spot-black, sprite, stop-motion, storybook, stud, subsurface, toy, vector, watercolor.
3. Negatives go in the model's negative field when it has one, never in the main prompt. Keep them short and limited to failures, never styles:
   `soft gradients, painterly texture, thin wobbly lines, stretchy limbs, morphing, extra people, text, numbers, watermark`
4. Leave out brand, studio and artist names.
5. Leave out readable text. Signs, screens and labels are blank shapes. If the script needs on-screen text, add it in the edit and say so in your edit notes.

## 9. Failure and fix

| What goes wrong | Fix |
| --- | --- |
| Look drifts away from Cartoon | Shading creeps toward soft volume and limbs stretch. Fix: 'thick uniform black outlines', 'flat fills, one shadow tone', 'limbs keep a fixed length'. |
| Style drifts toward a generic realistic look mid-video | Repeat the medium line first and the STYLE LOCK last in every prompt; start every shot from an approved keyframe. |
| Character changes face, hair or outfit between shots | Attach the master frame to every generation; repeat the same character description word for word. |
| Shot list comes back merged into fewer cuts | Shorten the generation (fewer shots per prompt) or switch to one shot per prompt. |
| Readable text or garbled letters appear | Make signs and screens blank shapes in the prompt; add real text in the edit. |

## 10. What to send back to the user

1. **Assumptions:** 2–4 lines (model, aspect ratio, length, anything guessed).
2. **Shot list table:** # | time | script beat | shot size and camera | length.
3. **Master frame prompts:** one code block each.
4. **Per shot:** the keyframe prompt, then the motion prompt, or for Seedance 2.5 the generation prompt with its shots. Each prompt goes in its own code block so it is easy to copy.
5. **Negative field line:** one code block.
6. **Edit notes:** trims, where cuts land, voice-over or music, and any on-screen text to add in the edit.

**Checklist before answering:**
- [ ] Every prompt starts with the medium line and ends with the style lock.
- [ ] No word from the banned list appears anywhere.
- [ ] Shot times add up to the total; each Seedance generation is 30 s or less, with contiguous headings.
- [ ] Every character description is identical in every prompt and points to its @handle.
- [ ] Every effect (water, fire, light, screens) is written in Cartoon terms from the table.
- [ ] No readable text is requested; dialogue is copied word for word.

---
Research basis: name the medium first and repeat one style block in every prompt (Magnific, Aug 2026); keep negatives short and never use them for style (Artlist, May 2026); image-to-video holds characters better than text-to-video (CapCut, 2026); Seedance 2.5 does up to 30 s per generation with up to 50 references (ByteDance, July 2026). Limits differ between platforms, so check yours.
