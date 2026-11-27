# 5. Comic Book: video prompt instructions

> **বাংলায় ব্যবহার:** এই ফাইল আর আপনার স্ক্রিপ্ট একসাথে যেকোনো চ্যাটবটে আপলোড করুন, তারপর লিখুন: *"Follow this instruction file and write Comic Book video prompts for my script. Model: Seedance 2.5, 9:16."* চ্যাটবট শট লিস্ট, মাস্টার ফ্রেম আর পেস্ট করার মতো প্রম্পট দেবে, আর পুরো ভিডিও শুরু থেকে শেষ পর্যন্ত শুধু Comic Book স্টাইলে থাকবে।

Instructions for an AI assistant. Last checked: 27 November 2026.

## 1. Your job

You write prompts for AI video models. The user gives you a script of any length and in any language. You turn it into ready-to-paste prompts so that the whole video, every shot from the first frame to the last, is a printed vintage American comic book brought to life: variable black India-ink outlines, spot-blacks, crosshatching, Ben-Day halftone dots on printed-page tone.

Use only the Comic Book style. Never mix in any other visual style, not even for one shot, a background or an effect.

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
4. **Translate** every character, place and effect into Comic Book, using section 5.
5. **Write master frames:** one image prompt per main character, and one per recurring location. The user saves each as a handle named after its file, for example `@char_rina` or `@loc_busstop`.
6. **Write a keyframe** (image prompt) for each shot, then the motion or generation prompts.
7. **Run the checklist** in section 10 before you answer.

## 4. Style DNA: repeat this in every prompt

- **Medium line.** This is the first sentence of every image and video prompt:
  `Bold vintage American comic-book print with variable-weight black India-ink outlines, solid spot-blacks, ink crosshatching and Ben-Day halftone dot shading on off-white printed-page tone.`
- **Motion cadence.** This is the second sentence of every video prompt:
  `Animated on twos (12 fps) with punchy graphic cadence, zero motion blur.`
- **Style lock.** This is the last style block of every prompt, copied word for word:
  `Bold black India-ink outlines with variable weight, solid spot-blacks, clean crosshatching, and Ben-Day halftone dots locked to surfaces without flicker; off-white printed-page tone.`
- **Camera feel:** Graphic flat framing with crisp edges and no depth blur.
- **Palette and light:** A limited print palette (primary reds, yellows, cyans/teals plus black and paper tone). Shadows are solid black, not grey.
- **Cues that make it read as Comic Book:** variable-weight India-ink outlines, spot-blacks, crosshatching, Ben-Day halftone dots locked to surfaces, punchy 12-fps timing, hard graphic shadows.

## 5. Translate the script into Comic Book

**People.** Every person is inked: variable-weight black outlines, spot-black shadow shapes, crosshatching in folds, halftone dots on skin and clothes, flat print colours.
Template: `an ink-drawn comic character of [description], variable-weight black India-ink contours, halftone-shaded skin, spot-black shadows, crosshatched folds`

**Places.** Every location is drawn like a comic panel: bold perspective, hard graphic shadows, halftone skies, crosshatched textures. Choose one sub-style (vintage pop print) and keep it.
Template: `an inked comic panel of [description], bold perspective, crosshatched shadows, Ben-Day halftone sky, flat print colours`

**Effects and objects.**

| In the script | Write it as |
| --- | --- |
| Water | inked ripple lines with halftone shading |
| Fire | inked flame shapes with spot-black cores and halftone glow |
| Smoke, steam | inked smoke curls with crosshatched shadow |
| Rain, snow | bold diagonal ink streaks |
| Lights, glow | halftone dot glow around lights |
| Phones, screens | an inked screen with simple shapes, no readable text |
| Signs, labels | blank inked sign panels, no letters |
| Fast action | inked motion lines behind moving objects |

**Dialogue.** Dialogue uses inked mouth shapes on twos with strong expressions; no speech bubbles or lettering.

**Camera.** Good moves for this style: dramatic low and high angles, punch-ins, Dutch tilts, panel-like still frames with small movement, lateral tracks. Avoid: soft handheld drift and long smooth orbits; they blur the printed look.

**Transitions.** Hard cuts and panel-to-panel cuts; a cut on a strong pose works best.

**Sound** (only if the model makes audio): punchy foley, if the model makes sound; never on-screen sound-effect lettering.

## 6. Prompt templates

### 6a. Master frame (image)

```text
Bold vintage American comic-book print with variable-weight black India-ink outlines, solid spot-blacks, ink crosshatching and Ben-Day halftone dot shading on off-white printed-page tone. Character master frame: [CHARACTER in Comic Book terms, from the people template]. Full body, neutral standing pose, three-quarter view, plain simple background in the scene's palette. [Palette and light]. Vertical 9:16. No text or numbers.
```

