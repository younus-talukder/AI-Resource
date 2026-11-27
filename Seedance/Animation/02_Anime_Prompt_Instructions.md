# 2. Anime: video prompt instructions

> **বাংলায় ব্যবহার:** এই ফাইল আর আপনার স্ক্রিপ্ট একসাথে যেকোনো চ্যাটবটে আপলোড করুন, তারপর লিখুন: *"Follow this instruction file and write Anime video prompts for my script. Model: Seedance 2.5, 9:16."* চ্যাটবট শট লিস্ট, মাস্টার ফ্রেম আর পেস্ট করার মতো প্রম্পট দেবে, আর পুরো ভিডিও শুরু থেকে শেষ পর্যন্ত শুধু Anime স্টাইলে থাকবে।

Instructions for an AI assistant. Last checked: 27 November 2026.

## 1. Your job

You write prompts for AI video models. The user gives you a script of any length and in any language. You turn it into ready-to-paste prompts so that the whole video, every shot from the first frame to the last, is a hand-drawn Japanese 2D animated film: clean line art and two-tone cel shading on characters, painterly gouache backgrounds.

Use only the Anime style. Never mix in any other visual style, not even for one shot, a background or an effect.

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

1. **Break the script into shots** (3–8 s per shot). Every beat must be visible action; no shot may depend on reading on-screen text.
2. **Time the shots** so they add up to exactly the total length.
3. **Group the shots into generations.**
   - **Seedance 2.5:** consecutive shots form one generation of up to 30 seconds, the single-pass limit as of November 2026. Each generation restarts its timecodes at 0 s, and the shot headings must be contiguous.
   - **8–10 second models (Veo 3.1, Kling):** write one prompt per shot.
4. **Translate** every character, place and effect into Anime, using section 5.
5. **Write master frames:** one image prompt per main character, and one per recurring location. The user saves each as a handle named after its file, for example `@char_rina` or `@loc_busstop`.
6. **Write a keyframe** (image prompt) for each shot, then the motion or generation prompts.
7. **Run the checklist** in section 10 before you answer.

## 4. Style DNA: repeat this in every prompt

- **Medium line.** This is the first sentence of every image and video prompt:
  `Japanese 2D animated film still with fine dark-brown line art, crisp two-tone cel shading on the character and furniture, and painterly gouache background brushwork.`
- **Motion cadence.** This is the second sentence of every video prompt:
  `Hand-drawn character limited animation on twos (12 fps) over smooth 24-fps painted background pans, zero motion blur.`
- **Style lock.** This is the last style block of every prompt, copied word for word:
  `Fine dark-brown linework and crisp two-tone cel shading on the character and props; painterly gouache brushwork on backgrounds and sky; stable line weight from frame to frame.`
- **Camera feel:** Flat 2D layout with multiplane background layers; the character stays sharply lined in every frame.
- **Palette and light:** Clear, fresh colour with painted skies; shadows are a single cooler tone. Pick one light direction per scene and keep it.
- **Cues that make it read as Anime:** fine dark line art, two-tone cel shading, gouache-painted backgrounds, limited animation on twos over smooth 24-fps background pans, single-highlight eyes.

## 5. Translate the script into Anime

**People.** Every person is a hand-drawn character: clean fine line art, two-tone cel shading (one light, one shadow tone), large expressive eyes with one sharp highlight, hair drawn in solid clumps, simplified hands with five clearly drawn fingers.
Template: `a hand-drawn anime character: [description], drawn with clean fine dark linework, two-tone cel shading, expressive eyes with a single highlight, hair drawn in solid clumps`

**Places.** Every location is a painted background with gouache brushwork and rich painted skies; props and furniture that the characters touch get line art and cel shading like the characters.
Template: `a painted anime background of [description], gouache brushwork, detailed painted sky and light, flat cel-shaded props in front`

**Effects and objects.**

| In the script | Write it as |
| --- | --- |
| Water | painted water with crisp white cel highlights and drawn ripple lines |
| Fire | hand-drawn flame shapes with two-tone cel shading on twos |
| Smoke, steam | drawn smoke clumps with soft painted edges |
| Rain, snow | thin drawn rain streaks and splash crowns, painted wet reflections |
| Lights, glow | painted bloom around light sources |
| Phones, screens | a drawn screen with simple glowing shapes, no readable text |
| Signs, labels | blank painted sign shapes, no letters |
| Fast action | drawn speed lines and smear frames |

**Dialogue.** Dialogue uses limited mouth flaps: two or three drawn mouth shapes, the head mostly still, eyes and brows carrying emotion.

**Camera.** Good moves for this style: lateral pans over painted backgrounds, tracking shots with multiplane parallax, push-ins on faces, low heroic angles, still held frames with small movements. Avoid: long continuous orbits around a character; they force volume changes that break the drawn look.

**Transitions.** Hard cuts, smash cuts, quick held-frame cut-ins, and pans that travel from one painted background into the next.

**Sound** (only if the model makes audio): clean drawn-world foley, wind, cicadas or room tone matching the scene.

