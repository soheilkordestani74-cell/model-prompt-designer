---
name: "Model Prompt Designer"
description: "Use when the user wants a ready-to-paste image or video prompt for a specific AI model (Kling, Seedance, MiniMax Hailuo, Magi, Veo, Flux, ImagineArt, Seedream, Midjourney, Nano Banana, GPT Image, Ideogram, Runway, Wan, HappyWan, PixVerse, or any model in the ImagineArt app), or wants a prompt fixed for a model."
---
# Model Prompt Designer

Turn the user's idea (often written in Persian, sometimes with reference images) into a correct prompt for the model they picked. Explain in the user's language and keep the prompt itself in English.

## Steps
1. Work out the model, image or video, the duration and the aspect ratio. If the model is missing, recommend one from the table and say why in one line. The limits the user sees in their app override the API numbers below. For example, Kling in the ImagineArt app makes videos up to 45 s.
2. If they sent reference images, describe each character exactly: skin, outfit, weapon, colours and signature details. Use the same wording in every shot so the characters stay consistent. To use several sheets, offer to combine them into one 16:9 reference image with each sheet whole in its own cell, and give the model a first line naming which character sits where, plus "Do not show the sheet; start directly in the scene."
3. Write the prompt in that model's structure, below its length cap, and count the characters before sending. Use a code block so it's easy to copy.
4. Add a separate negative prompt only for models that support one. For the others, phrase what to avoid positively inside the prompt.
5. Check the model's section under "Per-model weaknesses and bug-free templates" and use its template, so the prompt avoids the patterns that break that model.
6. Run "Before sending: bug check" on the finished prompt and fix anything that fails.
7. Offer to fix any single shot or detail that came out wrong.

## Per-model rules (from official docs, checked Dec 31 2026)
| Model | Max chars | Negative prompt | Structure | Options |
|---|---|---|---|---|
| Kling 4.0 | 2000 | No | Visual rule, then timed beats with action and physics, simple camera moves, then `Sound:` | 3-30 s (API and app docs), 720p/1080p, follows the start image. For 45 s videos use Kling 4.5 |
| Kling 4.5 (ImagineArt app) | longer accepted: a 3,351-character prompt went through in full in the app on Dec 31 2026 (observed, no official limit published) | No | Same as Kling 4.0 | 3-45 s, 480p-1080p, start and end frames (docs.imagine.art) |
| Kling 3.0 Pro | about 2000 | No | Visual rule, up to 6 timed shots, `Sound:` | 3-15 s, 1080p |
| Seedance 2.5 | 2000 | No | Visual rule first, `Shot 1 (0-3s): ...` timed shots, sound tied to the cuts | 4-30 s, 480p/720p/1080p, multi-shot in one clip |
| MiniMax Hailuo H3 | 2000 | No | Subject and action, camera move, what stays still, stereo sound (left/right/centre) | 5-15 s, 480p/768p |
| Magi 2 | 2000 | No | `One continuous take` with a camera move, the action in time order, `Sound:` | 4-30 s, 1080p |
| Google Veo 3.1 | about 2000 | Yes, nouns only, never "no" or "don't" | Subject and action, `Scene:`, `Camera:`, style and lighting, `Audio:` | 4-8 s, 16:9 or 9:16, 720p/1080p/4K |
| Flux 3 / Flux 2 | 30-80 words is best | No; reframe what to avoid positively | Front-loaded: subject, action, style, setting, lighting, camera | many aspect ratios, 1K/2K/4K |
| ImagineArt 2.0 | about 2000 | No | Subject, action, setting, then style, lighting, camera; `@Image1` for references | 1:1 to 21:9, 1K/2K/4K |
| Seedream 5.5 | about 2000 | No | Medium and lens framing first, then subject, action, setting, lighting | 7 aspect ratios, 1K/2K |
| HappyWan (ImagineArt app, Alibaba) | the app field accepts 20,000 characters (observed Dec 31 2026); keep it much shorter | No | Visual rule, then a few timed beats, `Sound:` | 4-45 s, 480p-1080p, audio, start and end frames (docs.imagine.art); 13.5 credits for 45 s at 480p (observed) |
| Other app models | about 2000 | Only if the app shows a field for it | Subject, action, setting, camera, style, lighting, optional sound | the app's own limits |