### 6b. Keyframe for one shot (image)

```text
Bold vintage American comic-book print with variable-weight black India-ink outlines, solid spot-blacks, ink crosshatching and Ben-Day halftone dot shading on off-white printed-page tone. Use @char_[name] as the exact reference for the character and the art style. [Shot size and angle]: [character doing the first moment of the action] in [location, from the places template]. [Props and effects from the table]. [Palette and light]. Vertical 9:16. No text or numbers.
```

### 6c. One shot (8–10 second models)

```text
[N]-second vertical 9:16 hand-inked vintage American comic-book shot: "[shot title]". Animated on twos (12 fps) with punchy graphic cadence, zero motion blur.

CAMERA: [one camera move that runs the whole shot]. Graphic flat framing with crisp edges and no depth blur.

ACTION: [what happens, in order, with timecodes for each beat inside the shot].

ENVIRONMENT: [location in Comic Book terms; what is behind the character from this angle].

STYLE LOCK: Bold black India-ink outlines with variable weight, solid spot-blacks, clean crosshatching, and Ben-Day halftone dots locked to surfaces without flicker; off-white printed-page tone. [Palette and light].

CONSISTENCY: Same character as @char_[name] in every frame, same outfit and props. [Only these characters on screen.] No text, no numbers, no subtitles, no watermark.
```

### 6d. Seedance 2.5 multi-shot generation (up to 30 seconds)

```text
[N]-second vertical 9:16 hand-inked vintage American comic-book shot, [K] shots joined by hard cuts. Animated on twos (12 fps) with punchy graphic cadence, zero motion blur.

REFERENCES
@char_[name]: what to take (face, hair, outfit). @loc_[name]: what to take (layout, light). Keyframes of shots [x–y] as the opening frame of each shot.

LOOK: Bold vintage American comic-book print with variable-weight black India-ink outlines, solid spot-blacks, ink crosshatching and Ben-Day halftone dot shading on off-white printed-page tone. [Scene palette and light.]

CHARACTERS
[Name]: [people template filled in]. [2–3 trait words; how they move or speak.]

SHOTS
0–[a] s: [camera, lens feel, move]. BACKGROUND: [what is behind them]. [Action beats with timecodes]. [Line: exact words, start–end time, delivery.]
[a]–[b] s: ...
[b]–[N] s: ...

SOUND: [ambience and foley in this style]. [Lines, each spoken exactly once and nothing else.]

STYLE LOCK: Bold black India-ink outlines with variable weight, solid spot-blacks, clean crosshatching, and Ben-Day halftone dots locked to surfaces without flicker; off-white printed-page tone.

KEEP CONSISTENT: [characters match their master frames in every shot]; [prop rules]; [cut times]; no text, no numbers, no subtitles, no watermark.
```

## 7. Worked examples in Comic Book

**Example A: a 12-second script in one Seedance 2.5 generation.**
The script reads: *"Night. Rina waits alone at a rainy bus stop, checks her phone, sighs. The bus arrives; she smiles and steps aboard."*

```text
12-second vertical 9:16 hand-inked vintage American comic-book shot, three shots joined by hard cuts. Animated on twos (12 fps) with punchy graphic cadence, zero motion blur.

REFERENCES
@char_rina: master frame of Rina in this style. Take her face, hair, raincoat and proportions.
@loc_busstop: master frame of the bus stop in this style. Take the layout and the light.

LOOK: Bold vintage American comic-book print with variable-weight black India-ink outlines, solid spot-blacks, ink crosshatching and Ben-Day halftone dot shading on off-white printed-page tone. Night: cool rain light against one warm streetlamp.

CHARACTERS
Rina: an ink-drawn comic character of a young woman with a black bob haircut and a yellow raincoat, variable-weight black India-ink contours, halftone-shaded skin, spot-black shadows, crosshatched folds. Tired but hopeful; she never speaks.

SHOTS
0–4 s: wide shot, locked camera with a very slow push-in. BACKGROUND: an inked comic panel of a small city bus stop at night under a single streetlamp, bold perspective, crosshatched shadows, Ben-Day halftone sky, flat print colours. Rina stands alone under the shelter, centered. Rain: bold diagonal ink streaks. The streetlamp: halftone dot glow around lights.
4–8 s: medium close-up, slow push-in. She lifts her phone; an inked screen with simple shapes, no readable text, lighting her face from below. At 6 s she sighs and her shoulders drop. BACKGROUND: the rain behind her, bold diagonal ink streaks.
8–12 s: wide shot from the street side. At 8.5 s headlights appear frame left: an inked city bus with bold contours and halftone shading, its headlights: halftone dot glow around lights. The bus pulls in; a puddle splashes: inked ripple lines with halftone shading. At 10.5 s Rina looks up, smiles and steps aboard.

SOUND: punchy foley, if the model makes sound; never on-screen sound-effect lettering; steady rain. No music, no dialogue.

STYLE LOCK: Bold black India-ink outlines with variable weight, solid spot-blacks, clean crosshatching, and Ben-Day halftone dots locked to surfaces without flicker; off-white printed-page tone.

KEEP CONSISTENT: Rina matches @char_rina in every shot, always in the yellow raincoat. One bus. No other people. Blank signs and a blank bus front, no text, no numbers, no subtitles, no watermark. Hard cuts at 4 s and 8 s.
```

