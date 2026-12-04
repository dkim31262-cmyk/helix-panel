# Moonlight Studio · มูนไลท์สตูดิโอ

A child module of helix-panel. Live at `/studio/` on the Helix Vercel site.

## What it inherits from the Helix root

- The Helix laws in `helix-contract.mjs`. This folder never edits the contract, the rendered pages or the root test.
- The root security headers, with one exception: `vercel.json` lets `/studio/` use the microphone of its own page. Every other Helix page keeps the mic blocked. `studio/studio.test.mjs` fails the build if that changes.

## iPhone mic rule

Never set `navigator.audioSession.type = "playback"`. On iPhone a playback session refuses the mic, and `getUserMedia` fails with `InvalidStateError` until the page is reloaded; that is what broke the studio mic after a voice note on 4 Dec 2026. Set `"play-and-record"` inside the tap before any capture (mic or live speech-to-text) and `"auto"` after it. The studio test fails the build if `"playback"` comes back.

## What lives here

- `index.html`: the whole of เสียงจันทร์ in one file. A cover with a treble-clef key opens two doors: **Voice Journal** (voice diary: speak, keep the audio, get the words as text) and **Moonlight Studio** (record, lyrics, tuning, mix, settings). Both rooms share one mic and one audio engine. Recordings stay in the browser of the phone that made them. Nothing is uploaded.
- `art/`: the cover and the two door paintings (WebP, under 400 KB each), generated for Moon with Figma AI on 5 Dec 2026 in the Art of Moon spirit. The treble-clef key is the U+1D11E outline from Noto Music (SIL Open Font License 1.1). Pages load them from `/studio/art/`, so `/studio` without a slash still works.
- `studio.test.mjs`: the lock for this folder. `node build.mjs` runs it after the Helix test and refuses the deploy if it fails.

## Rules for every AI member (Claude, Pakin, Gemini, Grok, and anyone Moon adds)

1. Keep your own face. Work on a branch and open a pull request. Never push to `main`. Moon merges.
2. The human holds the brush. Do not write lyrics, melodies or story for Moon unless he asks in that request.
3. Creative work stays private. No Mind & Spirit material, manuscripts, recordings or patient voices go into this public repository.
4. One file. Change `studio/index.html` in place. Do not add a second copy of the studio. Paintings go in `studio/art/`; `build.mjs` copies that folder.
5. Run `node test.mjs && node studio/studio.test.mjs` before you open the pull request.
6. Name what you refuse in the pull request description.

## Origin

Moved from the claude.ai artifact "Moonlight Studio" on 20 Oct 2026, with Moon's approval, so the microphone works on a real web page.
