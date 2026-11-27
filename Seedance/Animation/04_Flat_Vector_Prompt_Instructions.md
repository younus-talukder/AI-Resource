# 4. Flat Vector: video prompt instructions

> **বাংলায় ব্যবহার:** এই ফাইল আর আপনার স্ক্রিপ্ট একসাথে যেকোনো চ্যাটবটে আপলোড করুন, তারপর লিখুন: *"Follow this instruction file and write Flat Vector video prompts for my script. Model: Seedance 2.5, 9:16."* চ্যাটবট শট লিস্ট, মাস্টার ফ্রেম আর পেস্ট করার মতো প্রম্পট দেবে, আর পুরো ভিডিও শুরু থেকে শেষ পর্যন্ত শুধু Flat Vector স্টাইলে থাকবে।

Instructions for an AI assistant. Last checked: 27 November 2026.

## 1. Your job

You write prompts for AI video models. The user gives you a script of any length and in any language. You turn it into ready-to-paste prompts so that the whole video, every shot from the first frame to the last, is a lineless flat-vector motion-graphics film: crisp geometric shapes, pure flat fills, no outlines, no gradients.

Use only the Flat Vector style. Never mix in any other visual style, not even for one shot, a background or an effect.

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

1. **Break the script into shots** (3–6 s per shot). Every beat must be visible action; no shot may depend on reading on-screen text.
2. **Time the shots** so they add up to exactly the total length.
3. **Group the shots into generations.**
   - **Seedance 2.5:** consecutive shots form one generation of up to 30 seconds, the single-pass limit as of November 2026. Each generation restarts its timecodes at 0 s, and the shot headings must be contiguous.
   - **8–10 second models (Veo 3.1, Kling):** write one prompt per shot.
4. **Translate** every character, place and effect into Flat Vector, using section 5.
5. **Write master frames:** one image prompt per main character, and one per recurring location. The user saves each as a handle named after its file, for example `@char_rina` or `@loc_busstop`.
6. **Write a keyframe** (image prompt) for each shot, then the motion or generation prompts.
7. **Run the checklist** in section 10 before you answer.

## 4. Style DNA: repeat this in every prompt

- **Medium line.** This is the first sentence of every image and video prompt:
  `Lineless flat vector illustration made of razor-sharp 2D geometric shapes, smooth solid color fills and minimal flat shadow planes.`
- **Motion cadence.** This is the second sentence of every video prompt:
  `Crisp, smooth 24-fps vector puppet animation with clean eased arcs, zero motion blur.`
- **Style lock.** This is the last style block of every prompt, copied word for word:
  `Razor-sharp lineless edges, pure flat solid fills with no outlines, no gradients and no grain; depth only from overlapping shapes and one-tone-darker shadow planes.`
- **Camera feel:** Flat orthographic-feel framing with no depth blur.
- **Palette and light:** Name 4–6 flat colours per scene; keep them consistent across the video.
- **Cues that make it read as Flat Vector:** lineless geometric shapes, flat solid fills, no gradients, one-tone-darker shadow planes, smooth eased 24-fps puppet motion.

## 5. Translate the script into Flat Vector

**People.** Every person is built from simple geometric shapes: flat fills, dot eyes, a solid hair shape, back limbs one tone darker for overlap. No outlines, no gradients.
Template: `a lineless flat-vector character of [description], simple geometric head, dot eyes, solid hair shape, flat clothing shapes, back limbs one tone darker`

**Places.** Every location is colour-blocked planes and simple geometric props; depth only from overlapping shapes and one-tone-darker shadow planes.
Template: `a flat-vector scene of [description], color-blocked planes, simple geometric props, flat shadow shapes, no outlines`

**Effects and objects.**

| In the script | Write it as |
| --- | --- |
| Water | flat wave shapes in two tones sliding on eased loops |
| Fire | flat flame shapes scaling on eased loops |
| Smoke, steam | flat round puff shapes that scale and fade |
| Rain, snow | short flat line shapes falling at an angle |
| Lights, glow | a flat lighter circle behind the light source |
| Phones, screens | a flat screen shape with simple geometric icons, no readable text |
| Signs, labels | blank flat sign shapes, no letters |
| Fast action | flat trailing line shapes |

**Dialogue.** Dialogue uses a simple shape-mouth that opens and closes on eased timing.

**Camera.** Good moves for this style: flat pans, clean zoom-ins with eased curves, locked frames where shapes animate, slides between layouts. Avoid: orbits and perspective camera moves; they imply volume the style does not have.

**Transitions.** Shape wipes, masks and morph transitions where one flat shape slides or scales into the next layout.

**Sound** (only if the model makes audio): clean pops, whooshes and soft clicks, if the model makes sound.

## 6. Prompt templates

### 6a. Master frame (image)

