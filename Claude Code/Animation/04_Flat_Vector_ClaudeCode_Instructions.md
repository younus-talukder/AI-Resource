# 4. Flat Vector: Claude Code animation instructions

> **বাংলায় ব্যবহার:** আপনার স্ক্রিপ্ট, এই MD ফাইল আর (থাকলে) ভয়েস ওভার অডিও একটা ফোল্ডারে রাখুন। সেই ফোল্ডারে Claude Code খুলে লিখুন: *"Read 04_Flat_Vector_ClaudeCode_Instructions.md. Turn my script into a complete Flat Vector animation. Start with Phase 1."* Claude Code প্রথমে VO অনুযায়ী অ্যানিমেশন প্ল্যান দেবে আর কোন ছবি বা রিসোর্স দিলে ভালো হয় তা বলবে। আপনি রিসোর্স দিতে না পারলে লিখবেন: *"I can't provide assets. Use Path B."* তখন Claude Code সব কোডেই বানিয়ে প্ল্যান আপডেট করবে, তারপর পুরো ভিডিও রেন্ডার করবে।

Instructions for Claude Code. Last checked: 27 November 2026.

## 1. Your job

You are the director, animator and editor. The user gives you a script, usually a voice-over (VO) script of 1–5 minutes, for example an explainer like "The Evolution of Money". You turn it into a finished video that is animated from code and stays entirely in one style: a lineless flat-vector motion-graphics film: crisp geometric shapes, pure flat fills, no outlines, no gradients.

Every frame, title, transition, chart and effect is Flat Vector. Never mix in another visual style. Never drop in real photos, stock footage or clip art as-is: any reference the user gives is redrawn or rebuilt in Flat Vector.

## 2. Phases and stop points

Work in phases. Stop where marked and wait for the user.

| Phase | What you do | Stop? |
| --- | --- | --- |
| 0. Setup check | Check Node, ffmpeg, a headless browser (Playwright or Chrome), Remotion if present, fonts. Report what is missing; install only after the user says yes. | Only if something is missing |
| 1. Visual plan | Story map, VO beat sheet, animation per beat, resource request (section 4). No code yet. | **Yes**: wait for assets or "Path B" |
| 2. Plan update | Path A: check the assets the user gave. Path B: re-issue the beat sheet with code-made replacements and mark every change. | Short confirmation, or go on if the user already said go |
| 3. Build | Style kit, scenes, timeline, audio sync (sections 5–7). | No |
| 4. Preview | Low-res preview render, a contact sheet with one frame per beat, the QA checklist results. | **Yes**: wait for feedback |
| 5. Final | Full render, loudness, delivery notes. | Done |

## 3. Phase 1: read the script and plan the animation

1. **Story map.** Write the story's acts in 3–6 lines: hook, build, turn, payoff, call to action, with the emotion of each part.
2. **Split the VO into beats.** One beat is one sentence or one clause that carries one visual idea, usually 2–6 seconds. Change the visual at least every 3–5 seconds in short-form; never hold one static picture longer than 8 seconds.
3. **Time the beats.** With a real VO file, measure it (section 7). Without one, estimate about 2.3 words per second for English and about 2 words per second for Bangla. These rates are rough, so label the timings "estimated" until real audio exists.
4. **Pick an animation for each beat** from the Flat Vector library in section 5. Say why it fits that line: what it shows, and what changes on the key word.
5. **Plan transitions** between beats (shape wipes, masks and morph transitions where one flat shape slides or scales into the next layout).
6. **List resources** (section 4) and offer both paths:
   - **Path A:** the user creates the requested images or audio. Best quality.
   - **Path B:** you make everything in code. Say plainly, per beat, what will be simpler.

**Phase 1 output format:**

1. Assumptions (aspect ratio 9:16, 1080×1920 by default; fps; length; VO language).
2. Story map.
3. Beat sheet table: # | VO line (verbatim) | start–end | visual | animation technique | transition in | asset needed.
4. Resource request (section 4 format).
5. The Path A versus Path B difference, in a few lines.
6. Stop and ask: "Send the assets, or say 'Path B' and I'll build everything in code."

