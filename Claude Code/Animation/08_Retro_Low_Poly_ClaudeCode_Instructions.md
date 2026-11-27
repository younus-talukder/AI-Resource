# 8. Retro Low-Poly: Claude Code animation instructions

> **বাংলায় ব্যবহার:** আপনার স্ক্রিপ্ট, এই MD ফাইল আর (থাকলে) ভয়েস ওভার অডিও একটা ফোল্ডারে রাখুন। সেই ফোল্ডারে Claude Code খুলে লিখুন: *"Read 08_Retro_Low_Poly_ClaudeCode_Instructions.md. Turn my script into a complete Retro Low-Poly animation. Start with Phase 1."* Claude Code প্রথমে VO অনুযায়ী অ্যানিমেশন প্ল্যান দেবে আর কোন ছবি বা রিসোর্স দিলে ভালো হয় তা বলবে। আপনি রিসোর্স দিতে না পারলে লিখবেন: *"I can't provide assets. Use Path B."* তখন Claude Code সব কোডেই বানিয়ে প্ল্যান আপডেট করবে, তারপর পুরো ভিডিও রেন্ডার করবে।

Instructions for Claude Code. Last checked: 27 November 2026.

## 1. Your job

You are the director, animator and editor. The user gives you a script, usually a voice-over (VO) script of 1–5 minutes, for example an explainer like "The Evolution of Money". You turn it into a finished video that is animated from code and stays entirely in one style: a retro low-poly 3D world: everything built from flat-shaded triangular and quad facets with hard edges and one colour per face.

Every frame, title, transition, chart and effect is Retro Low-Poly. Never mix in another visual style. Never drop in real photos, stock footage or clip art as-is: any reference the user gives is redrawn or rebuilt in Retro Low-Poly.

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
4. **Pick an animation for each beat** from the Retro Low-Poly library in section 5. Say why it fits that line: what it shows, and what changes on the key word.
5. **Plan transitions** between beats (hard cuts and camera flights from one faceted area into the next).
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

**Example: three beats of an Evolution of Money script in Retro Low-Poly.**

| # | VO line | Est. time | Visual | Technique | Asset (Path A) |
| --- | --- | --- | --- | --- | --- |
| 1 | "Long before coins, people traded what they had for what they needed." | 0.0–5.2 s | A faceted village on a hill; two blocky figures swap a faceted goat for a sack. | Character pose swap + prop handoff | None: built in code (reference photo optional) |
| 2 | "Then came coins: small, strong and easy to count." | 5.2–9.1 s | Eight-sided coins cascade and stack. | Objects dropping with impact | None: built in code (reference photo optional) |
| 3 | "Later, paper promised the same value in a much lighter form." | 9.1–13.9 s | A flat faceted banknote flips across an icosphere globe. | Object transform + camera follow | None: built in code (reference photo optional) |

## 4. Resource request

Ask only for what clearly improves the result, ordered by value. For each item give: file name, what it is for, which beats use it, the spec, and a ready prompt the user can paste into an image generator (ChatGPT image, Gemini or similar).

**What helps Retro Low-Poly most (Path A):**

- Not needed. Reference photos of objects help Claude Code model them.

**Audio:**
- **VO recording (most important):** WAV or high-quality MP3, one file, no music under it. Without it, use a temporary text-to-speech voice for timing only and say so.
- **Music:** optional. If none is given, leave a clean bed for the user to add later, or use a simple royalty-free track only if the user provides one.

**Naming:** `char_[name]_poses.png`, `set_[place].png`, `prop_[thing].png`, `vo_full.wav`. Put everything in `assets/`.

