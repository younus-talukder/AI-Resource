# 10. Toy Bricks: video prompt instructions

> **বাংলায় ব্যবহার:** এই ফাইল আর আপনার স্ক্রিপ্ট একসাথে যেকোনো চ্যাটবটে আপলোড করুন, তারপর লিখুন: *"Follow this instruction file and write Toy Bricks video prompts for my script. Model: Seedance 2.5, 9:16."* চ্যাটবট শট লিস্ট, মাস্টার ফ্রেম আর পেস্ট করার মতো প্রম্পট দেবে, আর পুরো ভিডিও শুরু থেকে শেষ পর্যন্ত শুধু Toy Bricks স্টাইলে থাকবে।

Instructions for an AI assistant. Last checked: 27 November 2026.

## 1. Your job

You write prompts for AI video models. The user gives you a script of any length and in any language. You turn it into ready-to-paste prompts so that the whole video, every shot from the first frame to the last, is a macro film of a miniature toy-brick world: glossy ABS plastic bricks and plates, studs, and articulated minifigures with printed faces.

Use only the Toy Bricks style. Never mix in any other visual style, not even for one shot, a background or an effect.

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

1. **Break the script into shots** (4–8 s per shot). Every beat must be visible action; no shot may depend on reading on-screen text.
2. **Time the shots** so they add up to exactly the total length.
3. **Group the shots into generations.**
   - **Seedance 2.5:** consecutive shots form one generation of up to 30 seconds, the single-pass limit as of November 2026. Each generation restarts its timecodes at 0 s, and the shot headings must be contiguous.
   - **8–10 second models (Veo 3.1, Kling):** write one prompt per shot.
4. **Translate** every character, place and effect into Toy Bricks, using section 5.
5. **Write master frames:** one image prompt per main character, and one per recurring location. The user saves each as a handle named after its file, for example `@char_rina` or `@loc_busstop`.
6. **Write a keyframe** (image prompt) for each shot, then the motion or generation prompts.
7. **Run the checklist** in section 10 before you answer.

## 4. Style DNA: repeat this in every prompt

- **Medium line.** This is the first sentence of every image and video prompt:
  `Macro photograph of a miniature toy-brick set built from glossy interlocking ABS plastic bricks and studded plates, with an articulated plastic minifigure that has a molded hairpiece, a printed face, C-shaped hands and blocky hinged legs.`
- **Motion cadence.** This is the second sentence of every video prompt:
  `Smooth 24-fps toy animation with crisp mechanical hinge articulation and shallow macro depth of field.`
- **Style lock.** This is the last style block of every prompt, copied word for word:
  `Glossy injection-molded ABS plastic sheen, crisp brick seams, raised cylindrical studs and rigid interlocking parts that move only at hinge points.`
- **Camera feel:** Macro tabletop lens at f/2.8 with shallow miniature depth of field.
- **Palette and light:** Bright toy colours (yellow, red, blue, green, white, black) with crisp specular highlights; daylight or practical-light tabletop lighting.
- **Cues that make it read as Toy Bricks:** glossy ABS plastic, studs and brick seams, minifigure anatomy (printed face, C-hands, hinged straight legs), macro lens with shallow depth of field, stiff mechanical motion.

## 5. Translate the script into Toy Bricks

**People.** Every person is a plastic minifigure: cylindrical head with printed face, molded hairpiece, printed clothes on the torso, C-shaped hands, straight hinged legs that never bend at the knee.
Template: `a glossy plastic toy minifigure of [description], cylindrical head with a printed face, molded hairpiece, printed clothing on a trapezoid torso, C-shaped hands, straight hinged legs`

**Places.** Every location is brick-built: plates, bricks, tiles, transparent pieces for glass, water and light, all glossy plastic with studs.
Template: `a miniature toy-brick set of [description], glossy plastic bricks and plates, raised studs, transparent pieces for glass and light, a green baseplate`

**Effects and objects.**

| In the script | Write it as |
| --- | --- |
| Water | transparent blue plastic plates and tiles |
| Fire | translucent orange and yellow flame pieces |
| Smoke, steam | translucent grey round pieces |
| Rain, snow | tiny transparent rods or droplet pieces |
| Lights, glow | transparent coloured pieces lit from inside |
| Phones, screens | a printed tile screen with simple shapes, no readable text |
| Signs, labels | blank printed tiles, no letters |
| Fast action | small transparent trail pieces |

**Dialogue.** Dialogue uses printed-face swaps between a few expressions; the head turns on its neck, the jaw never moves.

**Camera.** Good moves for this style: macro tabletop moves, low studs-level angles, slow orbits around the set, shallow depth of field. Avoid: moves that need human-like body bending.

**Transitions.** Hard cuts and brick-by-brick build or un-build transitions.

**Sound** (only if the model makes audio): plastic clicks, clacks and tiny footsteps on studs.

## 6. Prompt templates

### 6a. Master frame (image)

