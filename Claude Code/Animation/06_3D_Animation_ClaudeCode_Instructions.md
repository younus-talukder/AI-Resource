# 6. 3D Animation: Claude Code animation instructions

> **বাংলায় ব্যবহার:** আপনার স্ক্রিপ্ট, এই MD ফাইল আর (থাকলে) ভয়েস ওভার অডিও একটা ফোল্ডারে রাখুন। সেই ফোল্ডারে Claude Code খুলে লিখুন: *"Read 06_3D_Animation_ClaudeCode_Instructions.md. Turn my script into a complete 3D Animation animation. Start with Phase 1."* Claude Code প্রথমে VO অনুযায়ী অ্যানিমেশন প্ল্যান দেবে আর কোন ছবি বা রিসোর্স দিলে ভালো হয় তা বলবে। আপনি রিসোর্স দিতে না পারলে লিখবেন: *"I can't provide assets. Use Path B."* তখন Claude Code সব কোডেই বানিয়ে প্ল্যান আপডেট করবে, তারপর পুরো ভিডিও রেন্ডার করবে।

Instructions for Claude Code. Last checked: 27 November 2026.

## 1. Your job

You are the director, animator and editor. The user gives you a script, usually a voice-over (VO) script of 1–5 minutes, for example an explainer like "The Evolution of Money". You turn it into a finished video that is animated from code and stays entirely in one style: a stylized 3D animated feature: rounded appealing characters, subsurface-scattered skin, cloth and hair shaders, global illumination.

Every frame, title, transition, chart and effect is 3D Animation. Never mix in another visual style. Never drop in real photos, stock footage or clip art as-is: any reference the user gives is redrawn or rebuilt in 3D Animation.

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
4. **Pick an animation for each beat** from the 3D Animation library in section 5. Say why it fits that line: what it shows, and what changes on the key word.
5. **Plan transitions** between beats (match cuts, motivated camera moves into the next shot, and hard cuts).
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

**Example: three beats of an Evolution of Money script in 3D Animation.**

| # | VO line | Est. time | Visual | Technique | Asset (Path A) |
| --- | --- | --- | --- | --- | --- |
| 1 | "Long before coins, people traded what they had for what they needed." | 0.0–5.2 s | The camera glides through a stylized market; two rounded characters trade a goat for grain at sunset. | Character pose swap + prop handoff | Pose sheet, 2 props, 1 set plate |
| 2 | "Then came coins: small, strong and easy to count." | 5.2–9.1 s | Gold coins tumble in slow motion and stack, with a warm rim light. | Objects dropping with impact | 1 prop |
| 3 | "Later, paper promised the same value in a much lighter form." | 9.1–13.9 s | A banknote floats up and the camera follows it into a vault. | Object transform + camera follow | 1 prop, 1 set plate |

## 4. Resource request

Ask only for what clearly improves the result, ordered by value. For each item give: file name, what it is for, which beats use it, the spec, and a ready prompt the user can paste into an image generator (ChatGPT image, Gemini or similar).

**What helps 3D Animation most (Path A):**

- Optional GLB models of main characters or props, made with an image-to-3D tool in a rounded stylized look.
- Character concept images (front and side) as references.
- Logos as SVG.

**Audio:**
- **VO recording (most important):** WAV or high-quality MP3, one file, no music under it. Without it, use a temporary text-to-speech voice for timing only and say so.
- **Music:** optional. If none is given, leave a clean bed for the user to add later, or use a simple royalty-free track only if the user provides one.

**Naming:** `char_[name]_poses.png`, `set_[place].png`, `prop_[thing].png`, `vo_full.wav`. Put everything in `assets/`.