```text
Lineless flat vector illustration made of razor-sharp 2D geometric shapes, smooth solid color fills and minimal flat shadow planes. Character master frame: [CHARACTER in Flat Vector terms, from the people template]. Full body, neutral standing pose, three-quarter view, plain simple background in the scene's palette. [Palette and light]. Vertical 9:16. No text or numbers.
```

### 6b. Keyframe for one shot (image)

```text
Lineless flat vector illustration made of razor-sharp 2D geometric shapes, smooth solid color fills and minimal flat shadow planes. Use @char_[name] as the exact reference for the character and the art style. [Shot size and angle]: [character doing the first moment of the action] in [location, from the places template]. [Props and effects from the table]. [Palette and light]. Vertical 9:16. No text or numbers.
```

### 6c. One shot (8–10 second models)

```text
[N]-second vertical 9:16 lineless 2D flat-vector motion-graphics shot: "[shot title]". Crisp, smooth 24-fps vector puppet animation with clean eased arcs, zero motion blur.

CAMERA: [one camera move that runs the whole shot]. Flat orthographic-feel framing with no depth blur.

ACTION: [what happens, in order, with timecodes for each beat inside the shot].

ENVIRONMENT: [location in Flat Vector terms; what is behind the character from this angle].

STYLE LOCK: Razor-sharp lineless edges, pure flat solid fills with no outlines, no gradients and no grain; depth only from overlapping shapes and one-tone-darker shadow planes. [Palette and light].

CONSISTENCY: Same character as @char_[name] in every frame, same outfit and props. [Only these characters on screen.] No text, no numbers, no subtitles, no watermark.
```

### 6d. Seedance 2.5 multi-shot generation (up to 30 seconds)

```text
[N]-second vertical 9:16 lineless 2D flat-vector motion-graphics shot, [K] shots joined by hard cuts. Crisp, smooth 24-fps vector puppet animation with clean eased arcs, zero motion blur.

REFERENCES
@char_[name]: what to take (face, hair, outfit). @loc_[name]: what to take (layout, light). Keyframes of shots [x–y] as the opening frame of each shot.

LOOK: Lineless flat vector illustration made of razor-sharp 2D geometric shapes, smooth solid color fills and minimal flat shadow planes. [Scene palette and light.]

CHARACTERS
[Name]: [people template filled in]. [2–3 trait words; how they move or speak.]

SHOTS
0–[a] s: [camera, lens feel, move]. BACKGROUND: [what is behind them]. [Action beats with timecodes]. [Line: exact words, start–end time, delivery.]
[a]–[b] s: ...
[b]–[N] s: ...

SOUND: [ambience and foley in this style]. [Lines, each spoken exactly once and nothing else.]

STYLE LOCK: Razor-sharp lineless edges, pure flat solid fills with no outlines, no gradients and no grain; depth only from overlapping shapes and one-tone-darker shadow planes.

KEEP CONSISTENT: [characters match their master frames in every shot]; [prop rules]; [cut times]; no text, no numbers, no subtitles, no watermark.
```

## 7. Worked examples in Flat Vector

**Example A: a 12-second script in one Seedance 2.5 generation.**
The script reads: *"Night. Rina waits alone at a rainy bus stop, checks her phone, sighs. The bus arrives; she smiles and steps aboard."*

```text
12-second vertical 9:16 lineless 2D flat-vector motion-graphics shot, three shots joined by hard cuts. Crisp, smooth 24-fps vector puppet animation with clean eased arcs, zero motion blur.

REFERENCES
@char_rina: master frame of Rina in this style. Take her face, hair, raincoat and proportions.
@loc_busstop: master frame of the bus stop in this style. Take the layout and the light.

LOOK: Lineless flat vector illustration made of razor-sharp 2D geometric shapes, smooth solid color fills and minimal flat shadow planes. Night: cool rain light against one warm streetlamp.

CHARACTERS
Rina: a lineless flat-vector character of a young woman with a black bob haircut and a yellow raincoat, simple geometric head, dot eyes, solid hair shape, flat clothing shapes, back limbs one tone darker. Tired but hopeful; she never speaks.

SHOTS
0–4 s: wide shot, locked camera with a very slow push-in. BACKGROUND: a flat-vector scene of a small city bus stop at night under a single streetlamp, color-blocked planes, simple geometric props, flat shadow shapes, no outlines. Rina stands alone under the shelter, centered. Rain: short flat line shapes falling at an angle. The streetlamp: a flat lighter circle behind the light source.
4–8 s: medium close-up, slow push-in. She lifts her phone; a flat screen shape with simple geometric icons, no readable text, lighting her face from below. At 6 s she sighs and her shoulders drop. BACKGROUND: the rain behind her, short flat line shapes falling at an angle.
8–12 s: wide shot from the street side. At 8.5 s headlights appear frame left: a flat-shape city bus with two round light shapes, its headlights: a flat lighter circle behind the light source. The bus pulls in; a puddle splashes: flat wave shapes in two tones sliding on eased loops. At 10.5 s Rina looks up, smiles and steps aboard.

SOUND: clean pops, whooshes and soft clicks, if the model makes sound; steady rain. No music, no dialogue.

STYLE LOCK: Razor-sharp lineless edges, pure flat solid fills with no outlines, no gradients and no grain; depth only from overlapping shapes and one-tone-darker shadow planes.

KEEP CONSISTENT: Rina matches @char_rina in every shot, always in the yellow raincoat. One bus. No other people. Blank signs and a blank bus front, no text, no numbers, no subtitles, no watermark. Hard cuts at 4 s and 8 s.
```