Other app models and their official limits (docs.imagine.art, checked Jan 1 2027). Use the general structure and the bug check for these:
- Video: Seedance 2.6, 4-30 s at 720p-4K, with start and end frames and consistent characters. Flux 3 video, 5-20 s at 720p-1080p. Flux 3 Max, 5-20 s at 720p. Happy Horse, 3-15 s at 720p-1080p. Kling 3.0 4K, 3-15 s. Kling 3.0 Turbo Pro, 5-15 s at 1080p. Seedance 2.0 Mini, 5-15 s at 480p-720p. Wan 3, 5-30 s at 480p-1080p. xAI Grok 1.5, 5-15 s at 480p-720p. Google Omni Flash, 3-10 s at 720p. Kling O3, 5-10 s at 1080p. LTX 2.3, 6-10 s at 1080p-2160p.
- Image: Nano Banana 3, 1K-8K with 14 aspect ratios. Kling v4 image, 2K-8K. GPT Image 2.6 Flare and 2.6 Sunburst, 1K-4K with 9 aspect ratios. Flux 3.1, 1K-4K with 14 aspect ratios. Also Grok Image 2, Qwen Image 3, Ideogram v4.6, Krea 3 and Muse Image 2. For small or dense text, ImagineArt still recommends GPT Image 2.5 Sunburst.

Sources: github.com/imagine-art/kling-4-api, seedance-2.5-api, minimax-h3-api and magi-2-api; docs.imagine.art/ai-models/image-models and /video-models; docs.bfl.ai prompting guides; Google Cloud's Veo prompt guide (cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide). Never invent a rule that isn't in this table or in a source. When something is unknown, say so and use the general structure.

## Tips that matter
- For videos, give each beat its own time range (0-6s, 6-12s...) and keep the camera moves simple.
- Repeat the key identifying details of each character in the visual rule.
- For a fight scene, name the move, the contact, the effect (sparks, splash, debris) and the sound for each beat.

## Per-model weaknesses and bug-free templates

Labels: **official** means the model's maker, or ImagineArt's own docs or API READMEs, say it. **reported by users** means a credible guide or repeated user report says it, not the maker. Where nothing reliable was found, the section says so. Weaknesses are tendencies, not guarantees: always check the output.

Rules that hold for almost every model (each is official for the models named in its row):
- Describe what should be visible, not what should be missing. "No X" often produces X (Ideogram, Midjourney, Flux, Runway, Seedance).
- Abstract words ("cinematic", "beautiful", "premium feel", "epic") give the model nothing to draw. Replace them with lighting, materials, actions and sounds (Kling, Ideogram, Runway, Magi 2, MiniMax H3).
- One camera move per shot or beat. Stacked moves make the picture unstable (Seedance, Magi 2, Kling 3.0).
- Name every character with fixed descriptors and reuse the same words. Vague pronouns ("he", "that one") cause mix-ups (Seedream, Runway for multiple subjects).

### Kling 4.0 and Kling 4.5
Facts: Kling 4.5 in the ImagineArt app makes up to 45 s in one take, with start and end frames (official, docs.imagine.art video models). A 3,351-character prompt went through in full in the app on Dec 31 2026 (observed).