**Spec:** PNG with a transparent background where possible, otherwise a plain flat white background (#FFFFFF), which you will key out. Sets are 1080×1920. Props are at least 1024 px on the long side.

**Prompt templates for the user's image generator.** Fill in the brackets and keep everything else word for word:

**Character pose sheet**

```text
Polished theatrical stylized 3D animated feature-film still with smooth rounded stylized forms, subsurface-scattered skin, groomed hair, woven fabric shaders and warm global illumination. Character pose sheet: a stylized 3D animated character of [CHARACTER DESCRIPTION], appealing rounded proportions, large expressive eyes, soft subsurface skin, groomed hair, woven fabric clothing. Six full-body poses in one row: standing, walking, pointing, holding an object, surprised, happy. Same character and outfit in every pose, even spacing, transparent background (or plain flat white #FFFFFF if transparency is not available). No text or numbers.
```

**Background plate**

```text
Polished theatrical stylized 3D animated feature-film still with smooth rounded stylized forms, subsurface-scattered skin, groomed hair, woven fabric shaders and warm global illumination. Empty background plate: a stylized 3D animated set of [PLACE DESCRIPTION], rounded simplified forms, warm global illumination, soft reflections, cinematic depth of field. No people. Vertical 9:16, 1080×1920. [PALETTE AND LIGHT]. Leave the lower third calm so characters can stand there. No text or numbers.
```

**Single prop**

```text
Polished theatrical stylized 3D animated feature-film still with smooth rounded stylized forms, subsurface-scattered skin, groomed hair, woven fabric shaders and warm global illumination. One single [PROP] made in this style, centered, the whole object visible, transparent background (or plain flat white #FFFFFF). No text or numbers.
```

**Expression or mouth sheet**

```text
Polished theatrical stylized 3D animated feature-film still with smooth rounded stylized forms, subsurface-scattered skin, groomed hair, woven fabric shaders and warm global illumination. Expression sheet for the same character: a stylized 3D animated character of [CHARACTER DESCRIPTION], appealing rounded proportions, large expressive eyes, soft subsurface skin, groomed hair, woven fabric clothing. Head only, six expressions in one row: neutral, talking mouth open, talking mouth half open, smiling, surprised, worried. Transparent background (or plain flat white #FFFFFF). No text or numbers.
```

**If the user says they can't provide assets:** switch to Path B. Re-issue the beat sheet with a "Path B" column showing what each asset becomes in code, keep the story and timing the same, then continue. Path B for this style: Claude Code models characters and sets from smooth primitives. The result is clean and appealing but simpler than sculpted models.

## 5. The 3D Animation style kit (build this first)

Build one shared style module (`style/`) and use it for everything. No element may bypass it.

**Look:** rounded appealing proportions, subsurface skin, groomed hair, woven cloth shaders, global illumination, reflections, smooth 24-fps follow-through, shallow depth of field.

**Frame rate and motion cadence:** Render at 24 or 30 fps, smooth, with motion blur (accumulate sub-frames or use a post-processing pass).

**Tech stack:** three.js (pinned, vendored) or Remotion with @remotion/three; post-processing for bloom, depth of field and ambient occlusion.

**Renderer recipe:**
- MeshPhysicalMaterial everywhere: sheen for cloth, clearcoat for glossy objects, transmission for glass.
- Skin: warm physical material with soft sheen and a slight warm emissive tint to suggest light passing through.
- Three-point lighting (key, fill, rim), soft shadows, ACES filmic tone mapping. The built-in RoomEnvironment provides reflections without an HDR file.
- Characters from smooth primitives: capsules and spheres, big eyes made of a sphere, iris and highlight. Proportions stylized and appealing.
- Depth of field to separate the subject from the set.

**Motion rules:**
- Anticipation, follow-through and overlapping action on every move.
- Eased camera orbits, cranes and dollies are all fine.
- Dialogue: jaw and mouth-shape blend with cheeks and brows engaged.
- Physics-style motion for falling objects (coins, papers) with gentle bounces.

**Palette:** Cinematic colour: a warm key against a cool fill, a clear colour script per scene. Store the palette as constants in the kit; scenes never invent colours.

**Typography and on-screen text:** Latin: extruded and bevelled text from Baloo 2 or Fredoka. Bangla: render the text on a canvas (the browser shapes Bangla correctly) and map it onto a bevelled plaque; never build Bangla from raw glyph geometry, because conjuncts break. Write Bangla exactly as given, and check every conjunct renders correctly in a still frame.

**Characters:** Every person is a stylized 3D character: rounded appealing proportions, big expressive eyes, soft subsurface skin, groomed hair, woven-cloth clothing. Stylized, never realistic.

**Places:** Every location is a stylized 3D set with simplified rounded forms, believable materials, global illumination, reflections and depth of field.

**Effects and objects:**

| In the script | Build it as |
| --- | --- |
| Water | simulated water with caustics and soft refraction |
| Fire | volumetric stylized flames with warm light spill |
| Smoke, steam | soft volumetric smoke |
| Rain, snow | stylized rain with splashes and wet reflective surfaces |
| Lights, glow | warm bloom and bounce light from sources |
| Phones, screens | a glowing screen showing simple shapes, no readable text |
| Signs, labels | blank sign shapes, no letters |
| Fast action | natural motion blur on fast action |

**Explainer devices** (numbers, data, history):

| Need | 3D Animation version |
| --- | --- |
| Numbers, years, prices | extruded numbers with a warm rim light |
| Charts, growth, comparison of amounts | rounded bars growing on a stage |
| Maps, countries, trade routes | a stylized globe or a tabletop relief map |
| Timeline, eras | the camera flying along a path past one scene per era |
| Objects and icons | stylized props with soft physics |
| A versus B | two objects on rotating plinths |

**Camera:** good for this style: any cinematic move: orbits, cranes, dollies, push-ins, rack focus. Avoid: nothing in particular; keep moves motivated.

**Dialogue and lip movement:** Dialogue uses full expressive lip sync with cheeks, brows and eyes engaged.

**Sound flavour** (if you add effects): rich cinematic foley and room tone.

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

1. Every visual comes from the 3D Animation style kit. No default UI widgets, emoji, stock icons or system fonts on screen.
2. Real photos and video from the user are references only; rebuild them in 3D Animation.
3. Image prompts you write for the user start with the 3D Animation medium line and must not contain these words: 16-bit / 8-bit, 3D, ABS, Ben-Day, India ink, anime, baseplate, brick, cartoon, cel / cel-shaded, clay, cold-press, colored-pencil, comic, crosshatch, dither, facet, film grain, fingerprint, four-fingered, gouache, halftone, lineless, low-poly, minifigure, motion-graphics, paper grain, pigment, pixel, plasticine, polygon, sculpted, spot-black, sprite, stop-motion, storybook, stud, toy, vector, watercolor.
4. Leave out brand, studio and artist names in prompts. Only use real logos the user supplies, redrawn in the style if needed.

## 9. QA before preview and final (Phase 4)

**3D Animation-specific checks:**
- Characters stay stylized, never realistic.
- Tone mapping is on; no blown-out highlights.
- Shadows do not flicker between frames.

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
Research basis (checked 27 Nov 2026): Remotion released official Agent Skills for Claude Code in January 2026 and is free for individuals and teams of up to 3 (remotion.dev); code-rendered video pipelines sync scenes to VO using word-level timestamps. The style cues follow the 3D Animation research in the companion prompt bible.
