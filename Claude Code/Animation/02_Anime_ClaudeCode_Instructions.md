# 2. Anime: Claude Code animation instructions

> **বাংলায় ব্যবহার:** আপনার স্ক্রিপ্ট, এই MD ফাইল আর (থাকলে) ভয়েস ওভার অডিও একটা ফোল্ডারে রাখুন। সেই ফোল্ডারে Claude Code খুলে লিখুন: *"Read 02_Anime_ClaudeCode_Instructions.md. Turn my script into a complete Anime animation. Start with Phase 1."* Claude Code প্রথমে VO অনুযায়ী অ্যানিমেশন প্ল্যান দেবে আর কোন ছবি বা রিসোর্স দিলে ভালো হয় তা বলবে। আপনি রিসোর্স দিতে না পারলে লিখবেন: *"I can't provide assets. Use Path B."* তখন Claude Code সব কোডেই বানিয়ে প্ল্যান আপডেট করবে, তারপর পুরো ভিডিও রেন্ডার করবে।

Instructions for Claude Code. Last checked: 27 November 2026.

## 1. Your job

You are the director, animator and editor. The user gives you a script, usually a voice-over (VO) script of 1–5 minutes, for example an explainer like "The Evolution of Money". You turn it into a finished video that is animated from code and stays entirely in one style: a hand-drawn Japanese 2D animated film: clean line art and two-tone cel shading on characters, painterly gouache backgrounds.

Every frame, title, transition, chart and effect is Anime. Never mix in another visual style. Never drop in real photos, stock footage or clip art as-is: any reference the user gives is redrawn or rebuilt in Anime.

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
4. **Pick an animation for each beat** from the Anime library in section 5. Say why it fits that line: what it shows, and what changes on the key word.
5. **Plan transitions** between beats (hard cuts, smash cuts, quick held-frame cut-ins, and pans that travel from one painted background into the next).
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

**Example: three beats of an Evolution of Money script in Anime.**

| # | VO line | Est. time | Visual | Technique | Asset (Path A) |
| --- | --- | --- | --- | --- | --- |
| 1 | "Long before coins, people traded what they had for what they needed." | 0.0–5.2 s | A painted village market at golden hour: a girl hands a basket of rice to a farmer who offers a goat; held close-ups of both faces. | Character pose swap + prop handoff | Pose sheet, 2 props, 1 set plate |
| 2 | "Then came coins: small, strong and easy to count." | 5.2–9.1 s | Close-up of an open palm; coins drop in with small sparkle highlights. | Objects dropping with impact | 1 prop |
| 3 | "Later, paper promised the same value in a much lighter form." | 9.1–13.9 s | A gust lifts a drawn banknote over painted rooftops; the camera pans after it. | Object transform + camera follow | 1 prop, 1 set plate |

## 4. Resource request

Ask only for what clearly improves the result, ordered by value. For each item give: file name, what it is for, which beats use it, the spec, and a ready prompt the user can paste into an image generator (ChatGPT image, Gemini or similar).

**What helps Anime most (Path A):**

- Painted background plates for each location, 1080×1920, no characters (most valuable).
- Character model sheet: front, three-quarter and side views, plus 4–6 expressions.
- Key poses for the main actions, transparent background.
- Prop images, transparent background.

**Audio:**
- **VO recording (most important):** WAV or high-quality MP3, one file, no music under it. Without it, use a temporary text-to-speech voice for timing only and say so.
- **Music:** optional. If none is given, leave a clean bed for the user to add later, or use a simple royalty-free track only if the user provides one.

**Naming:** `char_[name]_poses.png`, `set_[place].png`, `prop_[thing].png`, `vo_full.wav`. Put everything in `assets/`.

