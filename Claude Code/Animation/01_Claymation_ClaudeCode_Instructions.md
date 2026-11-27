# 1. Claymation: Claude Code animation instructions

> **বাংলায় ব্যবহার:** আপনার স্ক্রিপ্ট, এই MD ফাইল আর (থাকলে) ভয়েস ওভার অডিও একটা ফোল্ডারে রাখুন। সেই ফোল্ডারে Claude Code খুলে লিখুন: *"Read 01_Claymation_ClaudeCode_Instructions.md. Turn my script into a complete Claymation animation. Start with Phase 1."* Claude Code প্রথমে VO অনুযায়ী অ্যানিমেশন প্ল্যান দেবে আর কোন ছবি বা রিসোর্স দিলে ভালো হয় তা বলবে। আপনি রিসোর্স দিতে না পারলে লিখবেন: *"I can't provide assets. Use Path B."* তখন Claude Code সব কোডেই বানিয়ে প্ল্যান আপডেট করবে, তারপর পুরো ভিডিও রেন্ডার করবে।

Instructions for Claude Code. Last checked: 27 November 2026.

## 1. Your job

You are the director, animator and editor. The user gives you a script, usually a voice-over (VO) script of 1–5 minutes, for example an explainer like "The Evolution of Money". You turn it into a finished video that is animated from code and stays entirely in one style: a stop-motion film shot frame by frame on a physical miniature tabletop set, where every person, object and place is hand-sculpted plasticine.

Every frame, title, transition, chart and effect is Claymation. Never mix in another visual style. Never drop in real photos, stock footage or clip art as-is: any reference the user gives is redrawn or rebuilt in Claymation.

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
4. **Pick an animation for each beat** from the Claymation library in section 5. Say why it fits that line: what it shows, and what changes on the key word.
5. **Plan transitions** between beats (hard cuts, match cuts on action, and in-camera wipes by a foreground clay object passing the lens).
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

**Example: three beats of an Evolution of Money script in Claymation.**

| # | VO line | Est. time | Visual | Technique | Asset (Path A) |
| --- | --- | --- | --- | --- | --- |
| 1 | "Long before coins, people traded what they had for what they needed." | 0.0–5.2 s | Two clay villagers at a tabletop market swap a clay goat for a sack of clay grain; both nod in stepped poses. | Character pose swap + prop handoff | Pose sheet, 2 props, 1 set plate |
| 2 | "Then came coins: small, strong and easy to count." | 5.2–9.1 s | Lathe-turned clay coins drop onto a clay counter one per pose, each landing with a squash. | Objects dropping with impact | 1 prop |
| 3 | "Later, paper promised the same value in a much lighter form." | 9.1–13.9 s | A small clay press stamps a flat clay banknote with a blank seal; the note peels off the plate. | Object transform + camera follow | 1 prop, 1 set plate |

## 4. Resource request

Ask only for what clearly improves the result, ordered by value. For each item give: file name, what it is for, which beats use it, the spec, and a ready prompt the user can paste into an image generator (ChatGPT image, Gemini or similar).

**What helps Claymation most (Path A):**

- Character pose sheet per main character: 4–8 full-body key poses (standing, walking, pointing, holding, surprised), transparent background. Claude Code swaps them on twos, which suits this style.
- Prop sheet: each key prop (coins, notes, animals, tools) as its own transparent PNG.
- Set plates: 3–5 empty 1080×1920 backgrounds of the main locations, no people.
- Optional mouth sheet: 5 sculpted mouth shapes for the narrator character.

**Audio:**
- **VO recording (most important):** WAV or high-quality MP3, one file, no music under it. Without it, use a temporary text-to-speech voice for timing only and say so.
- **Music:** optional. If none is given, leave a clean bed for the user to add later, or use a simple royalty-free track only if the user provides one.

**Naming:** `char_[name]_poses.png`, `set_[place].png`, `prop_[thing].png`, `vo_full.wav`. Put everything in `assets/`.