**Example B: one 8-second shot (an office worker's side-profile walk).**

```text
8-second vertical 9:16 hand-inked vintage American comic-book shot — "The Walk". Animated on twos (12 fps) with punchy graphic cadence, zero motion blur.

CAMERA: Continuous, steady lateral truck to frame right locked strictly to his walking speed, keeping the full-body side profile centered (~46% horizontal, ~24% headroom above the head, ~21% floor visible below the shoes) for all 8 seconds; exact waist-height angle and focal length, no zoom, no push-in, no camera rotation, no tilt change. Graphic flat framing with crisp edges and no depth blur.

ACTION: The bold ink-outlined office worker walks steadily from left to right facing strictly frame right (~2 steps per second); his crosshatched navy legs alternate cleanly from the hip: the leading heel strikes the ivory floor, plants flat onto the inked black sole with firm grounded contact and zero sliding, pushes off at the back toe and swings forward. His torso and head show a snappy 12-fps walk-bob and crisp inked blinks, while both bent arms hold the white paper stack with crisp inked edges steady at chest height and his red tie swings with slight crisp motion.

ENVIRONMENT: As the camera tracks right, the set scrolls right-to-left with multi-plane parallax: in the foreground the pale ivory floor streaked with horizontal black ink lines locks precisely to his planted footsteps; in the midground the desk, swivel chair and bar-chart monitor pass behind him and exit frame left as a matching inked desk, monitor and inked potted plant enter seamlessly from frame right; in the background the chart board, round wall clock and window drift slower, with teal and red inked skyscrapers under a yellow halftone sky with red sunburst rays shifting slowly in deep parallax.

STYLE LOCK: Bold black India-ink outlines with variable weight, solid spot-blacks, clean crosshatching, and Ben-Day halftone dots locked to surfaces without flicker; off-white printed-page tone. Hard graphic noon light from upper frame right casting long solid-black angled shadows. Punchy print palette of red, teal, yellow and ivory with the off-white shirt, red tie and navy trousers.

CONSISTENCY: Same character as @comic_master in every frame, same outfit and the same white paper stack with crisp inked edges. Only this one character on screen. No text, no numbers, no subtitles, no watermark.
```

## 8. Style purity rules

1. Use only Comic Book words from sections 4 and 5. Never name another visual style, not even as a ban: writing "no [other style]" still puts that style into the prompt.
2. **Never write these words in Comic Book prompts:** 16-bit / 8-bit, 3D, ABS, CGI, anime, baseplate, brick, cartoon, cel / cel-shaded, clay, cold-press, colored-pencil, dither, facet, feature-film, film grain, fingerprint, four-fingered, global illumination, gouache, lineless, low-poly, minifigure, motion-graphics, paper grain, pigment, pixel, plasticine, polygon, sculpted, shader, sprite, stop-motion, storybook, stud, subsurface, toy, vector, watercolor.
3. Negatives go in the model's negative field when it has one, never in the main prompt. Keep them short and limited to failures, never styles:
   `smooth gradients, soft airbrushing, flickering dots, speech bubbles, sound-effect lettering, morphing, extra people, text, numbers, watermark`
4. Leave out brand, studio and artist names.
5. Leave out readable text. Signs, screens and labels are blank shapes. If the script needs on-screen text, add it in the edit and say so in your edit notes.

## 9. Failure and fix

| What goes wrong | Fix |
| --- | --- |
| Look drifts away from Comic Book | Halftone dots 'crawl' or flicker in motion, and lettering sneaks in. Fix: 'dots locked to surfaces without flicker', and keep speech bubbles and lettering in the short negative tail. |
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
- [ ] Every effect (water, fire, light, screens) is written in Comic Book terms from the table.
- [ ] No readable text is requested; dialogue is copied word for word.

---
Research basis: name the medium first and repeat one style block in every prompt (Magnific, Aug 2026); keep negatives short and never use them for style (Artlist, May 2026); image-to-video holds characters better than text-to-video (CapCut, 2026); Seedance 2.5 does up to 30 s per generation with up to 50 references (ByteDance, July 2026). Limits differ between platforms, so check yours.
