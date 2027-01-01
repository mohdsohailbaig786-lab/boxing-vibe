# Boxing Vibe — Army Fight Night

SOHAIL / HYDERABAD. Phone-first 3D boxing exhibition.

Play: https://mohdsohailbaig786-lab.github.io/boxing-vibe/

## Army milestone — 2027-01-01

Desert vs Winter replaces the historical roster. Original textured army head/helmet/hood regions are retained from the owner's Avtaar Army models. Tactical body equipment is omitted. Athletic bodies, shorts, padded gloves, wrist wraps and shoes are code-built boxing adaptations, NOT the untouched full original army bodies. There are 13 runtime joints per fighter; this is a procedural rig, not a scanned athlete or authored motion-capture rig. Mask/goggles remain part of the winter identity.

- Jab, cross, hook, uppercut, block, weave, range step, linked-hit combo bonus, charged heavy punch.
- Punch load, fast extension, contact, follow-through and recovery; damage, thud, flash and camera shake are resolved at the configured contact phase, not the button press.
- High, long and shell guard presentations; planted punch feet, movement-driven legs, head/torso recoil and an approximately 1.1-second knockdown before the result overlay.
- Up to three 45-second rounds; first to two round wins. Each round resets health and stamina. Drawn rounds give neither fighter a win; tied match totals are a draw. Round results, next round and rematch screens.
- Rookie / Contender / Veteran changes AI attack frequency. AI is deliberately lightweight, not a strategic boxing simulation.
- Health, stamina, round wins, score, heavy charge (100 unlocks), local best score.
- Bright textured canvas, four rope levels, padded corners, arena lights, seating tiers and 192 visible crowd bodies plus heads; crowd rises/bobs on bell and strong impacts. Crowd is instanced low-poly geometry, not full animated humans.
- Synthesized bell, whoosh, impact and crowd noise, with mute. Audio starts only after Start bout.

## Controls

Phone: left thumb Step in/out, Block, Weave, Heavy; right thumb Jab, Cross, Hook, Uppercut. Block and weave are timed actions, not holds. Alternate landed punch types within 1.15 seconds to build a combo; 3+ links receive bonus damage. Heavy requires full charge and stamina. Stamina recovers automatically. Step toggles range rather than free movement.

Keyboard: A step, S block, D weave, J jab, K cross, H hook, U uppercut, Space heavy. Difficulty is chosen before a match (unlocked again at rematch); stance can change during play.

## Sources, permissions and dates

Checked / adapted 2027-01-01. No attribution is required for CC0 art; commercial use is permitted. This source log records provenance, not an in-game credit requirement.

### Current army models — CC0
Owner library and its source/license table:
https://github.com/mohdsohailbaig786-lab/avtaar-army
https://mohdsohailbaig786-lab.github.io/avtaar-army/

- Desert: https://mint.gg/free-3d-models/army-soldier-in-desert-camouflage
  Runtime: https://mohdsohailbaig786-lab.github.io/avtaar-army/models/army-soldier-in-desert-camouflage.glb
- Winter: https://mint.gg/free-3d-models/soldier-in-snow-camouflage
  Runtime: https://mohdsohailbaig786-lab.github.io/avtaar-army/models/soldier-in-snow-camouflage.glb

Both Mint asset pages identify CC0, no-credit, commercial reuse. The owner library's original camouflage/material code is CC0. Shorts use a deterministic adaptation of its Desert and Winter palettes. Original army head material maps remain on their source geometry; boxing body geometry and kit are newly generated. The library hosts the model bytes, so the game currently depends on its public availability.

### Owner original surface textures
https://github.com/mohdsohailbaig786-lab/avtaar-textures

cream-cotton.png (canvas), slate-hide.png (leather/gloves/pads), brushed-steel.png (posts). These are the owner's original code-created textures, expressly authorized by the owner for this game. No unrelated replacement texture pack is used. Canvas branding is an original overlay. Do not infer a new third-party license from filenames.

### Legacy assets
The unused historical GLBs remain in repository history/root but are not loaded by this build. Their earlier source library is https://github.com/mohdsohailbaig786-lab/avtaar-characters (Mint CC0). No historic characters remain in the current fight roster.

## Reference study (no copied assets, animation files or game code)

- Fight Night Champion gameplay: https://www.youtube.com/watch?v=SpKIUUU_QXE (01:30–04:00): anticipation/contact/recovery, planted strikes, recoil, bright ring / darker audience and contact-timed thuds/shake.
- Real Boxing 2: https://www.youtube.com/watch?v=O949PCZbFEg (00:35–02:50): fast linked punches, head recoil, compact HUD; music can be creator overlay.
- Boxing Star: https://www.youtube.com/watch?v=k8ZuN7Cu_M0 (00:30–02:40): readable exaggerated wind-up/flash/stagger and special meter.
- Official mechanics: https://support.vividgames.com/rb2/gameplay/103.html?setPlatform=4 and https://www.433.co.kr/boxingstar

Only general design observations informed original timing/code. This is not a clone and makes no claim to match these games' realism.

## Low-end rendering and checks

DPR capped at 1; antialiasing off; low-power WebGL; mediump; 30 fps cap; no realtime shadow maps or postprocessing passes. Instanced audience and contact-shadow decals. External models total approximately 4.7 MB plus textures/runtime. Initial loading depends on network/cache; loading button remains disabled until models finish. Renderer/model failure is reported on screen.

The running game samples a 7×7 grid with WebGL readPixels every two seconds and displays non-black count, DPR and rig size. This is a coarse render smoke test, not proof of anatomy, visual quality or frame rate. preserveDrawingBuffer is enabled for reliable sampling. Actual Redmi 8 hardware has NOT been benchmarked; no guaranteed fps claim. Browser testing covers asset loading, control/HUD changes, knockout and round transitions. Private-page screenshot protection can hide WebGL in automation captures; that is not independent visual proof of the live scene.

## Runtime license (not an art asset)

Three.js 0.170.0 / GLTFLoader, self-hosted by the owner army library, MIT. MIT requires preserving the software notice, unlike CC0 artwork. Source: https://github.com/mrdoob/three.js/tree/r170

Copyright © 2010-2024 Three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the Software), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED AS IS, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