**Spec:** PNG with a transparent background where possible, otherwise a plain flat white background (#FFFFFF), which you will key out. Sets are 1080×1920. Props are at least 1024 px on the long side.

**Prompt templates for the user's image generator.** Fill in the brackets and keep everything else word for word:

**Character pose sheet**

```text
Stop-motion miniature film still photographed on a physical tabletop set, hand-sculpted plasticine clay, 35mm motion-picture film look, crisp tactile detail. Character pose sheet: a hand-sculpted plasticine figure of [CHARACTER DESCRIPTION], warm matte clay skin with faint sculptor fingerprint ridges, small bead eyes, slightly oversized head and hands, solid sculpted hair with tool grooves, clothes as rolled and pressed clay with visible seams. Six full-body poses in one row: standing, walking, pointing, holding an object, surprised, happy. Same character and outfit in every pose, even spacing, transparent background (or plain flat white #FFFFFF if transparency is not available). No text or numbers.
```

**Background plate**

```text
Stop-motion miniature film still photographed on a physical tabletop set, hand-sculpted plasticine clay, 35mm motion-picture film look, crisp tactile detail. Empty background plate: a hand-built miniature tabletop set of [PLACE DESCRIPTION], every surface hand-sculpted plasticine with thumb-pressed texture, painted backdrop sky, practical miniature lights. No people. Vertical 9:16, 1080×1920. [PALETTE AND LIGHT]. Leave the lower third calm so characters can stand there. No text or numbers.
```

**Single prop**

```text
Stop-motion miniature film still photographed on a physical tabletop set, hand-sculpted plasticine clay, 35mm motion-picture film look, crisp tactile detail. One single [PROP] made in this style, centered, the whole object visible, transparent background (or plain flat white #FFFFFF). No text or numbers.
```

**Expression or mouth sheet**

```text
Stop-motion miniature film still photographed on a physical tabletop set, hand-sculpted plasticine clay, 35mm motion-picture film look, crisp tactile detail. Expression sheet for the same character: a hand-sculpted plasticine figure of [CHARACTER DESCRIPTION], warm matte clay skin with faint sculptor fingerprint ridges, small bead eyes, slightly oversized head and hands, solid sculpted hair with tool grooves, clothes as rolled and pressed clay with visible seams. Head only, six expressions in one row: neutral, talking mouth open, talking mouth half open, smiling, surprised, worried. Transparent background (or plain flat white #FFFFFF). No text or numbers.
```

**If the user says they can't provide assets:** switch to Path B. Re-issue the beat sheet with a "Path B" column showing what each asset becomes in code, keep the story and timing the same, then continue. Path B for this style: Everything is built from rounded primitives in three.js. Characters become simple bean-body puppets with sphere heads, bead eyes and swap mouths. The result is charming and tactile, but simpler than painted-quality figures.

## 5. The Claymation style kit (build this first)

Build one shared style module (`style/`) and use it for everything. No element may bypass it.

**Look:** hand-sculpted plasticine, fingerprint ridges, pressed seams, stepped 12-fps on-twos cadence with slight jitter, macro lens with miniature depth of field, 35mm film grain.

**Frame rate and motion cadence:** Render at 24 fps. Animate on twos: every pose is held for 2 frames (12 poses per second). Camera moves are stepped on twos as well.

**Tech stack:** three.js (pinned version, vendored locally) with soft shadows, or Remotion with @remotion/three. A lighter 2D fallback is canvas or SVG with relief-lighting filters.

**Renderer recipe:**
- Build every object from rounded primitives: spheres, capsules, rounded boxes, lathe shapes for coins and bowls. Avoid sharp edges.
- One shared material family: MeshStandardMaterial, roughness 0.75–0.9, metalness 0. Add a procedural bump/normal map made on a canvas from layered noise plus thumbprint whorl stamps, so every surface shows fingerprints.
- Hand-made 'boil': on every new pose, re-seed a tiny vertex displacement (under 0.5% of object size) and nudge transforms by a fraction of a pixel. Seed it from the pose index, so the render is repeatable.
- Light like a miniature set: one warm key (about 3200–4000 K) with soft shadows, a warm bounce fill and grounded contact shadows. Shallow depth of field is optional.
- Sets are tabletop dioramas: a floor slab with thumb craters and a painted backdrop plane for the sky.
- 2D fallback: blob shapes with noise-wobbled edges, plus an SVG feTurbulence + feDiffuseLighting relief filter for clay surface.

**Motion rules:**
- Stepped poses on twos; ease in and out between key poses.
- Squash and stretch of 5–15% on landings and pops.
- Dialogue: replacement mouths, 3–5 sculpted mouth shapes swapped on the beat of the voice.
- Blinks are eyelid swaps that last 2–4 frames.
- Never use motion blur. Fast moves use a stretched clay smear pose for one held frame.

**Palette:** Warm, earthy and tactile by default; take the script's colours and render them as matte painted clay. Light is practical miniature light: warm key, soft bounce, short grounded shadows. Store the palette as constants in the kit; scenes never invent colours.

**Typography and on-screen text:** Latin: Fredoka or Baloo 2 (rounded, chunky). Bangla: Baloo Da 2. Lettering is extruded or embossed with the same clay material, as if pressed from a clay slab. For Bangla in three.js, draw the text on a canvas (the browser shapes Bangla correctly) and use it as a bump and colour texture on a clay plaque. Never build Bangla from raw glyph geometry, because conjuncts break. Write Bangla exactly as given, and check every conjunct renders correctly in a still frame.

**Characters:** Every person is a plasticine puppet: matte clay skin, fingerprint ridges, bead or button eyes, slightly chunky proportions, hair as one sculpted mass, clothing as rolled clay with pressed seams. Hands have exactly five chunky fingers.

**Places:** Every location is a miniature practical set on a tabletop: sculpted clay walls, floors with thumb craters, small props, a painted backdrop for the sky. Name real miniature materials when clay is wrong for the object: paper, felt, wire, card.

**Effects and objects:**

| In the script | Build it as |
| --- | --- |
| Water | glossy clear resin or wrinkled cellophane, animated in stepped frames |
| Fire | sculpted orange-and-yellow clay flames replaced frame by frame |
| Smoke, steam | tufts of cotton wool on thin wire, moved in steps |
| Rain, snow | short clear resin streaks and tiny clay droplets |
| Lights, glow | small practical bulbs behind translucent clay |
| Phones, screens | a flat clay or card screen showing simple sculpted shapes, no readable text |
| Signs, labels | blank clay plaques and shapes, no letters |
| Fast action | stepped smear frames made of stretched clay, never motion blur |

**Explainer devices** (numbers, data, history):

| Need | Claymation version |
| --- | --- |
| Numbers, years, prices | chunky clay numerals pressed into a slab, popping in with a squash |
| Charts, growth, comparison of amounts | clay columns rising in stepped frames, each topped with a rounded cap |
| Maps, countries, trade routes | a clay relief map with pressed borders and small sculpted landmarks |
| Timeline, eras | a clay rope with bead markers and small date plaques |
| Objects and icons | small sculpted props on the tabletop |
| A versus B | two clay piles on a sculpted balance scale |

**Camera:** good for this style: slow trucks and dollies on a miniature track, gentle push-ins, locked-off tabletop wides, macro close-ups, low miniature-level angles. Avoid: fast whip pans, drone-style flying shots and very long continuous orbits; they break the miniature-set illusion.

**Dialogue and lip movement:** Dialogue uses replacement-mouth animation: the clay mouth swaps between a few sculpted shapes in stepped frames, slightly exaggerated.

**Sound flavour** (if you add effects): soft clay squish and tap foley, tiny footsteps on a wooden table, warm room tone.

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

1. Every visual comes from the Claymation style kit. No default UI widgets, emoji, stock icons or system fonts on screen.
2. Real photos and video from the user are references only; rebuild them in Claymation.
3. Image prompts you write for the user start with the Claymation medium line and must not contain these words: 16-bit / 8-bit, 3D, ABS, Ben-Day, CGI, India ink, anime, baseplate, brick, cartoon, cel / cel-shaded, cold-press, colored-pencil, comic, crosshatch, dither, facet, feature-film, four-fingered, global illumination, gouache, halftone, lineless, low-poly, minifigure, motion-graphics, paper grain, pigment, pixel, polygon, shader, spot-black, sprite, storybook, stud, subsurface, toy, vector, watercolor.
4. Leave out brand, studio and artist names in prompts. Only use real logos the user supplies, redrawn in the style if needed.

## 9. QA before preview and final (Phase 4)

**Claymation-specific checks:**
- No surface is perfectly smooth; the fingerprint bump shows at 100% zoom.
- Poses change only every 2 frames (check two consecutive frames are identical).
- No motion blur anywhere.
- Every object has a grounded contact shadow.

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
Research basis (checked 27 Nov 2026): Remotion released official Agent Skills for Claude Code in January 2026 and is free for individuals and teams of up to 3 (remotion.dev); code-rendered video pipelines sync scenes to VO using word-level timestamps. The style cues follow the Claymation research in the companion prompt bible.
