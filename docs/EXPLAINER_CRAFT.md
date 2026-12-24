# Explainer craft: how good explainer films are put together

Checked 2026-12-22. General method gathered from public creators and open-source kits. Reference only: it does not change PRD.md, ARCHITECTURE.md, DATABASE.md or API.md, and nothing here is a shipped feature. Use it with DESIGN.md when planning an Explainer.

## Order of work

1. Title and cover idea before the script. If neither makes you curious, change the topic.
2. Open with the puzzle, not the answer: ask, show the normal case, show the odd case, remove the easy answers, ask again more sharply.
3. One question per part, each answer raising the next.
4. Give every idea a picture. Something on screen changes every 3.5 to 5 seconds. One big phrase or number at a time.
5. Record the voice, then take every cue from its measured timing.
6. Approve five stills before animating: hook, first cut, close-up of the action, climax, pull-back.
7. Camera glides in, lands on what matters, holds, moves again. Cut on the voice.
8. Hide all text for two seconds. The picture should still tell the problem.
9. A hit sound lands on the contact frame or one after, never before.
10. Before the full render, check each shape (16:9 and 9:16) for cut-off or overlapping text, platform buttons over text, and frozen or blank frames.
11. Transcribe the finished file and compare it with the script.
12. Re-render only the scenes that changed.

## Direction sheet

Decide four tracks, second by second, before writing scene code. Films look cheap when everything moves at one speed, is lit the same and makes no sound.

- **Movement.** Ease in and out; steady speed only for real machines. Pull back 10 to 15% of the distance before a big move. When the body stops, loose parts keep going. Stagger related parts by 0.05 to 0.15 s. Give a lid or door about a second.
- **Light.** One bright spot per shot, on the subject, with its surroundings at least twice as dark. When the story moves to a new thing, move the light there first.
- **Camera.** A start size, an end size and one reason to move. Make the widest shot at least 1.4 times the tightest. Arrive just after the action, without shake.
- **Sound.** A sound that fits the material for each visible move, hits on the contact frame, and a beat of silence before the biggest moment. About 3 to 10 sounds in 8 seconds, fewer under narration.
- **Subject.** Build the hero object from many small real parts and two or three materials, and set it on a surface with soft props behind.

Then review 16 stills. With the words covered, can a stranger say what happened? Is anything floating, cropped or cut through? Does anything stay unchanged for more than 1.6 s? Fix the three cheapest-looking things and look again.

Give feedback one track at a time (timing, light, camera, sound). The light rule is a default: a flat, bright style can separate the subject by colour and contrast instead.

## Story check before the storyboard

Good pictures do not rescue a film nobody has a reason to finish. Write four lines first:

- **Question:** what the title asks.
- **Risk:** what fails, costs or hurts if the answer goes the other way. It can be a wrong guess the viewer shares. Never invent a danger.
- **Ending:** the exact moment the question is answered. Write it first, then open on its opposite.
- **Why care:** whose day it touches.

A line that stays empty is a problem with the idea, not the edit. Then write one line per scene and join them with "so" or "but". Where only "and then" fits, cut or move the scene. Delete the first line of the draft: if nothing is lost, it was warm-up. Chance may start the trouble, but should not solve it. Leave the last easy step to the viewer, then confirm it.

Show one still per scene beside its spoken line and take notes scene by scene. Change only the scenes that got a note, and render after approval.

## Openings

| Opening | First 3 seconds |
|---|---|
| Price shock | a small sticker price, then the real cost |
| Big split | two lines start together, then part |
| Cross-out | a common belief, the wrong word struck out, the truth above it |
| Size shock | a tiny thing, then a pan to a giant one |
| Map zoom | the whole world, then one narrow point |

Use one only when the facts support it. Numbers come from a source or the creator, never from the model.

## Pictures for ideas

| Idea | Picture |
|---|---|
| step by step | something moving along a path |
| before and after | split screen |
| growth or fall | a line drawing itself, the number riding on its tip |
| places and travel | map with an arc and a pin |
| layers inside a thing | the object pulled apart |
| chance, compounding | many dots sorting into groups |

If the real object can act the idea out, show that instead of a card or chart.

## Long explainers, 5 to 10 minutes