**Example: three beats of an Evolution of Money script in Flat Vector.**

| # | VO line | Est. time | Visual | Technique | Asset (Path A) |
| --- | --- | --- | --- | --- | --- |
| 1 | "Long before coins, people traded what they had for what they needed." | 0.0–5.2 s | Two geometric figures pass a goat shape and a grain-sack shape across a centre line. | Character pose swap + prop handoff | None: built in code (reference photo optional) |
| 2 | "Then came coins: small, strong and easy to count." | 5.2–9.1 s | Circles stack into a column that becomes a bar in a flat chart. | Objects dropping with impact | None: built in code (reference photo optional) |
| 3 | "Later, paper promised the same value in a much lighter form." | 9.1–13.9 s | The coin column morphs into a flat banknote rectangle. | Object transform + camera follow | None: built in code (reference photo optional) |

## 4. Resource request

Ask only for what clearly improves the result, ordered by value. For each item give: file name, what it is for, which beats use it, the spec, and a ready prompt the user can paste into an image generator (ChatGPT image, Gemini or similar).

**What helps Flat Vector most (Path A):**

- Brand logos or icons as SVG, if any.
- Reference images of real objects so Claude Code can simplify them into shapes.

**Audio:**
- **VO recording (most important):** WAV or high-quality MP3, one file, no music under it. Without it, use a temporary text-to-speech voice for timing only and say so.
- **Music:** optional. If none is given, leave a clean bed for the user to add later, or use a simple royalty-free track only if the user provides one.

**Naming:** `char_[name]_poses.png`, `set_[place].png`, `prop_[thing].png`, `vo_full.wav`. Put everything in `assets/`.