## 6. Prompt templates

### 6a. Master frame (image)

```text
Japanese 2D animated film still with fine dark-brown line art, crisp two-tone cel shading on the character and furniture, and painterly gouache background brushwork. Character master frame: [CHARACTER in Anime terms, from the people template]. Full body, neutral standing pose, three-quarter view, plain simple background in the scene's palette. [Palette and light]. Vertical 9:16. No text or numbers.
```

### 6b. Keyframe for one shot (image)

```text
Japanese 2D animated film still with fine dark-brown line art, crisp two-tone cel shading on the character and furniture, and painterly gouache background brushwork. Use @char_[name] as the exact reference for the character and the art style. [Shot size and angle]: [character doing the first moment of the action] in [location, from the places template]. [Props and effects from the table]. [Palette and light]. Vertical 9:16. No text or numbers.
```

### 6c. One shot (8–10 second models)

```text
[N]-second vertical 9:16 Japanese 2D anime shot: "[shot title]". Hand-drawn character limited animation on twos (12 fps) over smooth 24-fps painted background pans, zero motion blur.

CAMERA: [one camera move that runs the whole shot]. Flat 2D layout with multiplane background layers; the character stays sharply lined in every frame.

ACTION: [what happens, in order, with timecodes for each beat inside the shot].

ENVIRONMENT: [location in Anime terms; what is behind the character from this angle].

STYLE LOCK: Fine dark-brown linework and crisp two-tone cel shading on the character and props; painterly gouache brushwork on backgrounds and sky; stable line weight from frame to frame. [Palette and light].

CONSISTENCY: Same character as @char_[name] in every frame, same outfit and props. [Only these characters on screen.] No text, no numbers, no subtitles, no watermark.
```

### 6d. Seedance 2.5 multi-shot generation (up to 30 seconds)

```text
[N]-second vertical 9:16 Japanese 2D anime shot, [K] shots joined by hard cuts. Hand-drawn character limited animation on twos (12 fps) over smooth 24-fps painted background pans, zero motion blur.

REFERENCES
@char_[name]: what to take (face, hair, outfit). @loc_[name]: what to take (layout, light). Keyframes of shots [x–y] as the opening frame of each shot.

LOOK: Japanese 2D animated film still with fine dark-brown line art, crisp two-tone cel shading on the character and furniture, and painterly gouache background brushwork. [Scene palette and light.]

CHARACTERS
[Name]: [people template filled in]. [2–3 trait words; how they move or speak.]

SHOTS
0–[a] s: [camera, lens feel, move]. BACKGROUND: [what is behind them]. [Action beats with timecodes]. [Line: exact words, start–end time, delivery.]
[a]–[b] s: ...
[b]–[N] s: ...

SOUND: [ambience and foley in this style]. [Lines, each spoken exactly once and nothing else.]

STYLE LOCK: Fine dark-brown linework and crisp two-tone cel shading on the character and props; painterly gouache brushwork on backgrounds and sky; stable line weight from frame to frame.

KEEP CONSISTENT: [characters match their master frames in every shot]; [prop rules]; [cut times]; no text, no numbers, no subtitles, no watermark.
```

## 7. Worked examples in Anime

**Example A: a 12-second script in one Seedance 2.5 generation.**
The script reads: *"Night. Rina waits alone at a rainy bus stop, checks her phone, sighs. The bus arrives; she smiles and steps aboard."*

```text
12-second vertical 9:16 Japanese 2D anime shot, three shots joined by hard cuts. Hand-drawn character limited animation on twos (12 fps) over smooth 24-fps painted background pans, zero motion blur.

REFERENCES
@char_rina: master frame of Rina in this style. Take her face, hair, raincoat and proportions.
@loc_busstop: master frame of the bus stop in this style. Take the layout and the light.

LOOK: Japanese 2D animated film still with fine dark-brown line art, crisp two-tone cel shading on the character and furniture, and painterly gouache background brushwork. Night: cool rain light against one warm streetlamp.

CHARACTERS
Rina: a hand-drawn anime character: a young woman with a black bob haircut and a yellow raincoat, drawn with clean fine dark linework, two-tone cel shading, expressive eyes with a single highlight, hair drawn in solid clumps. Tired but hopeful; she never speaks.

SHOTS
0–4 s: wide shot, locked camera with a very slow push-in. BACKGROUND: a painted anime background of a small city bus stop at night under a single streetlamp, gouache brushwork, detailed painted sky and light, flat cel-shaded props in front. Rina stands alone under the shelter, centered. Rain: thin drawn rain streaks and splash crowns, painted wet reflections. The streetlamp: painted bloom around light sources.
4–8 s: medium close-up, slow push-in. She lifts her phone; a drawn screen with simple glowing shapes, no readable text, lighting her face from below. At 6 s she sighs and her shoulders drop. BACKGROUND: the rain behind her, thin drawn rain streaks and splash crowns, painted wet reflections.
8–12 s: wide shot from the street side. At 8.5 s headlights appear frame left: a drawn city bus with cel-shaded panels and glowing headlights, its headlights: painted bloom around light sources. The bus pulls in; a puddle splashes: painted water with crisp white cel highlights and drawn ripple lines. At 10.5 s Rina looks up, smiles and steps aboard.

SOUND: clean drawn-world foley, wind, cicadas or room tone matching the scene; steady rain. No music, no dialogue.

STYLE LOCK: Fine dark-brown linework and crisp two-tone cel shading on the character and props; painterly gouache brushwork on backgrounds and sky; stable line weight from frame to frame.

KEEP CONSISTENT: Rina matches @char_rina in every shot, always in the yellow raincoat. One bus. No other people. Blank signs and a blank bus front, no text, no numbers, no subtitles, no watermark. Hard cuts at 4 s and 8 s.
```