```text
Macro photograph of a miniature toy-brick set built from glossy interlocking ABS plastic bricks and studded plates, with an articulated plastic minifigure that has a molded hairpiece, a printed face, C-shaped hands and blocky hinged legs. Character master frame: [CHARACTER in Toy Bricks terms, from the people template]. Full body, neutral standing pose, three-quarter view, plain simple background in the scene's palette. [Palette and light]. Vertical 9:16. No text or numbers.
```

### 6b. Keyframe for one shot (image)

```text
Macro photograph of a miniature toy-brick set built from glossy interlocking ABS plastic bricks and studded plates, with an articulated plastic minifigure that has a molded hairpiece, a printed face, C-shaped hands and blocky hinged legs. Use @char_[name] as the exact reference for the character and the art style. [Shot size and angle]: [character doing the first moment of the action] in [location, from the places template]. [Props and effects from the table]. [Palette and light]. Vertical 9:16. No text or numbers.
```

### 6c. One shot (8–10 second models)

```text
[N]-second vertical 9:16 macro toy-brick miniature shot on a tabletop set: "[shot title]". Smooth 24-fps toy animation with crisp mechanical hinge articulation and shallow macro depth of field.

CAMERA: [one camera move that runs the whole shot]. Macro tabletop lens at f/2.8 with shallow miniature depth of field.

ACTION: [what happens, in order, with timecodes for each beat inside the shot].

ENVIRONMENT: [location in Toy Bricks terms; what is behind the character from this angle].

STYLE LOCK: Glossy injection-molded ABS plastic sheen, crisp brick seams, raised cylindrical studs and rigid interlocking parts that move only at hinge points. [Palette and light].

CONSISTENCY: Same character as @char_[name] in every frame, same outfit and props. [Only these characters on screen.] No text, no numbers, no subtitles, no watermark.
```

### 6d. Seedance 2.5 multi-shot generation (up to 30 seconds)

```text
[N]-second vertical 9:16 macro toy-brick miniature shot on a tabletop set, [K] shots joined by hard cuts. Smooth 24-fps toy animation with crisp mechanical hinge articulation and shallow macro depth of field.

REFERENCES
@char_[name]: what to take (face, hair, outfit). @loc_[name]: what to take (layout, light). Keyframes of shots [x–y] as the opening frame of each shot.

LOOK: Macro photograph of a miniature toy-brick set built from glossy interlocking ABS plastic bricks and studded plates, with an articulated plastic minifigure that has a molded hairpiece, a printed face, C-shaped hands and blocky hinged legs. [Scene palette and light.]

CHARACTERS
[Name]: [people template filled in]. [2–3 trait words; how they move or speak.]

SHOTS
0–[a] s: [camera, lens feel, move]. BACKGROUND: [what is behind them]. [Action beats with timecodes]. [Line: exact words, start–end time, delivery.]
[a]–[b] s: ...
[b]–[N] s: ...

SOUND: [ambience and foley in this style]. [Lines, each spoken exactly once and nothing else.]

STYLE LOCK: Glossy injection-molded ABS plastic sheen, crisp brick seams, raised cylindrical studs and rigid interlocking parts that move only at hinge points.

KEEP CONSISTENT: [characters match their master frames in every shot]; [prop rules]; [cut times]; no text, no numbers, no subtitles, no watermark.
```

## 7. Worked examples in Toy Bricks

**Example A: a 12-second script in one Seedance 2.5 generation.**
The script reads: *"Night. Rina waits alone at a rainy bus stop, checks her phone, sighs. The bus arrives; she smiles and steps aboard."*

```text
12-second vertical 9:16 macro toy-brick miniature shot on a tabletop set, three shots joined by hard cuts. Smooth 24-fps toy animation with crisp mechanical hinge articulation and shallow macro depth of field.

REFERENCES
@char_rina: master frame of Rina in this style. Take her face, hair, raincoat and proportions.
@loc_busstop: master frame of the bus stop in this style. Take the layout and the light.

LOOK: Macro photograph of a miniature toy-brick set built from glossy interlocking ABS plastic bricks and studded plates, with an articulated plastic minifigure that has a molded hairpiece, a printed face, C-shaped hands and blocky hinged legs. Night: cool rain light against one warm streetlamp.

CHARACTERS
Rina: a glossy plastic toy minifigure of a young woman with a black bob haircut and a yellow raincoat, cylindrical head with a printed face, molded hairpiece, printed clothing on a trapezoid torso, C-shaped hands, straight hinged legs. Tired but hopeful; she never speaks.

SHOTS
0–4 s: wide shot, locked camera with a very slow push-in. BACKGROUND: a miniature toy-brick set of a small city bus stop at night under a single streetlamp, glossy plastic bricks and plates, raised studs, transparent pieces for glass and light, a green baseplate. Rina stands alone under the shelter, centered. Rain: tiny transparent rods or droplet pieces. The streetlamp: transparent coloured pieces lit from inside.
4–8 s: medium close-up, slow push-in. She lifts her phone; a printed tile screen with simple shapes, no readable text, lighting her face from below. At 6 s she sighs and her shoulders drop. BACKGROUND: the rain behind her, tiny transparent rods or droplet pieces.
8–12 s: wide shot from the street side. At 8.5 s headlights appear frame left: a brick-built city bus on small black wheels with transparent yellow headlight pieces, its headlights: transparent coloured pieces lit from inside. The bus pulls in; a puddle splashes: transparent blue plastic plates and tiles. At 10.5 s Rina looks up, smiles and steps aboard.

SOUND: plastic clicks, clacks and tiny footsteps on studs; steady rain. No music, no dialogue.

STYLE LOCK: Glossy injection-molded ABS plastic sheen, crisp brick seams, raised cylindrical studs and rigid interlocking parts that move only at hinge points.

KEEP CONSISTENT: Rina matches @char_rina in every shot, always in the yellow raincoat. One bus. No other people. Blank signs and a blank bus front, no text, no numbers, no subtitles, no watermark. Hard cuts at 4 s and 8 s.
```

