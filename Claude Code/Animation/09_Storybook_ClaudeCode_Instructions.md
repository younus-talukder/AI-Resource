# 9. Storybook: Claude Code animation instructions

> **বাংলায় ব্যবহার:** আপনার স্ক্রিপ্ট, এই MD ফাইল আর (থাকলে) ভয়েস ওভার অডিও একটা ফোল্ডারে রাখুন। সেই ফোল্ডারে Claude Code খুলে লিখুন: *"Read 09_Storybook_ClaudeCode_Instructions.md. Turn my script into a complete Storybook animation. Start with Phase 1."* Claude Code প্রথমে VO অনুযায়ী অ্যানিমেশন প্ল্যান দেবে আর কোন ছবি বা রিসোর্স দিলে ভালো হয় তা বলবে। আপনি রিসোর্স দিতে না পারলে লিখবেন: *"I can't provide assets. Use Path B."* তখন Claude Code সব কোডেই বানিয়ে প্ল্যান আপডেট করবে, তারপর পুরো ভিডিও রেন্ডার করবে।

Instructions for Claude Code. Last checked: 27 November 2026.

## 1. Your job

You are the director, animator and editor. The user gives you a script, usually a voice-over (VO) script of 1–5 minutes, for example an explainer like "The Evolution of Money". You turn it into a finished video that is animated from code and stays entirely in one style: a hand-painted picture book come to life: sepia ink and coloured-pencil lines, translucent watercolour washes, soft bleeds, steady cold-press paper grain.

Every frame, title, transition, chart and effect is Storybook. Never mix in another visual style. Never drop in real photos, stock footage or clip art as-is: any reference the user gives is redrawn or rebuilt in Storybook.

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
4. **Pick an animation for each beat** from the Storybook library in section 5. Say why it fits that line: what it shows, and what changes on the key word.
5. **Plan transitions** between beats (soft cuts and gentle pans from one painted page into the next).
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

**Example: three beats of an Evolution of Money script in Storybook.**

| # | VO line | Est. time | Visual | Technique | Asset (Path A) |
| --- | --- | --- | --- | --- | --- |
| 1 | "Long before coins, people traded what they had for what they needed." | 0.0–5.2 s | A painted village path; a girl trades a basket of mangoes for a hen. | Character pose swap + prop handoff | Pose sheet, 2 props, 1 set plate |
| 2 | "Then came coins: small, strong and easy to count." | 5.2–9.1 s | Coins painted in ochre washes clink into a cloth pouch. | Objects dropping with impact | 1 prop |
| 3 | "Later, paper promised the same value in a much lighter form." | 9.1–13.9 s | A banknote drifts like a leaf across the page. | Object transform + camera follow | 1 prop, 1 set plate |

## 4. Resource request

Ask only for what clearly improves the result, ordered by value. For each item give: file name, what it is for, which beats use it, the spec, and a ready prompt the user can paste into an image generator (ChatGPT image, Gemini or similar).

**What helps Storybook most (Path A):**

- Painted background plates per location, 1080×1920.
- Character poses, transparent background (image generators handle this style well).
- Prop images, transparent background.

**Audio:**
- **VO recording (most important):** WAV or high-quality MP3, one file, no music under it. Without it, use a temporary text-to-speech voice for timing only and say so.
- **Music:** optional. If none is given, leave a clean bed for the user to add later, or use a simple royalty-free track only if the user provides one.

**Naming:** `char_[name]_poses.png`, `set_[place].png`, `prop_[thing].png`, `vo_full.wav`. Put everything in `assets/`.