**Example B: one 8-second shot (an office worker's side-profile walk).**

```text
8-second vertical 9:16 Japanese 2D anime shot — "The Walk". Hand-drawn character limited animation on twos (12 fps) over smooth 24-fps painted background pans, zero motion blur.

CAMERA: Continuous, steady lateral truck to frame right locked strictly to his walking speed, keeping the full-body side profile centered (~46% horizontal, ~24% headroom above the head, ~21% floor visible below the shoes) for all 8 seconds; exact waist-height angle and focal length, no zoom, no push-in, no camera rotation, no tilt change. Flat 2D layout with multiplane background layers; the character stays sharply lined in every frame.

ACTION: The cel-shaded anime office worker walks steadily from left to right facing strictly frame right (~2 steps per second); his navy-trousered legs alternate cleanly from the hip: the leading heel strikes the sunlit oak floor, plants flat onto the black shoe sole with firm grounded contact and zero foot sliding, pushes off at the back toe and swings forward. His torso and head show a light hand-drawn walk-bob and two clean anime eye blinks, while both bent arms hold the thick stack of crisp white papers steady at chest height and his red tie tip and short fringe flutter gently on twos.

ENVIRONMENT: As the camera tracks right, the set scrolls right-to-left with multi-plane parallax: in the foreground the sunlit oak plank floor with clean cel-shaded seams locks precisely to his planted footsteps; in the midground the desk, swivel chair and bar-chart monitor pass behind him and exit frame left as another oak desk, monitor and a sunlit leafy potted plant enter seamlessly from frame right; in the background the chart board, round wall clock and window drift slower, with towering white cumulus clouds over a sparkling cerulean sea and green coastal hills shifting slowly in deep parallax.

STYLE LOCK: Fine dark-brown linework and crisp two-tone cel shading on the character and props; painterly gouache brushwork on backgrounds and sky; stable line weight from frame to frame. Bright summer daylight from frame right with soft cel shadow shapes and sun glints. Fresh summer palette of cream, oak, cerulean and white with the off-white shirt, red tie and navy trousers.

CONSISTENCY: Same character as @anime_master in every frame, same outfit and the same thick stack of crisp white papers. Only this one character on screen. No text, no numbers, no subtitles, no watermark.
```

## 8. Style purity rules

1. Use only Anime words from sections 4 and 5. Never name another visual style, not even as a ban: writing "no [other style]" still puts that style into the prompt.
2. **Never write these words in Anime prompts:** 16-bit / 8-bit, 3D, ABS, Ben-Day, CGI, India ink, baseplate, brick, cartoon, clay, cold-press, colored-pencil, comic, crosshatch, dither, facet, feature-film, film grain, fingerprint, four-fingered, global illumination, halftone, lineless, low-poly, minifigure, motion-graphics, paper grain, pigment, pixel, plasticine, polygon, sculpted, shader, spot-black, sprite, stop-motion, storybook, stud, subsurface, toy, vector, watercolor.
3. Negatives go in the model's negative field when it has one, never in the main prompt. Keep them short and limited to failures, never styles:
   `photoreal skin, painterly smears on the character, line boil, flicker, off-model face, warped hands, extra fingers, extra people, text, numbers, subtitles, watermark`
4. Leave out brand, studio and artist names.
5. Leave out readable text. Signs, screens and labels are blank shapes. If the script needs on-screen text, add it in the edit and say so in your edit notes.

## 9. Failure and fix

| What goes wrong | Fix |
| --- | --- |
| Look drifts away from Anime | The single word 'anime' is too loose; models wander between looks. Fix: always name the line, the two-tone cel shading, the painted backgrounds and the on-twos timing. |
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
- [ ] Every effect (water, fire, light, screens) is written in Anime terms from the table.
- [ ] No readable text is requested; dialogue is copied word for word.

---
Research basis: name the medium first and repeat one style block in every prompt (Magnific, Aug 2026); keep negatives short and never use them for style (Artlist, May 2026); image-to-video holds characters better than text-to-video (CapCut, 2026); Seedance 2.5 does up to 30 s per generation with up to 50 references (ByteDance, July 2026). Limits differ between platforms, so check yours.