- Pick **one picture rule** for the whole film before drawing. Example: heat is always orange beads, and they only run from hot to cold by themselves. The viewer learns it once and can then read every scene.
- Give each part its own small world and cut between them. Keep one list of shots with camera positions, all driven by the voice timing.
- Read comments on the biggest videos about the topic. The word people say they got lost at is the word to explain with something they have touched.
- Fix labels to points in 3D so they follow the object. Leave empty space on one side for big words.
- A sliced object needs flat cut faces, or it reads as a hollow shell. Glass around a liquid must be almost clear.
- Check facts in the picture, not only in the script. A part in the wrong place teaches something false.

## Films as a function of time

- Keep every time and path in one file. Picture, camera and sound read it, and each frame depends only on its time, so any frame can be drawn alone and in any order.
- Build with grey stand-ins, then a sheet of stills, then a small rough film, then full size. At each sheet name the three weakest things and fix them. Three rounds at least.
- Stills hide jumps. Look at every frame around the fastest move and every third frame elsewhere, then check the finished file, not only the frames.
- In Three.js a field of view near 27 degrees looks like a 50 mm lens and near 16 like an 85 mm. The wide default looks like a game.
- Interface motion: press 90 to 140 ms, panel move 260 to 440 ms, scene change 480 to 750 ms, neighbours 45 to 85 ms apart. Hold a short phrase at least 1.2 s.

## Film shapes that carry themselves

| Shape | What holds the viewer |
|---|---|
| Endless zoom | one camera move with no cut, a scale bar that keeps changing |
| Size comparison | known object first, each next one bigger, the last one hidden |
| Through the eyes of | the camera is the hero and returns to where it began |
| One handheld shot | ordinary place, one impossible thing, the camera reacts late |
| Cutaway | the outside everybody knows, then the inside nobody has seen |

To design a drawn look, name the real material, the mistakes a hand leaves in it, the single mark that repeats thousands of times, and how that material moves by itself.

## Paper collage and map openers

Checked 2026-12-24 by running two user-supplied kits. Method only: no kit code, pictures or text belongs in this repository.

**Paper collage in 3D**
- Pick the one object the story is about. Let its missing shape be the thing every scene returns to, and make the last shot the first shot with one change.
- Everything is newsprint plus one accent colour. Only the hero keeps full colour, so the eye finds it even in a one-second shot.
- Give each piece thickness, a slight curl and a soft shadow, and keep three depth layers in every shot. Flat pictures sliding about look like slides.
- Step the paper at about 15 poses a second and keep the camera smooth. That contrast is what reads as handmade.
- Average many slightly shifted renders per frame (lens, light, time) to get lens blur, soft shadows and motion blur together.
- Change place through a hole, a door or paper crossing the lens, not with a cut or fade. Allow at least 0.75 s for a move between pictures.
- Test the single hardest shot first. Check every word at its last moment on screen, not when it lands.
- In 9:16 stack words above and below the hero. A 16:9 layout loses them at the sides.

**Map openers**
- Send an object across the map and let the camera travel with it. Fill the destination with its meaning from one point outward, inside the real outline.
- Turn the finished scene into a print on a desk, pull back, and lead a dotted line to the next idea. Each picture becomes part of the following one.
- One grain and one vignette over satellite, photo and drawing makes them look like one material.
- Free map files can draw disputed borders differently from a country's official map. Check before showing them.

## Line-art and stick-figure explainers

Use a drawn person when the subject has no machine to open: a habit, a feeling, daily life in another age.

- Change something meaningful in the main picture about every 2.5 seconds: an action, a new part, a relation. New captions, a slow zoom or a wiggling corner do not count.
- Show each drawing on the word that names it, using measured voice timing.
- Act with the whole body: gaze, lean, reach and stance change together. Hands touch what they hold and feet stand on something. Brows, eyes and mouth must read at phone size.
- Turn an abstract idea into an object. A tired mind is a battery at one percent.
- Keep one ink weight, plain paper and one or two accent colours. Avoid two scenes with the same layout and new text.
- Approve a character sheet and a 20 second sample with sound before building the rest. Judge the ending as strictly as the opening.
- Collect pose, expression, clothing and mood references from several artists (Pinterest is handy), note what each one teaches, then draw an original character. References are not assets: do not trace them, ship them or feed them to an image tool.

## Cover images

- Ask who the viewer is, what their world looks like, and what only this film can show.
- Start with one large subject and few words. A busy cover works only when one thing is clearly biggest and every other piece leads the eye to it.
- Two objects on a flat colour, the dull one beating the exciting one, is a strong simple layout when the claim is true.
- Look for ideas outside video sites: posters, album covers, manuals, museum labels. Take the reason it works, not the picture.
- Check at 168 px wide. The film must deliver what the cover promises.