**Spec:** PNG with a transparent background where possible, otherwise a plain flat white background (#FFFFFF), which you will key out. Sets are 1080×1920. Props are at least 1024 px on the long side.

**Prompt templates for the user's image generator.** Fill in the brackets and keep everything else word for word:

**Character pose sheet**

```text
Retro low-poly 3D scene built entirely from crisp flat-shaded triangular and quad polygon facets with no outlines, hard geometric edges and angular blocky volumes. Character pose sheet: a faceted low-poly character of [CHARACTER DESCRIPTION], angular polygon head with flat-shaded facets, blocky hair mesh, simple eye facets, rigid segmented limbs. Six full-body poses in one row: standing, walking, pointing, holding an object, surprised, happy. Same character and outfit in every pose, even spacing, transparent background (or plain flat white #FFFFFF if transparency is not available). No text or numbers.
```

**Background plate**

```text
Retro low-poly 3D scene built entirely from crisp flat-shaded triangular and quad polygon facets with no outlines, hard geometric edges and angular blocky volumes. Empty background plate: a faceted low-poly scene of [PLACE DESCRIPTION], flat-shaded triangular facets, one colour per face, a limited clean palette. No people. Vertical 9:16, 1080×1920. [PALETTE AND LIGHT]. Leave the lower third calm so characters can stand there. No text or numbers.
```

**Single prop**

```text
Retro low-poly 3D scene built entirely from crisp flat-shaded triangular and quad polygon facets with no outlines, hard geometric edges and angular blocky volumes. One single [PROP] made in this style, centered, the whole object visible, transparent background (or plain flat white #FFFFFF). No text or numbers.
```

**Expression or mouth sheet**

```text
Retro low-poly 3D scene built entirely from crisp flat-shaded triangular and quad polygon facets with no outlines, hard geometric edges and angular blocky volumes. Expression sheet for the same character: a faceted low-poly character of [CHARACTER DESCRIPTION], angular polygon head with flat-shaded facets, blocky hair mesh, simple eye facets, rigid segmented limbs. Head only, six expressions in one row: neutral, talking mouth open, talking mouth half open, smiling, surprised, worried. Transparent background (or plain flat white #FFFFFF). No text or numbers.
```

**If the user says they can't provide assets:** switch to Path B. Re-issue the beat sheet with a "Path B" column showing what each asset becomes in code, keep the story and timing the same, then continue. Path B for this style: Everything is modelled in code from low-segment geometry. This is the strongest path for this style.

## 5. The Retro Low-Poly style kit (build this first)

Build one shared style module (`style/`) and use it for everything. No element may bypass it.

**Look:** flat-shaded triangular facets, one color per face, visible hard polygon edges, limited clean palette, rigid joint rotation.

**Frame rate and motion cadence:** Render at 24 or 30 fps, smooth.

**Tech stack:** three.js (pinned, vendored) with flatShading: true and low segment counts.

**Renderer recipe:**
- flatShading on every material; low segments (icosphere detail 0–2, cylinders with 6–8 sides).
- One colour per face or per object; no textures.
- One hard directional light plus a soft ambient; linear fog in the sky colour for depth.
- Terrain: a low-resolution plane displaced by noise; trees as stacked cones.
- Characters as rigid segmented primitives.

**Motion rules:**
- Rigid rotations at joints; no mesh bending.
- Smooth eased motion and camera flyovers.
- Dialogue: a hinged jaw or two mouth facets; emotion through head tilt and pose.

**Palette:** A clean limited palette of 5–7 colours; one hard key light so facets read clearly. Store the palette as constants in the kit; scenes never invent colours.

**Typography and on-screen text:** Latin: extruded flat-shaded text in a geometric font (Space Grotesk or Outfit). Bangla: render on a canvas and map onto a faceted sign board. Write Bangla exactly as given, and check every conjunct renders correctly in a still frame.

**Characters:** Every person is a faceted polygon figure: angular head, flat-shaded facets, blocky hair, simple eye facets, rigid limb segments that rotate at joints.

**Places:** Every location is built from flat-shaded facets with visible polygon edges and a limited clean palette; never textures or fine detail.

**Effects and objects:**

| In the script | Build it as |
| --- | --- |
| Water | flat faceted water planes shifting in light |
| Fire | faceted flame cones flickering by scale |
| Smoke, steam | faceted puffs growing and fading |
| Rain, snow | thin flat polygon streaks |
| Lights, glow | a faceted light cone |
| Phones, screens | a faceted screen with simple shapes, no readable text |
| Signs, labels | blank faceted sign panels, no letters |
| Fast action | rigid faceted trails |

**Explainer devices** (numbers, data, history):

| Need | Retro Low-Poly version |
| --- | --- |
| Numbers, years, prices | extruded flat-shaded numbers |
| Charts, growth, comparison of amounts | faceted bars on a hill |
| Maps, countries, trade routes | an icosphere globe or a faceted terrain map |
| Timeline, eras | a path through the landscape, one area per era |
| Objects and icons | faceted props |
| A versus B | two props on faceted plinths |

**Camera:** good for this style: orbits, slow flyovers, dollies and cranes; the facets catch changing light nicely. Avoid: extreme close-ups of faces that need fine detail.

**Dialogue and lip movement:** Dialogue uses a simple hinged jaw or two mouth facets; emotion through head tilt and pose.

**Sound flavour** (if you add effects): clean, slightly synthetic foley.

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

1. Every visual comes from the Retro Low-Poly style kit. No default UI widgets, emoji, stock icons or system fonts on screen.
2. Real photos and video from the user are references only; rebuild them in Retro Low-Poly.
3. Image prompts you write for the user start with the Retro Low-Poly medium line and must not contain these words: 16-bit / 8-bit, 3D, ABS, Ben-Day, CGI, India ink, anime, baseplate, brick, cartoon, cel / cel-shaded, clay, cold-press, colored-pencil, comic, crosshatch, dither, feature-film, film grain, fingerprint, four-fingered, global illumination, gouache, halftone, lineless, minifigure, motion-graphics, paper grain, pigment, pixel, plasticine, sculpted, shader, spot-black, sprite, stop-motion, storybook, stud, subsurface, toy, vector, watercolor.
4. Leave out brand, studio and artist names in prompts. Only use real logos the user supplies, redrawn in the style if needed.

## 9. QA before preview and final (Phase 4)

**Retro Low-Poly-specific checks:**
- flatShading is on for every mesh.
- No textures anywhere.
- The palette stays limited.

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
Research basis (checked 27 Nov 2026): Remotion released official Agent Skills for Claude Code in January 2026 and is free for individuals and teams of up to 3 (remotion.dev); code-rendered video pipelines sync scenes to VO using word-level timestamps. The style cues follow the Retro Low-Poly research in the companion prompt bible.
