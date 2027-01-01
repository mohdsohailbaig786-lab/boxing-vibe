# Boxing Vibe — Championship Edition

Play: https://mohdsohailbaig786-lab.github.io/boxing-vibe/

## Current playable build
Original fictional Blue and Red professional-style contenders, procedural smooth-shaded bodies and faces, boxing shorts, padded gloves, wraps and boots. These are not licensed real-world champions or photoreal scans. The army heads, camouflage kit and external Avtaar GLB loading are no longer used by this build. Historical GLBs in the repository are unused.

Arena additions include a referee, ringside staff/table blocks, LED-style fascia, seating tiers, warm/cool lighting, a display belt, round cards and championship HUD. Referee counts knockdowns, permits recovery at eight for the first two knockdowns, and stops the third at ten. Punch inputs are disabled during the count with a neutral-corner warning. This is an arcade rule set, not a full professional boxing rules simulation.

## Controls
Two-thumb touch layout: drag joystick right/left to close/retreat, up/down to circle; labeled icon buttons for jab, cross, hook, uppercut, block, dodge and power. Keyboard: A step, S guard, D dodge, J/K jab/cross, H/U hook/uppercut, Space power. A short late-recovery input buffer supports combinations. Landed blows add brief hit-stop, bass impact and optional device vibration.

45-second rounds, best of three, difficulty and stance selection, stamina, power charge and local best score. Browser speech synthesis announces rounds and counts where available; mute controls speech, effects and crowd.

## Performance
Instanced audience starts at 64 on reported low-memory/low-core devices, otherwise 144; runtime load reduces it to a minimum of 32 and lowers DPR. Low tier targets 30fps; higher tier targets 60fps and falls back to 30 under load. No real-time shadows or postprocessing. DPR 1 on low tier; up to 1.35 otherwise, falling to .85 under load. Actual Redmi 8 hardware performance has not been benchmarked.

## Assets and attribution
Crowd recording: “Clapping hurray (cropped)” by Starlite / Zack and friends, public domain, 9.8s, https://commons.wikimedia.org/wiki/File:Clapping_hurray_(cropped).oga . Streamed from Wikimedia after the first game interaction. Availability and browser audio policy can affect playback.

Existing cream-cotton, slate-hide and brushed-steel surface textures remain from the original project sources. Three.js and its runtime are loaded using the import map in index.html. All new contender and referee geometry is generated in code.

## Verification limits
Browser interaction tests exercised phone/landscape layout, joystick advance, combinations, damage, knockdown count and recovery. The automation screenshot path returned a black WebGL rectangle, so final rendered fighter/arena pixels could not be visually certified in that session. Do not treat render telemetry as a passed visual pixel test. Real athlete likenesses, authored motion capture, walkouts/robes and a complete foul/judging rules engine are not implemented.

## Original texture provenance and runtime license
The owner's original code-created cream-cotton, slate-hide and brushed-steel textures remain in use, authorized for this game: https://github.com/mohdsohailbaig786-lab/avtaar-textures . No replacement third-party texture pack is used.

Three.js r170 and GLTFLoader are self-hosted by the owner library; MIT license, https://github.com/mrdoob/three.js/tree/r170 .

Copyright © 2010-2024 Three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the Software), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED AS IS, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