**Spec:** PNG with a transparent background where possible, otherwise a plain flat white background (#FFFFFF), which you will key out. Sets are 1080×1920. Props are at least 1024 px on the long side.

**Prompt templates for the user's image generator.** Fill in the brackets and keep everything else word for word:

**Character pose sheet**

```text
Hand-painted storybook illustration with delicate warm-sepia ink and colored-pencil linework, translucent watercolor washes, soft pigment bleeds and visible cold-press paper grain. Character pose sheet: a hand-painted storybook character of [CHARACTER DESCRIPTION], warm-sepia ink and colored-pencil contours, soft translucent watercolor washes on skin and clothes. Six full-body poses in one row: standing, walking, pointing, holding an object, surprised, happy. Same character and outfit in every pose, even spacing, transparent background (or plain flat white #FFFFFF if transparency is not available). No text or numbers.
```

**Background plate**

```text
Hand-painted storybook illustration with delicate warm-sepia ink and colored-pencil linework, translucent watercolor washes, soft pigment bleeds and visible cold-press paper grain. Empty background plate: a hand-painted storybook illustration of [PLACE DESCRIPTION], translucent watercolor washes with soft bleeds, sepia ink and colored-pencil linework, cold-press paper grain. No people. Vertical 9:16, 1080×1920. [PALETTE AND LIGHT]. Leave the lower third calm so characters can stand there. No text or numbers.
```

**Single prop**

```text
Hand-painted storybook illustration with delicate warm-sepia ink and colored-pencil linework, translucent watercolor washes, soft pigment bleeds and visible cold-press paper grain. One single [PROP] made in this style, centered, the whole object visible, transparent background (or plain flat white #FFFFFF). No text or numbers.
```

**Expression or mouth sheet**

```text
Hand-painted storybook illustration with delicate warm-sepia ink and colored-pencil linework, translucent watercolor washes, soft pigment bleeds and visible cold-press paper grain. Expression sheet for the same character: a hand-painted storybook character of [CHARACTER DESCRIPTION], warm-sepia ink and colored-pencil contours, soft translucent watercolor washes on skin and clothes. Head only, six expressions in one row: neutral, talking mouth open, talking mouth half open, smiling, surprised, worried. Transparent background (or plain flat white #FFFFFF). No text or numbers.
```

**If the user says they can't provide assets:** switch to Path B. Re-issue the beat sheet with a "Path B" column showing what each asset becomes in code, keep the story and timing the same, then continue. Path B for this style: Procedural watercolour is beautiful for landscapes and skies; characters drawn in code are simpler.

## 5. The Storybook style kit (build this first)

Build one shared style module (`style/`) and use it for everything. No element may bypass it.

**Look:** sepia ink and colored-pencil lines, translucent watercolor washes, pigment bleeds, steady paper grain, gentle on-twos timing, golden-hour warmth.

**Frame rate and motion cadence:** Render at 24 fps. Animate on twos with gentle, slow motion.

**Tech stack:** Canvas 2D with offscreen layers. Painted plates from the user help most.

**Renderer recipe:**
- Watercolour technique: draw each shape as 30–60 translucent layers (alpha 2–4%) of a polygon whose edges are deformed by seeded recursive midpoint noise, multiply-blended. This builds soft bleeding edges and darker rims.
- Pre-render static layers once to offscreen canvases (this keeps rendering fast).
- Paper texture: noise and fibre strokes multiplied over the whole frame. It is static and never animates.
- Ink lines: sepia strokes with slight width variation and fixed jitter (a gentle boil on twos is optional and subtle).
- Leave the paper white for highlights.

**Motion rules:**
- Gentle eases, slow timing, soft parallax layers.
- Characters as painted cut-out layers with small rotations at joints.
- Wash-bleed transitions (a wet-edge mask spreading) and page-turn transitions.
- Dialogue: minimal mouth movement; acting through pose and eyes.

**Palette:** Soft, warm, slightly muted colour; golden or gentle daylight by default. Store the palette as constants in the kit; scenes never invent colours.

**Typography and on-screen text:** Latin: Patrick Hand or Caveat. Bangla: Atma. Text is painted in sepia ink with a slight bleed. Write Bangla exactly as given, and check every conjunct renders correctly in a still frame.

**Characters:** Every person is painted: delicate sepia ink and coloured-pencil contours, soft translucent watercolour washes, small inked eyes, gentle proportions.

**Places:** Every location is a painted picture-book page: washes that bleed softly at the edges, warm light, paper grain that never flickers.

**Effects and objects:**

| In the script | Build it as |
| --- | --- |
| Water | wet-in-wet blue washes with white paper left for highlights |
| Fire | warm orange washes with sepia-inked flame lines |
| Smoke, steam | pale grey washes drifting |
| Rain, snow | fine inked rain lines and blotted wet washes |
| Lights, glow | a soft bloom of yellow wash |
| Phones, screens | a painted screen with simple soft shapes, no readable text |
| Signs, labels | blank painted sign shapes, no letters |
| Fast action | soft pencil motion lines |

**Explainer devices** (numbers, data, history):

| Need | Storybook version |
| --- | --- |
| Numbers, years, prices | hand-lettered numbers in sepia ink |
| Charts, growth, comparison of amounts | painted bars with soft edges |
| Maps, countries, trade routes | a painted parchment map |
| Timeline, eras | a winding path across painted pages |
| Objects and icons | painted props |
| A versus B | two painted vignettes side by side |

**Camera:** good for this style: gentle pans across the painted page, slow push-ins, still frames with small movements, soft parallax layers. Avoid: fast whip pans, shaky handheld and aggressive zooms.

**Dialogue and lip movement:** Dialogue uses gentle, minimal mouth movement; storytelling through pose and eyes.

**Sound flavour** (if you add effects): soft ambience: birds, breeze, page-like rustles.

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

1. Every visual comes from the Storybook style kit. No default UI widgets, emoji, stock icons or system fonts on screen.
2. Real photos and video from the user are references only; rebuild them in Storybook.
3. Image prompts you write for the user start with the Storybook medium line and must not contain these words: 16-bit / 8-bit, 3D, ABS, Ben-Day, CGI, India ink, anime, baseplate, brick, cartoon, cel / cel-shaded, clay, comic, crosshatch, dither, facet, feature-film, film grain, fingerprint, four-fingered, global illumination, gouache, halftone, lineless, low-poly, minifigure, motion-graphics, pixel, plasticine, polygon, sculpted, shader, spot-black, sprite, stop-motion, stud, subsurface, toy, vector.
4. Leave out brand, studio and artist names in prompts. Only use real logos the user supplies, redrawn in the style if needed.

## 9. QA before preview and final (Phase 4)

**Storybook-specific checks:**
- The paper grain is identical from frame to frame (no flicker).
- Colours stay translucent; no hard digital edges.
- Motion stays gentle.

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
Research basis (checked 27 Nov 2026): Remotion released official Agent Skills for Claude Code in January 2026 and is free for individuals and teams of up to 3 (remotion.dev); code-rendered video pipelines sync scenes to VO using word-level timestamps. The style cues follow the Storybook research in the companion prompt bible.