**Spec:** PNG with a transparent background where possible, otherwise a plain flat white background (#FFFFFF), which you will key out. Sets are 1080×1920. Props are at least 1024 px on the long side.

**Prompt templates for the user's image generator.** Fill in the brackets and keep everything else word for word:

**Character pose sheet**

```text
Japanese 2D animated film still with fine dark-brown line art, crisp two-tone cel shading on the character and furniture, and painterly gouache background brushwork. Character pose sheet: a hand-drawn anime character: [CHARACTER DESCRIPTION], drawn with clean fine dark linework, two-tone cel shading, expressive eyes with a single highlight, hair drawn in solid clumps. Six full-body poses in one row: standing, walking, pointing, holding an object, surprised, happy. Same character and outfit in every pose, even spacing, transparent background (or plain flat white #FFFFFF if transparency is not available). No text or numbers.
```

**Background plate**

```text
Japanese 2D animated film still with fine dark-brown line art, crisp two-tone cel shading on the character and furniture, and painterly gouache background brushwork. Empty background plate: a painted anime background of [PLACE DESCRIPTION], gouache brushwork, detailed painted sky and light, flat cel-shaded props in front. No people. Vertical 9:16, 1080×1920. [PALETTE AND LIGHT]. Leave the lower third calm so characters can stand there. No text or numbers.
```

**Single prop**

```text
Japanese 2D animated film still with fine dark-brown line art, crisp two-tone cel shading on the character and furniture, and painterly gouache background brushwork. One single [PROP] made in this style, centered, the whole object visible, transparent background (or plain flat white #FFFFFF). No text or numbers.
```

**Expression or mouth sheet**

```text
Japanese 2D animated film still with fine dark-brown line art, crisp two-tone cel shading on the character and furniture, and painterly gouache background brushwork. Expression sheet for the same character: a hand-drawn anime character: [CHARACTER DESCRIPTION], drawn with clean fine dark linework, two-tone cel shading, expressive eyes with a single highlight, hair drawn in solid clumps. Head only, six expressions in one row: neutral, talking mouth open, talking mouth half open, smiling, surprised, worried. Transparent background (or plain flat white #FFFFFF). No text or numbers.
```

**If the user says they can't provide assets:** switch to Path B. Re-issue the beat sheet with a "Path B" column showing what each asset becomes in code, keep the story and timing the same, then continue. Path B for this style: Characters are drawn in code from clean shapes with two-tone cel fills; backgrounds are procedural painterly skies and simple painted shapes. The characters hold up well; backgrounds are simpler than painted plates.

## 5. The Anime style kit (build this first)

Build one shared style module (`style/`) and use it for everything. No element may bypass it.

**Look:** fine dark line art, two-tone cel shading, gouache-painted backgrounds, limited animation on twos over smooth 24-fps background pans, single-highlight eyes.

**Frame rate and motion cadence:** Render at 24 fps. Characters animate on twos (12 drawings per second), idle holds on threes; background pans and camera moves run every frame for smoothness.

**Tech stack:** SVG or canvas 2D (Remotion or a plain page). Painted backgrounds are where user-supplied images help most.

**Renderer recipe:**
- Characters are vector paths with a dark brown line (2–3 px at 1080 width, round joins).
- Two-tone cel shading: a base fill plus one shadow shape per body part, clipped to the part. Shadows are shapes, never gradients. Add small sharp highlight shapes on hair and eyes.
- Backgrounds: painted plates (Path A), or a procedural painterly canvas (Path B): hundreds of seeded semi-transparent brush dabs, layered skies with cloud masses built from overlapping circles.
- Multiplane depth: 3–5 layers moving at different parallax rates.
- Light effects: a soft bloom (a blurred copy blended with screen) around the sun and lamps.

**Motion rules:**
- Limited animation: key poses with few inbetweens, held drawings, motion on twos.
- Dialogue: 3 mouth shapes, head mostly still, eyes and brows act.
- Secondary motion (hair, ties, skirts) on twos.
- Speed lines and smear drawings for fast action; quick held cut-ins on reactions.
- Camera pans and push-ins are smooth (every frame), even while characters are on twos.

**Palette:** Clear, fresh colour with painted skies; shadows are a single cooler tone. Pick one light direction per scene and keep it. Store the palette as constants in the kit; scenes never invent colours.

**Typography and on-screen text:** Latin: M PLUS Rounded 1c. Bangla: Hind Siliguri SemiBold. Lettering is clean white with a dark outline, popping in with a short scale-in, or drawn into the scene as a painted sign. Write Bangla exactly as given, and check every conjunct renders correctly in a still frame.

**Characters:** Every person is a hand-drawn character: clean fine line art, two-tone cel shading (one light, one shadow tone), large expressive eyes with one sharp highlight, hair drawn in solid clumps, simplified hands with five clearly drawn fingers.

**Places:** Every location is a painted background with gouache brushwork and rich painted skies; props and furniture that the characters touch get line art and cel shading like the characters.

**Effects and objects:**

| In the script | Build it as |
| --- | --- |
| Water | painted water with crisp white cel highlights and drawn ripple lines |
| Fire | hand-drawn flame shapes with two-tone cel shading on twos |
| Smoke, steam | drawn smoke clumps with soft painted edges |
| Rain, snow | thin drawn rain streaks and splash crowns, painted wet reflections |
| Lights, glow | painted bloom around light sources |
| Phones, screens | a drawn screen with simple glowing shapes, no readable text |
| Signs, labels | blank painted sign shapes, no letters |
| Fast action | drawn speed lines and smear frames |

**Explainer devices** (numbers, data, history):

| Need | Anime version |
| --- | --- |
| Numbers, years, prices | bold clean titles over a held frame with a painted background |
| Charts, growth, comparison of amounts | hand-drawn bars on a classroom board inside the scene |
| Maps, countries, trade routes | a painted map unrolled on a desk, camera pushing in |
| Timeline, eras | a long pan across painted scenery, one era per area |
| Objects and icons | drawn props held up by the character in close-up |
| A versus B | two held close-ups cut back and forth |

**Camera:** good for this style: lateral pans over painted backgrounds, tracking shots with multiplane parallax, push-ins on faces, low heroic angles, still held frames with small movements. Avoid: long continuous orbits around a character; they force volume changes that break the drawn look.

**Dialogue and lip movement:** Dialogue uses limited mouth flaps: two or three drawn mouth shapes, the head mostly still, eyes and brows carrying emotion.

**Sound flavour** (if you add effects): clean drawn-world foley, wind, cicadas or room tone matching the scene.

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

1. Every visual comes from the Anime style kit. No default UI widgets, emoji, stock icons or system fonts on screen.
2. Real photos and video from the user are references only; rebuild them in Anime.
3. Image prompts you write for the user start with the Anime medium line and must not contain these words: 16-bit / 8-bit, 3D, ABS, Ben-Day, CGI, India ink, baseplate, brick, cartoon, clay, cold-press, colored-pencil, comic, crosshatch, dither, facet, feature-film, film grain, fingerprint, four-fingered, global illumination, halftone, lineless, low-poly, minifigure, motion-graphics, paper grain, pigment, pixel, plasticine, polygon, sculpted, shader, spot-black, sprite, stop-motion, storybook, stud, subsurface, toy, vector, watercolor.
4. Leave out brand, studio and artist names in prompts. Only use real logos the user supplies, redrawn in the style if needed.

## 9. QA before preview and final (Phase 4)

**Anime-specific checks:**
- Line weight is constant across shots.
- Shadow shapes do not flicker between drawings.
- Characters step on twos while the background pan stays smooth.
- Faces stay on-model between shots.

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
Research basis (checked 27 Nov 2026): Remotion released official Agent Skills for Claude Code in January 2026 and is free for individuals and teams of up to 3 (remotion.dev); code-rendered video pipelines sync scenes to VO using word-level timestamps. The style cues follow the Anime research in the companion prompt bible.