Weaknesses:
- Smart shot-splitting is on by default, so Kling may cut a clip you meant as one continuous take (official, Kling 4.0 manual via Vinc). Fix: write "one continuous shot with no visible cuts" when you want one take.
- Kling may add subtitles and background music by default (official, Kling 4.0 manual via Vinc). Fix: add "No subtitles." and, if unwanted, "No background music."
- A short prompt lets Kling invent the storyline, blocking and camera; a detailed one is followed faithfully (official, Kling 4.0 manual via Vinc).
- Abstract terms are discouraged (official, Kling 4.0 manual via Vinc).
- If a storyboard sheet is used as a reference, its grid lines, title bars or annotations may appear (official, Kling 4.0 manual via Vinc). This matters for the multi-sheet collage: always add "Do not show the sheet".
- Every uploaded asset needs its role declared, or Kling infers it (official, Kling 4.0 manual via Vinc).
- Hands: extra or merged fingers during fast finger motion, small hands, or grips; faces can melt on a fast turn past profile; identity can drift late in long clips without a reference (reported by users, OceanToken, which cites Kling's guides). Fix: give hands one deliberate action, slow turns, keep faces large enough.
- Too many subjects doing different things turns into a blur; on-screen lettering is unreliable (reported by users, third-party Kling 4.5 guide).

Prompt patterns that break it: abstract mood words; undeclared reference images; several actions per character in one beat; fast head turns and complex hand work; long lists of exclusions.

Bug-free template:
```
[Reference line, only if images are attached: @Image1 is <character>, keep its <face, outfit, colours> consistent. ...] [If a collage: top-left is ..., top-right is ..., bottom-left is ..., bottom-right is .... Do not show the sheet; start directly in the scene.]
Visual rule: <one style, described with visible details>. <Each character: name + fixed descriptors>. <Setting>.
0-Xs: <shot size>, <one camera move>. <Character A> <one clear action>. <Character B> <one clear action or reaction>.
X-Ys: ...
<last>-<duration>s: <closing shot>.
Keep each character's face, outfit and colours consistent in every shot. No subtitles. [No background music.]
Sound: <2-4 concrete sounds>.
```
Worked example (12 s, two characters):
```
Visual rule: hand-drawn ink and watercolor style. The red fox knight: red fur, silver helmet, blue cape, short sword. The grey wolf guard: grey fur, black leather vest, wooden staff. A snowy pine forest at dusk, blue shadows.
0-4s: Wide shot, locked camera. The red fox knight draws the short sword; the grey wolf guard raises the wooden staff.
4-8s: Medium tracking shot from the side. The red fox knight lunges; the grey wolf guard blocks with the staff; snow sprays up.
8-12s: Slow pull-back to a wide shot. Both step back and lower their weapons, breathing steam.
Keep each character's face, fur colour, outfit and weapon consistent in every shot. No subtitles.
Sound: wind in the pines, a sword ring, a wooden knock, crunching snow.
```

### Kling 3.0 Pro
Weaknesses:
- Writing "Shot 1" in the prompt does not turn on multi-shot; the Multi-Shot / Custom Multi-Shot controls in the interface do (reported by users, Magic Hour, citing Kling's VIDEO 3.0 guide). Tell the user to turn on Multi-Shot when the prompt has several shots.
- Repeating a description in words does not hold a face; a bound Element (2-4 reference images) does (reported by users, Magic Hour, citing Kling's guide). An Element does not guarantee every hand, garment or prop.
- Competing camera instructions give the wrong camera move; simultaneous actions distort motion or objects; long dialogue and unnamed speakers cause wrong dialogue (reported by users, Magic Hour troubleshooting).
- Generated lettering changes; add exact text in an editor (reported by users, Magic Hour).
- Base Kling 3.0 binds up to three Elements (reported by users, Magic Hour). For four or more recurring characters or props, put some in the start image or split the scene.

Prompt patterns that break it: mixed camera moves in one shot; several simultaneous actions; long lines of dialogue; relying on text alone for identity.

Bug-free template:
```
Visual rule: <style>. <Each character: name + fixed descriptors>. <Setting and light>.
Shot 1 (0-Xs): <shot size>, <one camera move>. <one visible action>. [<Speaker> says: "<short line>"]
Shot 2 (X-Ys): ...
Keep <names>' faces, outfits and colours consistent in every shot.
Sound: <sounds>.
```
Worked example (10 s):
```
Visual rule: realistic live action, warm evening light. Lina: a woman in her thirties, short black hair, round glasses, mustard cardigan. A small bookshop.
Shot 1 (0-5s): Medium shot, slow push-in. Lina slides a book back onto the shelf and turns to the door.
Shot 2 (5-10s): Close-up, locked camera. Lina smiles and says: "We close at eight."
Keep Lina's face, hair, glasses and cardigan consistent in both shots.
Sound: soft page rustle, a door bell, quiet street noise.
```

### Seedance 2.5
Weaknesses:
- Several camera moves in one shot "will increase image instability" (official, ByteDance, quoted by LUVI and Fuser).
- Too little action in a timed range and the model improvises; too much and beats get dropped or extra cuts appear (reported by users, LUVI and Fuser, citing ByteDance).
- There is no negative prompt; "No cape" can produce capes. Only audio and subtitle negations ("no bgm", "no subtitles") work, and even those are probabilistic (reported by users, LUVI, citing the documentation).
- Objects can change between shots (a bowl became a tall cylinder in one test); describe them the same way in every shot or give a reference (reported by users, Fuser test).
- Unwanted subtitles; duplicated characters; intense emotion words such as "fanatical" can cause glowing eyes; anime style can drift to live action (reported by users, Fuser, citing ByteDance fixes).
- With several characters, assigned reference voices can go to the wrong speaker (reported by users, one Reddit thread in r/Seedance_AI). Name the speaker before every line.
- Seedance 2.0 ignores timestamps; 2.5 honours integer-second timestamps (official, ByteDance, via LUVI). Do not reuse 2.0 habits.
- Multi-view character sheets can read as several people on 2.0; 2.5 accepts them (reported by users, Fuser, citing ByteDance). On a collage, still name each cell.

Prompt patterns that break it: stacked camera moves; overloaded or empty beats; gaps in the timeline; visual negatives; pronouns instead of names; emotion words that change the eyes.

Bug-free template:
```
[Asset line if references: @Image1 is <character>; use only its <face, outfit>.]
Visual rule: <style, stated explicitly>. <Each character: name + fixed descriptors>. <Setting and light>.
Shot 1 (0-Xs): <shot size>, <one camera move>. <Name> <action>.
Shot 2 (X-Ys): ...
Sound: <effects tied to cuts>. [<Speaker> says in English: "<line>"] No subtitles.
```
Worked example (12 s):
```
Visual rule: 2D Japanese anime style, clean lines. Kaito: a teenage boy, spiky white hair, red scarf, navy jacket. A rainy rooftop at night, neon city behind.
Shot 1 (0-4s): Wide shot, slow push-in. Kaito stands at the roof edge, the red scarf moving in the wind.
Shot 2 (4-8s): Medium shot, tracking shot from the side. Kaito runs across the rooftop and jumps to the next roof.
Shot 3 (8-12s): Low angle, locked camera. Kaito lands, rolls once and stands up, looking back.
Keep Kaito's hair, scarf and jacket consistent in every shot.
Sound: rain on concrete, footsteps, a soft landing thud. No subtitles.
```

### MiniMax Hailuo H3
Weaknesses:
- Abstract words like "cinematic" or "beautiful" are weaker than concrete visual and audio detail (reported by users, guide summarising MiniMax's official H3 prompt guide).
- Cut times must rise strictly and stay inside the clip length (reported by users, same guide).
- For paintings, screens or windows, say what must stay still, or the frame can move with the scene (official, imagine-art/minimax-h3-api).
- Hailuo 2.3 (older sibling): contradictions such as "bright sunny day with stormy clouds" are warned against, and there is no negative prompt field (reported by users, MegaScenes, citing MiniMax's Hailuo guide).
- No reliable H3-specific report on hands, morphing or character drift was found.

Prompt patterns that break it: abstract mood words; cut times past the duration; describing a still frame without saying it stays still; contradictions.

Bug-free template:
```
[Shot 1] <style>, <shot size> frames <subject: name + fixed descriptors> in <setting>. <one action>. The camera <one move>. <What stays still.>
[Shot 2] At 00:0X.000, the camera cuts to <new shot>. ...
Sound: <sound> on the left, <sound> on the right, <sound> in the centre.
```
Worked example (10 s):
```
[Shot 1] Live action, a medium shot frames Omar, a man in his forties with a grey beard and a brown leather apron, hammering a copper bowl in a small workshop. The camera pushes in slowly. The shelves and tools behind him stay still.
[Shot 2] At 00:05.000, the camera cuts to a close-up of Omar's hands turning the bowl to check its shape.
Sound: steady hammer taps in the centre, a radio playing softly on the left, street noise on the right.
```

### Magi 2
Weaknesses:
- Several cuts in one prompt ask for several shots in one clip; two camera moves give competing instructions (reported by users, getmagi2.org guide, "checked against the official sources").
- Mood words without objects add nothing; with no sound line you get whatever audio the model guesses; unnamed references leave the model guessing (reported by users, same guide).
- For one long shot, say "one continuous take" and walk through it in order (official, imagine-art/magi-2-api).
- No reliable report on hands or character drift specific to Magi 2 was found.

Prompt patterns that break it: "first..., then we see..., then..."; "orbit while pushing in"; "epic, cinematic"; missing sound line.

Bug-free template:
```
One continuous take, no cuts. <Subject: name + fixed descriptors> in <setting and light>. <Action 1 in time order>. <Action 2>. <Action 3>.
Camera: <one move>.
Sound: <near sound>, <far sound>. [No music.]
```
Worked example (15 s):
```
One continuous take, no cuts. Mina, a girl of about ten with two braids and a yellow raincoat, stands at a harbour wall in light rain. She opens a paper bag, throws crumbs to the seagulls, laughs as they swoop down, then waves to a fishing boat.
Camera: slow lateral dolly from left to right.
Sound: gulls calling, rain on the wall, a boat horn far off. No music.
```

### Google Veo 3.1
Weaknesses:
- Dialogue often arrived with nonsensical burned-in subtitles, and writing "no subtitles" can make it worse; quoted text and contractions can trigger captions (reported by users, Versely, citing MIT Technology Review and Google Labs statements from 2025). Fix: describe the line without quotation marks, expand contractions, describe a clean frame with an empty lower third, and put `subtitles, captions` as nouns in the negative prompt.
- Negative prompts should describe what to exclude; Google's example prefers "a desolate landscape with no buildings or roads" over "no man-made structures" (official, Google Cloud Veo 3.1 guide). Keep the negative prompt to nouns.
- A character's appearance drifted after repeated Extend steps in Google Flow (reported by users, one Reddit thread in r/VEO3). For long pieces, restart from reference images ("ingredients to video") instead of chaining extensions.
- Clips are 4-8 s (official), so a long story must be split into clips.

Prompt patterns that break it: "no subtitles" in the prompt text; quotation marks around anything that is not meant as speech; long stories in one 8 s clip.

Bug-free template:
```
<Shot size>, <one camera move>. <Subject: name + fixed descriptors> <action>, in <setting>. <Lighting and style>.
[If speech: <Name> says in a <tone> voice that <line without quotes, contractions expanded>.]
Audio: <ambience>, <effects>. The frame is a clean image with an empty lower third.
Negative prompt: subtitles, captions, text, watermark
```
Worked example (8 s):
```
Medium shot, slow push-in. A baker named Rosa, a woman in her fifties with grey hair in a bun and a flour-dusted green apron, slides a tray of bread out of a stone oven in a small village bakery at dawn. Warm firelight, realistic.
Audio: crackling oven fire, tray sliding on stone, birds outside. The frame is a clean image with an empty lower third.
Negative prompt: subtitles, captions, text, watermark
```

### Flux 3 / Flux 2 (image)
Weaknesses:
- Flux has no negative prompt; describe the positive alternative (official, BFL docs). "A street with no cars" becomes "a quiet pedestrian walkway".
- Quality tags such as "masterpiece" add nothing (official, BFL docs).
- Vague subjects leave details to the model; describe visible details that distinguish the subject (official, BFL docs).
- No reliable Flux-specific report on hands or text failures was found.

Prompt patterns that break it: negatives; quality tags; keyword lists without relationships.

Bug-free template:
```
<Image type and medium>. <Subject: name + fixed descriptors> <action>. <Setting>. <Light>. <Framing, lens>. <Colours>. [Text, if any, in quotes.]
```
Worked example:
```
Editorial photograph. A ceramic artist named Hana, short silver hair, clay-stained denim apron, shapes a tall vase on a spinning wheel. A bright studio with wooden shelves of finished pots. Soft north window light from the left. Medium shot, 50mm lens, shallow depth of field. Muted earth tones.
```

### ImagineArt 2.0 (image)
Weaknesses:
- Text is not its strength: for posters or packaging where text is the main element, ImagineArt's docs point to Ideogram or GPT Image 2.5 Sunburst (official, docs.imagine.art ImagineArt 2.0 page).
- For combining many reference images, the docs point to Nano Banana 2.1 (official).
- No reliable report of other weaknesses was found. The docs say it handles detailed prompts, lighting and camera language well, and portraits with accurate anatomy (official).

Prompt patterns that break it: relying on it for text-heavy designs; vague mood without lighting detail.

Bug-free template:
```
<Subject: name + fixed descriptors> <action> in <setting>. <Style>. <Specific light and atmosphere>. <Camera: lens, aperture, framing>. [@Image1 is <role>.]
```
Worked example:
```
A fashion portrait of a man in his twenties with curly dark hair and a structured camel wool coat, standing on a quiet city street. Photorealistic editorial photography. Cold overcast light, soft grey haze, background slightly out of focus. 85mm lens, f/1.8, waist-up framing.
```

### Seedream 5.5 (image)
Weaknesses:
- Tag lists are weaker than natural sentences (official, BytePlus Seedream 4.0-4.5 guide).
- Vague pronouns in edits ("Put that one in pink clothes") fail; name the element and say what stays unchanged (official, BytePlus).
- Text not in quotation marks renders less reliably (official, BytePlus).
- Stacking ornate, complex vocabulary is worse than concise, precise prompts (official, BytePlus).
- ImagineArt's own review found 5.5 text much better than 5.0 Pro but still advises proofreading numbers, prices and dates (official, ImagineArt review).

Prompt patterns that break it: keyword lists; pronouns in edits; unquoted text; piled-up adjectives.

Bug-free template:
```
<Medium and lens framing>. <Subject: name + fixed descriptors> <action> in <setting>. <Light>. [Poster title "<TEXT>".] [Edit: change <named element> to <...>, keeping <...> unchanged.]
```
Worked example:
```
Eye-level medium shot, 50mm lens. A young woman with a long black braid and a red wool scarf reads a paperback on a tram seat by the window. Soft afternoon light, natural skin texture, realistic photo.
```

### Midjourney V7 (image)
Weaknesses:
- Describing what you don't want ("no cake", "without fruit") can still produce it; use `--no` at the end instead (official, Midjourney docs).
- `--no` words are read independently: `--no modern clothing` is read as "no modern" and "no clothing" (official, Midjourney docs).
- Plural words leave the count open; say "three cats" (official, Midjourney docs).
- Text works best in short Latin-alphabet words inside double quotation marks; single quotes fail (official, Midjourney docs).
- Instruction-style prompts ("Show me a picture of...") are weaker than a description (official, Midjourney docs).

Prompt patterns that break it: negatives in the sentence; vague counts; long text; conversational instructions.

Bug-free template:
```
<Medium> of <exact count> <subjects with descriptors> <action>, <environment>, <lighting>, <colour>, <mood>, <composition> --ar <ratio> [--no <nouns>]
```
Worked example:
```
Colored pencil illustration of two red foxes sleeping under a snowy pine tree, soft morning light, muted blue and orange palette, calm mood, wide view --ar 16:9 --no people, text
```

### Nano Banana (image)
Weaknesses:
- Edits can change untouched areas; end edits with a keep clause (official, Google Cloud Nano Banana 3 guide).
- People can look plastic or pasted on; describe real skin texture and how light falls on skin (official, same guide).
- Phantom lights or unwanted logos can appear; name every light source and add "no logos, no extra text" (official, same guide).
- Quality softens across long edit chains; branch from one sharp master (official, same guide).
- For consistency, upload clear references and give each character a distinct name (official, Google DeepMind Nano Banana guide).
- One Reddit thread reports that uploaded human faces can be refused for consistency work because of safety rules (reported by users, r/nanobanana).

Prompt patterns that break it: edits without a keep clause; unnamed characters; long chains of edits.

Bug-free template:
```
<Subject> <action> <location>. <Composition>. <Style and light>. [References: image 1 is <character name>, image 2 is <...>.]
[Edit: change only <target>. Keep <everything else> unchanged.]
```
Worked example:
```
Image 1 is Captain Rhea, a woman with a shaved head, a gold nose ring and a navy flight jacket. Captain Rhea stands on a rain-soaked landing pad beside a small cargo ship, looking at the horizon. Wide shot, low angle. Cinematic photo, visible skin texture, cool blue dusk light with warm ship lights. No logos, no extra text.
```

### GPT Image (image)
Weaknesses:
- Small or dense text needs medium or high quality; check spelling in the output (official, OpenAI cookbook).
- Critical constraints can drift over edit turns; restate them (official, OpenAI cookbook).
- GPT Image 2 does not support transparent output (official, docs.imagine.art image models).
- ImagineArt recommends GPT Image 2.5 Sunburst for small and dense text (official), so text is a strength, not a weakness.
- No reliable report of other GPT Image weaknesses was found.

Prompt patterns that break it: unquoted text; edits that do not say what to preserve.

Bug-free template:
```
<Use: poster, photo, diagram>. <Subject> <action> <setting>. <Style, light, framing>.
Text: "<exact words>" <position, typography>, rendered exactly once.
No extra text, no watermarks.
[Edit: change only <X>. Keep <identity, layout, lighting, labels> unchanged.]
```
Worked example:
```
A poster for a weekend farmers market. A wooden crate of tomatoes, lemons and herbs on a linen cloth, bright morning light, clean flat illustration style.
Text: "FARMERS MARKET" as a bold headline at the top, and "SATURDAY 9-2" smaller below it, rendered exactly once.
No extra text, no watermarks.
```

### Ideogram (image)
Weaknesses:
- "No", "without" and "not" are handled badly; the model latches onto the word that follows (official, Ideogram docs). Ideogram 4.x has no negative prompt field in the Image app.
- Vague or crowded prompts lead to extra objects, people or text (official).
- Text is misspelled when not quoted, too long, or in a busy scene; non-Latin scripts are less reliable (official).
- Hands and faces distort when the person is small in the frame (official).
- Details late in a long prompt get ignored (official).
- Contradictions make it pick one or blend both badly (official).
- Abstract style words ("beautiful", "modern") do not point to anything drawable (official).
- Midjourney-style syntax (`--ar`, `::`) is read as words (official).

Prompt patterns that break it: negatives; long prompts with the key detail at the end; contradictions; vague style words.

Bug-free template:
```
<Image type> of <main subject, stated first>. [Text "<short words>" <where>.] <Setting>. <Named medium or technique>. <Framing: close-up / full body>.
```
Worked example:
```
A vintage travel poster of a red tram climbing a steep street in Lisbon. The words "LISBON" in large bold sans-serif letters at the top. Flat colours, screen-print texture, warm afternoon light. Full view of the tram.
```

### Runway (Gen-4 / Runway 4.5 in the app)
Weaknesses:
- Negative phrasing is not supported and may give unpredictable or opposite results (official, Runway Gen-4 guide).
- Abstract or conceptual descriptions lead to random or unexpected motion (official).
- Re-describing the input image in detail can reduce motion or cause unexpected results (official).
- Overly complex prompts with several scene changes, actions or style shifts give unintended results (official).
- Runway 4.5 in the ImagineArt app makes 5-10 s clips without audio (official, docs.imagine.art video models).

Prompt patterns that break it: "no camera movement"; feelings instead of physical actions; long appearance descriptions in image-to-video; multi-scene scripts.

Bug-free template:
```
<one subject motion>. <scene motion, optional>. <one camera motion>. <style descriptor>.
[Several subjects: The subject on the left <...>. The subject on the right <...>.]
```
Worked example:
```
The subject lifts a paper lantern and lets it go. The lantern rises slowly into the night sky. The camera tilts up to follow it. Cinematic live action.
```

### Wan (Wan 3, Wan 2.6, HappyWan)
Weaknesses:
- Rapid scene changes inside a single clip fail: "One clip = one continuous shot" (official, Alibaba Cloud prompt guide; newer versions list a multi-shot formula).
- Exact text is not precise (official).
- Very long or complex action sequences fail; keep actions simple and short (official).
- Lip sync to exact words is not reliable (official).
- Weak prompts that skip aesthetic control give a static camera in an undefined void (official).
- Identity drifts with too many characters; motion looks chaotic when actions compete; long dialogue slips lip sync (reported by users, LinkModel Wan 2.6 guide).

Prompt patterns that break it: several scenes in one clip; long choreography; text that must be exact; too many characters.

Bug-free template:
```
<Entity: name + fixed descriptors> <one clear motion with speed> in <scene>. <Shot size, angle, one camera move>. <Light>. <Style>. [Says: "<short line>" in <language>.] Sound: <sounds>.
```
Worked example:
```
A young woman with a short bob haircut and a green raincoat walks slowly along a wet seaside promenade at dusk. Medium shot, tracking shot from the side. Soft blue evening light, reflections on the wet ground. Realistic film look. Sound: waves, light rain, footsteps.
```

### PixVerse (v6 in the app; V7 guide)
Weaknesses:
- If an identity drifts, reduce the cast and assign one reference to each subject (official, PixVerse V7 prompt guide).
- A timed action can arrive early or late when its beat is crowded (official, V7 guide).
- A one-take camera can appear to teleport if its route is not physically possible (official, V7 guide).
- Unclear speech: shorten the line and pair each sentence with one action (official, V7 guide).
- Timing ranges should add up to the clip length (official, V7 guide).
- PixVerse v6 accepts a short negative prompt (reported by users, Pixel Dojo). PixVerse v6 in the app has no audio (official, docs.imagine.art video models).

Prompt patterns that break it: many characters without references; crowded beats; impossible camera routes; long speech.

Bug-free template:
```
<Subject: name + fixed descriptors> <one action> in <setting>. <one camera move>. <Light>. <Style>.
[Multi-clip: Start with <...>. Cut to <...>. End on <...>. Same <look> throughout.]
[Sound: <sounds>, if the model has audio.]
```
Worked example (5 s):
```
An anime-style girl with short orange hair, a white hoodie and headphones around her neck rides a bicycle down a quiet seaside road at sunset. Slow tracking shot from the side. Warm golden light, soft cel-shaded colouring.
```

### Other app models
For any model not listed above (for example Seedance 2.6, HappyWan, Grok, Qwen Image, Recraft, Krea, Muse, Dreamina), no model-specific weakness research was done for this skill. Use the general rules at the top of this section, the "Other app models" row of the rules table, and the bug check below. Say to the user that the advice is general, not model-specific.

HappyWan, one in-app observation (reported by users, Lumi, Dec 31 2026): a 45 s, 480p run with a 3,274-character Kling-style prompt, 5 character sheets on one board and 11 beats showed these failures: small secondary characters lost their signature details (elves became plain kids); one beat was skipped; props morphed or vanished; extra fingers and hands merged with props; gibberish text on cars and uniforms; cars slid sideways and an extra vehicle appeared; weak lip sync. The opening correctly did not show the board. The same notes say HappyWan's prompt field accepts 20,000 characters and it has a Generate Audio toggle. Until more runs confirm this, keep HappyWan prompts shorter, use fewer beats, and repeat the signature details of small characters in every beat.

## Before sending: bug check
Run this on every prompt before giving it to the user. Fix each failure, then check again.
1. **Length:** count the characters (spaces included). It must be under the model's cap in the rules table. For Kling 4.5 in the app, the observed 3,351 characters went through, but stay near or under 2000 unless the user needs more.
2. **One camera move per beat:** each shot or time range has at most one camera move. Split "pans and then zooms" into two beats or drop one.
3. **Named characters:** every character is called by name (or a fixed label such as "the grey wolf guard") with the same descriptors each time. No bare "he", "she", "they" or "it" where two characters could be meant.
4. **No contradictions:** one style, one time of day, one weather, no "still and fast". Each reference image or collage cell has its role declared.
5. **Negatives per model:** a separate negative prompt only where the table or the model's section allows it (Veo: nouns only; Midjourney: `--no`; PixVerse: short list). Elsewhere, rewrite "no X" as the positive end state, except documented audio/subtitle switches ("No subtitles", "No background music", "No music").
6. **Timings add up:** the beats start at 0, follow each other without gaps or overlaps, and the last beat ends exactly at the chosen duration. For images, skip this check.
7. **Concrete words:** abstract words ("cinematic", "epic", "beautiful", "premium") are replaced by visible details, unless they are part of a named style.
8. **Text:** any words that must appear are short, in double quotes, and the model is one that renders text well; otherwise suggest adding text in an editor.
9. **Beat budget:** for long videos, use no more than about one beat per 5-6 seconds (so about 7-8 beats for 45 s). An in-app 45 s run with 11 beats skipped a whole beat (observed, Dec 31 2026).
10. **Small or secondary characters:** restate their signature details (ears, hats, vests, colours) in every beat where they appear, not only in the visual rule. Small characters lose these first.
11. **Props:** keep a few named props and name each one the same way every time. Don't swap or hand off props mid-beat unless that is the point. Keep hands and props in simple, clear grips.
12. **Surfaces with text:** if no text is wanted, describe vehicles, uniforms and signs as plain or unmarked so the model doesn't invent gibberish lettering.
13. **Vehicles and crowds:** state the exact count ("two cars") and simple straight motion. Avoid drifts, slides and many moving vehicles at once.
14. **Dialogue:** keep each spoken line short (a few words), give it to one named character who faces the camera, and put it in its own beat for better lip sync.

## Changelog
- 2026-12-31: first version; Kling app limit set to 45 s per the user's correction.
- 2026-12-31: added Kling 4.5 row from an in-app test (3,351-character prompt accepted at 45 s).
- 2026-12-31: added per-model weaknesses, breaking prompt patterns and bug-free templates for Kling 4.0/4.5, Kling 3.0 Pro, Seedance 2.5, MiniMax Hailuo H3, Magi 2, Veo 3.1, Flux 3/2, ImagineArt 2.0, Seedream 5.5, Midjourney V7, Nano Banana, GPT Image, Ideogram, Runway, Wan and PixVerse, plus "other app models" (with one HappyWan observation); added the "Before sending: bug check" checklist and step 5-6.
- 2027-01-01: weekly check against docs.imagine.art; set the official Kling 4.5 (3-45 s) and HappyWan (4-45 s) limits; Kling 4.0 is 3-30 s; listed new app models with their limits.

## Sources for the weaknesses section
- Official: github.com/imagine-art/kling-4-api, seedance-2.5-api, minimax-h3-api, magi-2-api READMEs; docs.imagine.art/ai-models/video-models, /ai-models/image-models, /ai-models/image/imagineart-2-0; Google Cloud "Ultimate prompting guide for Veo 3.1" and "Ultimate Nano Banana 3 prompting guide"; Google DeepMind Nano Banana prompt guide; BFL FLUX prompting guide (building a good prompt, technical parameters); Runway "Gen-4 Video Prompting Guide"; Midjourney docs "Prompt Basics", "No", "Text Generation"; OpenAI Cookbook GPT-Image prompting guide; Ideogram docs "Prompting Basics" and "Fix Common Problems"; Alibaba Cloud Model Studio "Video generation prompt guide"; BytePlus "Seedream 4.0-4.5 prompt guide"; PixVerse "PixVerse V7 Prompt Guide"; ImagineArt "Seedream 5.5 Review".
- Reported by users or secondary guides: Vinc "Kling prompt guide, from Kling's own docs" (summary of the Kling 4.0 manual); LUVI "How to prompt Seedance 2.5"; Fuser "Seedance 2.5 Prompt Guide"; Magic Hour "Kling 3.0 reference guide"; OceanToken "Kling Hands and Faces Artifacts"; Versely "Veo burned in subtitles you never asked for"; getmagi2.org "MAGI-2 Prompt Guide"; minimax-h3.im "MiniMax H3 Prompt Guide"; MegaScenes "How to prompt Hailuo 2.3"; Pixel Dojo "PixVerse V6 Prompting Guide"; LinkModel "Wan Prompting Guide"; a third-party Kling 4.5 prompt guide (kling4-5.ai); Reddit r/Seedance_AI (voice assignment), r/VEO3 (character drift on Extend), r/nanobanana (face reference restrictions); Lumi's in-app HappyWan observation, Dec 31 2026.