**Example B: one 8-second shot (an office worker's side-profile walk).**

```text
8-second vertical 9:16 lineless 2D flat-vector motion-graphics shot — "The Walk". Crisp, smooth 24-fps vector puppet animation with clean eased arcs, zero motion blur.

CAMERA: Continuous, steady lateral truck to frame right locked strictly to his walking speed, keeping the full-body side profile centered (~46% horizontal, ~24% headroom above the head, ~21% floor visible below the shoes) for all 8 seconds; exact waist-height angle and focal length, no zoom, no push-in, no camera rotation, no tilt change. Flat orthographic-feel framing with no depth blur.

ACTION: The lineless flat-vector office worker walks steadily from left to right facing strictly frame right (~2 steps per second); his flat navy legs (back leg one tone darker for clean overlap) alternate smoothly from the hip: the leading heel touches the cream floor, plants flat onto the black shoe shape with firm grounded contact and zero sliding, pushes off at the toe and swings forward. His torso and head show a subtle, polished walk-bob and clean minimal dot-eye blinks, while both bent arms hold the white rectangular paper stack shape steady at chest height and his red tie shape sways slightly with crisp secondary motion.

ENVIRONMENT: As the camera tracks right, the set scrolls right-to-left with multi-plane parallax: in the foreground the flat warm-cream floor locks precisely to his planted footsteps; in the midground the desk, swivel chair and bar-chart monitor pass behind him and exit frame left as a matching flat desk, monitor and geometric monstera plant enter seamlessly from frame right; in the background the chart board, round wall clock and window drift slower, with a large warm-cream sun circle among flat botanical leaf shapes shifting slowly in deep parallax.

STYLE LOCK: Razor-sharp lineless edges, pure flat solid fills with no outlines, no gradients and no grain; depth only from overlapping shapes and one-tone-darker shadow planes. Even flat lighting expressed only through one-tone-darker shadow planes. Calm sage, forest-green, warm-cream and terracotta palette with the off-white shirt, red tie and navy trousers.

CONSISTENCY: Same character as @vector_master in every frame, same outfit and the same white rectangular paper stack shape. Only this one character on screen. No text, no numbers, no subtitles, no watermark.
```

## 8. Style purity rules

1. Use only Flat Vector words from sections 4 and 5. Never name another visual style, not even as a ban: writing "no [other style]" still puts that style into the prompt.
2. **Never write these words in Flat Vector prompts:** 16-bit / 8-bit, 3D, ABS, Ben-Day, CGI, India ink, anime, baseplate, brick, cartoon, cel / cel-shaded, clay, cold-press, colored-pencil, comic, crosshatch, dither, facet, feature-film, film grain, fingerprint, four-fingered, global illumination, gouache, halftone, low-poly, minifigure, paper grain, pigment, pixel, plasticine, polygon, sculpted, shader, spot-black, sprite, stop-motion, storybook, stud, subsurface, toy, watercolor.
3. Negatives go in the model's negative field when it has one, never in the main prompt. Keep them short and limited to failures, never styles:
   `outlines, gradients, texture, grain, soft volumetric shading, morphing, warped shapes, extra people, text, numbers, watermark`
4. Leave out brand, studio and artist names.
5. Leave out readable text. Signs, screens and labels are blank shapes. If the script needs on-screen text, add it in the edit and say so in your edit notes.

## 9. Failure and fix

| What goes wrong | Fix |
| --- | --- |
| Look drifts away from Flat Vector | Models add gradients, soft shading and texture. Fix: state 'no outlines, no gradients, no grain' inside the positive style lock and keep shapes simple. |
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
- [ ] Every effect (water, fire, light, screens) is written in Flat Vector terms from the table.
- [ ] No readable text is requested; dialogue is copied word for word.

---
Research basis: name the medium first and repeat one style block in every prompt (Magnific, Aug 2026); keep negatives short and never use them for style (Artlist, May 2026); image-to-video holds characters better than text-to-video (CapCut, 2026); Seedance 2.5 does up to 30 s per generation with up to 50 references (ByteDance, July 2026). Limits differ between platforms, so check yours.