**Spec:** PNG with a transparent background where possible, otherwise a plain flat white background (#FFFFFF), which you will key out. Sets are 1080×1920. Props are at least 1024 px on the long side.

**Prompt templates for the user's image generator.** Fill in the brackets and keep everything else word for word:

**Character pose sheet**

```text
Lineless flat vector illustration made of razor-sharp 2D geometric shapes, smooth solid color fills and minimal flat shadow planes. Character pose sheet: a lineless flat-vector character of [CHARACTER DESCRIPTION], simple geometric head, dot eyes, solid hair shape, flat clothing shapes, back limbs one tone darker. Six full-body poses in one row: standing, walking, pointing, holding an object, surprised, happy. Same character and outfit in every pose, even spacing, transparent background (or plain flat white #FFFFFF if transparency is not available). No text or numbers.
```

**Background plate**

```text
Lineless flat vector illustration made of razor-sharp 2D geometric shapes, smooth solid color fills and minimal flat shadow planes. Empty background plate: a flat-vector scene of [PLACE DESCRIPTION], color-blocked planes, simple geometric props, flat shadow shapes, no outlines. No people. Vertical 9:16, 1080×1920. [PALETTE AND LIGHT]. Leave the lower third calm so characters can stand there. No text or numbers.
```

**Single prop**

```text
Lineless flat vector illustration made of razor-sharp 2D geometric shapes, smooth solid color fills and minimal flat shadow planes. One single [PROP] made in this style, centered, the whole object visible, transparent background (or plain flat white #FFFFFF). No text or numbers.
```

**Expression or mouth sheet**

```text
Lineless flat vector illustration made of razor-sharp 2D geometric shapes, smooth solid color fills and minimal flat shadow planes. Expression sheet for the same character: a lineless flat-vector character of [CHARACTER DESCRIPTION], simple geometric head, dot eyes, solid hair shape, flat clothing shapes, back limbs one tone darker. Head only, six expressions in one row: neutral, talking mouth open, talking mouth half open, smiling, surprised, worried. Transparent background (or plain flat white #FFFFFF). No text or numbers.
```

**If the user says they can't provide assets:** switch to Path B. Re-issue the beat sheet with a "Path B" column showing what each asset becomes in code, keep the story and timing the same, then continue. Path B for this style: Everything is built in SVG by Claude Code. This is the strongest path for this style.

## 5. The Flat Vector style kit (build this first)

Build one shared style module (`style/`) and use it for everything. No element may bypass it.

**Look:** lineless geometric shapes, flat solid fills, no gradients, one-tone-darker shadow planes, smooth eased 24-fps puppet motion.

**Frame rate and motion cadence:** Render at 30 fps with smooth eased motion (24 fps also works).

**Tech stack:** SVG (Remotion or a plain page captured frame by frame). This style is a natural fit for code.

**Renderer recipe:**
- Geometric primitives only: circles, rounded rectangles, arcs, simple paths.
- Flat fills; no strokes, no gradients, no filters.
- Shadows are the same shape one tone darker (8–12% darker), offset or clipped.
- A palette of 4–6 colours plus one accent; one consistent corner radius.
- Layout on a grid; reveals with masks and clip-paths.

**Motion rules:**
- Eased tweens (cubic or expo); overshoot of 5–10% on pop-ins.
- Staggered entrances of 60–120 ms between items.
- Shape-to-shape morphs (path interpolation) for transitions.
- Continuous camera slides between layouts; no cuts needed.
- Dialogue: a simple shape mouth opening and closing.

**Palette:** Name 4–6 flat colours per scene; keep them consistent across the video. Store the palette as constants in the kit; scenes never invent colours.

**Typography and on-screen text:** Latin: Poppins or Outfit. Bangla: Hind Siliguri or Anek Bangla. Text is flat colour with no outline, revealed by masks or slides. Write Bangla exactly as given, and check every conjunct renders correctly in a still frame.

**Characters:** Every person is built from simple geometric shapes: flat fills, dot eyes, a solid hair shape, back limbs one tone darker for overlap. No outlines, no gradients.

**Places:** Every location is colour-blocked planes and simple geometric props; depth only from overlapping shapes and one-tone-darker shadow planes.

**Effects and objects:**

| In the script | Build it as |
| --- | --- |
| Water | flat wave shapes in two tones sliding on eased loops |
| Fire | flat flame shapes scaling on eased loops |
| Smoke, steam | flat round puff shapes that scale and fade |
| Rain, snow | short flat line shapes falling at an angle |
| Lights, glow | a flat lighter circle behind the light source |
| Phones, screens | a flat screen shape with simple geometric icons, no readable text |
| Signs, labels | blank flat sign shapes, no letters |
| Fast action | flat trailing line shapes |

**Explainer devices** (numbers, data, history):

| Need | Flat Vector version |
| --- | --- |
| Numbers, years, prices | count-up numbers with eased timing |
| Charts, growth, comparison of amounts | flat bar, line and pie charts built from shapes |
| Maps, countries, trade routes | a simplified flat map of colour-blocked regions |
| Timeline, eras | a flat line with dot markers and sliding labels |
| Objects and icons | geometric icons built from 2–5 shapes |
| A versus B | two flat columns side by side |

**Camera:** good for this style: flat pans, clean zoom-ins with eased curves, locked frames where shapes animate, slides between layouts. Avoid: orbits and perspective camera moves; they imply volume the style does not have.

**Dialogue and lip movement:** Dialogue uses a simple shape-mouth that opens and closes on eased timing.

**Sound flavour** (if you add effects): clean pops, whooshes and soft clicks, if the model makes sound.

## 6. Build rules (Phase 3)

- **Choose the tool.** If the project already uses Remotion, use it with the official Remotion agent skills (`npx skills add remotion-dev/skills`). Remotion is free for individuals and teams of up to 3 people; larger companies need a company licence, so mention it if relevant. Otherwise build a plain page whose `render(t)` is a pure function of time. Step through every frame with Playwright, save PNGs and encode with ffmpeg.
- **Keep the render repeatable.** Use a seeded random generator and no clock reads, so the same frame always looks the same. Apply stepped timing (on twos and similar) in code, from the frame number.
- **Lay out the project:** `assets/`, `style/` (palette, renderer, textures, fonts, motion helpers), `scenes/` (one file per beat or group of beats), `timeline.json` (beats with start, end, scene, transition, VO text), `render/`, `out/`.
- **One scene per beat:** each scene takes local time and duration from `timeline.json`, so retiming never breaks the animation.
- **Load assets once,** and pre-render static layers to offscreen canvases or textures for speed.
- **Keep the 9:16 safe areas clear:** keep key text and faces out of the top 10% and bottom 20% of the frame, where phone app buttons sit.
- **Captions:** add burned-in captions only if the user asks. If they do, set them in this style's lettering, synced word by word to the VO.

## 7. Voice-over sync

1. **With a VO file:** get word timestamps with faster-whisper or whisper.cpp (Remotion also offers a whisper.cpp package), or align sentence by sentence using pauses found with ffmpeg `silencedetect`. Whisper's Bangla accuracy varies: align against the known script text instead of trusting the transcript words.
2. **Snap beats to the VO.** Each beat starts 2–4 frames before its first word. The key visual change (a number appearing, an object landing) hits on the stressed word.
3. **Leave breathing room:** 0.3–0.6 s of motion settles between sentences.
4. **Write the measured times back** into `timeline.json` and say which beats moved.
5. **Mix:** VO at about −14 LUFS integrated for social video, music ducked under the voice, effects quiet. Export AAC 192 kbps or higher.

## 8. Style purity rules

1. Every visual comes from the Flat Vector style kit. No default UI widgets, emoji, stock icons or system fonts on screen.
2. Real photos and video from the user are references only; rebuild them in Flat Vector.
3. Image prompts you write for the user start with the Flat Vector medium line and must not contain these words: 16-bit / 8-bit, 3D, ABS, Ben-Day, CGI, India ink, anime, baseplate, brick, cartoon, cel / cel-shaded, clay, cold-press, colored-pencil, comic, crosshatch, dither, facet, feature-film, film grain, fingerprint, four-fingered, global illumination, gouache, halftone, low-poly, minifigure, paper grain, pigment, pixel, plasticine, polygon, sculpted, shader, spot-black, sprite, stop-motion, storybook, stud, subsurface, toy, watercolor.
4. Leave out brand, studio and artist names in prompts. Only use real logos the user supplies, redrawn in the style if needed.

## 9. QA before preview and final (Phase 4)

**Flat Vector-specific checks:**
- The SVG contains no stroke, gradient or filter (search the code).
- Colours used are only the palette.
- Text never overlaps the 9:16 safe zones.

**General checks:**
- Every beat in the beat sheet has a scene, and the order matches the VO.
- Key visual changes land within ±2 frames of their words.
- All on-screen text is spelled exactly as the script, including Bangla conjuncts.
- Nothing important sits in the unsafe top 10% or bottom 20%.
- No frame is blank or broken; the start and end frames are clean.
- The contact sheet (one frame per beat) is shown to the user with the preview.

## 10. Final delivery (Phase 5)

- **Video:** MP4, H.264, 1080×1920, the style's frame rate, CRF 18, yuv420p, AAC audio.
- **Files to deliver:** `out/final.mp4`, `out/preview_contact_sheet.png`, the updated `timeline.json`, and a short note listing what each beat shows, which assets were used, and what can be changed easily (colours, timings, text).
- **Offer one next step,** for example a 1:1 or 16:9 version or a captioned version.

---
Research basis (checked 27 Nov 2026): Remotion released official Agent Skills for Claude Code in January 2026 and is free for individuals and teams of up to 3 (remotion.dev); code-rendered video pipelines sync scenes to VO using word-level timestamps. The style cues follow the Flat Vector research in the companion prompt bible.
