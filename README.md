# Boxing Vibe — Landscape Stadium / Rigged Boxer Build

Play: https://mohdsohailbaig786-lab.github.io/boxing-vibe/

## Landscape only
Portrait gameplay is blocked by a rotate gate. On a user gesture the game requests fullscreen and landscape orientation lock. Browsers, especially iOS or embedded webviews, can refuse the lock; rotate the device manually with auto-rotate enabled. The game does not claim it can override operating-system rotation settings. The arena fills the landscape viewport; controls are split between the thumbs. Portrait rotation pauses fighting. Debug/keyboard/disclaimer text is not displayed in the gameplay HUD.

## Stadium
Eight tiers on four sides, 384 seat instances, distributed adaptive audience with torso/arms/legs and heads, LED-style fascia, live scoreboard jumbotron, banners, entrance portal and lit walkway, ring-side staff and overhead lighting/trusses. The audience is lightweight instanced geometry, not fully animated scanned spectators.

## Real rigged fighters and animation sources
The previous procedural fighter bodies are replaced by a real imported skinned professional-boxer model. Both corners share the same base character, with team-colored fitted gloves. These are fictional contenders, not licensed likenesses of named champions.

- Body: Grab3D Boxer rigged version, CC0 1.0, free personal/commercial use, no attribution required. https://grab3d.com/models/characters/boxer/ . Source GLB: https://grab3d.com/dl/boxer-rigged/boxer-rigged.glb . Original source: 300,000 triangles / 24-bone rig. Locally simplified with meshoptimizer 0.25.0 to 23,998 triangles and 13,356 vertices, textures resized to 512px, then re-exported as 1,258,764-byte GLB. Self-hosted as three JS base64 data parts to avoid cross-origin model-download restrictions. No original procedural torso/face/limb geometry is used for fighters; fitted gloves/cuffs and the simple referee remain code-built.
- Idle, walk, run, jab, cross, uppercut, duck, victory, hit and death motions: Carve Brightcourt Boxer, CC0 1.0. https://www.getcarve.app/assets/brightcourt-boxer . Only its motion clips are used, not its stylized mesh.
- Hook: KinemIQ Free Game Animations, CC0 1.0, sourced from Quaternius Universal Animation Library and retargeted/exported by KinemIQ. https://huggingface.co/datasets/Kinemiq/free-game-animations . Actual clip: GLB/Punch_hook_right_2.glb.

Motion is baked onto the imported body rig using bind-pose quaternion offsets. It is an adapted retarget, not a claim of professional motion-capture quality. Death is used for knockdown, with a small world-height correction; the original source body only supplied walk/run. External motion GLB/ZIP availability can affect initial loading.

## Controls and arcade rules
Drag joystick right to advance, left to retreat, up/down to circle. Large icon-first buttons: jab, cross, hook, uppercut, block, dodge and power. Keyboard remains available: A step, S block, D dodge, J/K jab/cross, H/U hook/uppercut, Space power. Starts in punch range. Lower stamina costs, regeneration, a 1.6-second alternating-punch combo window, combo bonus and recovery buffer encourage first-round combinations. Hit-stop, bass thud, camera response and optional vibration support impact.

Best of three 45-second rounds, health/stamina/charge, saved local best score, difficulty and stance settings. Referee counts knockdowns, first two recover at eight, third ends at ten. Inputs cannot hit a downed boxer; neutral-corner warning is shown. Full foul/judging rules, robes/walkouts and a licensed champion roster are not implemented. Browser speech synthesis announces rounds/counts where supported. Mute controls speech, crowd and effects.

## Performance and verification
Low-memory/core tier starts at 96 visible audience instances, higher tier 288, dropping as low as 64 under load; audience is spread across the bowl even at reduced counts. Low tier targets 30fps; higher tier targets 60 with fallback. DPR and render workload adapt; no shadow maps or postprocessing. Model decimation is offline, not repeated on the phone. Actual Redmi 8 hardware FPS has not been benchmarked.

Private browser touch-pointer simulation verified retreat/advance and landed jab/cross/hook/uppercut inputs. The imported 24-bone rig and eleven clips load; sampled transforms are finite and change with animation. Runtime/input tests do not certify visual quality. Automation screenshots have returned a black WebGL rectangle, so final arena/fighter pixels remain visually unverified in that session.

## Crowd audio and helper runtime
“Clapping hurray (cropped)” by Starlite / Zack and friends, public domain: https://commons.wikimedia.org/wiki/File:Clapping_hurray_(cropped).oga . Recorded crowd playback starts after interaction; availability/browser policy can affect it.

fflate 0.8.2 (MIT), used to read the CC0 animation archive: https://github.com/101arrowz/fflate . The pinned module is loaded from jsDelivr. Three.js notices and original owner texture provenance follow.

## Original texture provenance and runtime license
The owner's original code-created cream-cotton, slate-hide and brushed-steel textures remain in use, authorized for this game: https://github.com/mohdsohailbaig786-lab/avtaar-textures . No replacement third-party texture pack is used.


Three.js r170 and GLTFLoader are self-hosted by the owner library; MIT license, https://github.com/mrdoob/three.js/tree/r170 .


Copyright © 2010-2024 Three.js authors


Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the Software), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:


The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.


THE SOFTWARE IS PROVIDED AS IS, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