## Free assets and licences

"Free" has several meanings, so read the source's own page and record file, link, licence and date.

| Source | Terms on its page, read 2026-12-23 |
|---|---|
| [Poly Haven](https://polyhaven.com/license): 3D, textures, light | CC0 |
| [Kenney](https://kenney.nl/support): game art, interface sounds | CC0 |
| [Open Peeps](https://www.openpeeps.com/): hand-drawn people | CC0 |
| [Phosphor](https://github.com/phosphor-icons/core): icons | MIT |
| [Mixkit](https://mixkit.co/license/) sound effects | free in finished videos, not in templates or with source files |
| [Sonniss GDC](https://sonniss.com/gdc-bundle-license/): sound effects | free in finished projects, never as sounds, no AI training |

Keep files out of a public repository unless their licence allows redistribution. A template that ships with a sound or font is redistribution. NonCommercial and NoDerivatives material does not fit films that may earn money or need cutting.

## Sound you cannot hear

- If a real thing moves, use that thing's real sound, with its loudest moment on the contact. Running things (motor, fan, boiling) are quiet loops under the voice. Most camera cuts stay silent.
- [Earshot](https://github.com/Leonxlnx/earshot) (MIT) makes everyday sounds from plain words and says when it has only a stand-in. [sfxwright](https://github.com/m4bwav/sfxwright) (MIT) finds clipping, clicks and cut ends, and measures timing against the picture.
- [Openverse](https://api.openverse.org) finds real recordings. Filter to Freesound and CC0, then confirm the licence on the sound's own page and write it down.

## Opening up something huge

Read and run 2026-12-25, rewritten. For a ship, tower or station shown from the inside.

- Show the whole thing first, already moving. Slide the wall apart slowly, then hold, so floors can be counted.
- Keep one set of floor heights for every shot, and finish the cut edge with a dark rim and a light strip per floor.
- A few polished rooms beat many empty ones. Go from the pretty rooms down to the machinery, with different light and materials.
- Travel through the opening in one move. Close up and end near the first picture.

## Checks that can be wrong

- Break a clip on purpose (dark start, freeze, late sound, bad loop) and confirm each check notices.
- For a loop, compare the last-to-first change with the frames near the two ends. The average of a whole film hides a jump when the middle moves fast.
- One idea should carry the film: an object that can become each scene, not a new trick every time.

## Traps

- `Math.random()` in a scene makes things jump between frames. Use a seeded random.
- Still characters, flat light and a frozen camera make a film look copied.
- Do not model a style on a named channel.

## Sources

Story check, read 2026-12-24 and rewritten: [Frxstify](https://x.com/Frxstify/status/2135472947095876025) on ideas over polish (its channel comparison mixes videos of different ages, so treat it as opinion), [tuanle](https://x.com/tuanle/status/2135437599699546233) on story books, [Jami Safari](https://entry.fyi/jamisafari/writing/how-i-edit-my-videos-with-claude-every-prompt) on approving a storyboard before rendering.

[explainer-video](https://github.com/doorlessai/explainer-video) (MIT) and [its launch article](https://x.com/AveryRunsAI/article/2129862667384897708), which is also promotion; [recut](https://github.com/Romeoonchain/recut); [m4lkxx](https://x.com/m4lkxx/article/2135324556688511312) on sound and first frames; [AiwithVinay](https://x.com/AiwithVinay/status/2134907765672104018) on key frames; [Mr Quad](https://www.youtube.com/watch?v=3vUAv0Hx8js) on camera; [stickman-video-director](https://github.com/doorlessai/stickman-video-director) (MIT) on line-art acting; [stevenbaterina](https://x.com/stevenbaterina/status/2135064701008589308), a thumbnail agency, on covers. The direction sheet follows a user-supplied "director" skill archive with no licence file. Ideas only, no code or assets were copied. Film-as-time rules draw on [snow-globe](https://github.com/anstapnever/snow-globe) (MIT) and [code-animation-skill](https://github.com/krisuuu2/code-animation-skill) (MIT), read 2026-12-23. Cutaway notes come from an MIT kit by Ariitor and the loop rule from testing advice by [m4lkxx](https://x.com/m4lkxx/status/2135324556688511312), read 2026-12-25. Paper collage and map notes come from kits by @Aygramm_ and Proxima, read and run 2026-12-24 and rewritten.