**Example B: one 8-second shot (an office worker's side-profile walk).**

```text
8-second vertical 9:16 macro toy-brick miniature shot on a tabletop set — "The Walk". Smooth 24-fps toy animation with crisp mechanical hinge articulation and shallow macro depth of field.

CAMERA: Continuous, steady lateral truck to frame right locked strictly to his walking speed, keeping the full-body side profile centered (~46% horizontal, ~24% headroom above the head, ~21% floor visible below the shoes) for all 8 seconds; exact waist-height angle and focal length, no zoom, no push-in, no camera rotation, no tilt change. Macro tabletop lens at f/2.8 with shallow miniature depth of field.

ACTION: The glossy plastic office-worker minifigure walks steadily from left to right facing strictly frame right (~2 steps per second); his rigid navy plastic legs pivot cleanly straight from the hip hinge with zero knee bending: the leading square black foot steps down, locks flat onto the studs with firm contact and zero sliding, pivots back and swings forward. His torso and head show a tiny crisp mechanical bob and printed-face blink swaps, while both bent arms hold the stack of white flat plastic tiles standing in for papers steady at chest height and his printed red tie stays locked to the torso.

ENVIRONMENT: As the camera tracks right, the set scrolls right-to-left with multi-plane parallax: in the foreground the green studded baseplate with glossy raised studs locks precisely to his planted footsteps; in the midground the desk, swivel chair and bar-chart monitor pass behind him and exit frame left as another brick-built desk, tile monitor and stacked green brick plant enter seamlessly from frame right; in the background the chart board, round wall clock and window drift slower, with red, blue and yellow modular toy-brick buildings with striped awnings and a stacked green brick tree shifting slowly in deep parallax.

STYLE LOCK: Glossy injection-molded ABS plastic sheen, crisp brick seams, raised cylindrical studs and rigid interlocking parts that move only at hinge points. Bright daylight with crisp specular highlights on glossy plastic. Primary yellow, blue, red and green with the off-white torso, printed red tie and navy legs.

CONSISTENCY: Same character as @toy_master in every frame, same outfit and the same stack of white flat plastic tiles standing in for papers. Only this one character on screen. No text, no numbers, no subtitles, no watermark.
```

## 8. Style purity rules

1. Use only Toy Bricks words from sections 4 and 5. Never name another visual style, not even as a ban: writing "no [other style]" still puts that style into the prompt.
2. **Never write these words in Toy Bricks prompts:** 16-bit / 8-bit, 3D, Ben-Day, CGI, India ink, anime, cartoon, cel / cel-shaded, clay, cold-press, colored-pencil, comic, crosshatch, dither, facet, feature-film, film grain, fingerprint, four-fingered, global illumination, gouache, halftone, lineless, low-poly, motion-graphics, paper grain, pigment, pixel, plasticine, polygon, sculpted, shader, spot-black, sprite, stop-motion, storybook, subsurface, vector, watercolor.
3. Negatives go in the model's negative field when it has one, never in the main prompt. Keep them short and limited to failures, never styles:
   `bendy limbs, rubbery flexing, melting, morphing, soft matte surfaces, extra minifigures, logos, text, numbers, watermark`
4. Leave out brand, studio and artist names.
5. Leave out readable text. Signs, screens and labels are blank shapes. If the script needs on-screen text, add it in the edit and say so in your edit notes.

## 9. Failure and fix

| What goes wrong | Fix |
| --- | --- |
| Look drifts away from Toy Bricks | Minifigure legs bend like a person's and plastic goes rubbery. Fix: 'legs pivot straight from the hip hinge, zero knee bending', 'rigid parts move only at hinges'. Use generic 'toy-brick' words, not a brand name. |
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
- [ ] Every effect (water, fire, light, screens) is written in Toy Bricks terms from the table.
- [ ] No readable text is requested; dialogue is copied word for word.

---
Research basis: name the medium first and repeat one style block in every prompt (Magnific, Aug 2026); keep negatives short and never use them for style (Artlist, May 2026); image-to-video holds characters better than text-to-video (CapCut, 2026); Seedance 2.5 does up to 30 s per generation with up to 50 references (ByteDance, July 2026). Limits differ between platforms, so check yours.
