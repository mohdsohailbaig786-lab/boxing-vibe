# Boxing Vibe — Sohail

Phone-first, single-player 3D exhibition boxing by Sohail, Hyderabad. This milestone continues the earlier 45-second playable round and replaces primitive fighters with textured human models from the owner's Avtaar Characters collection.

## Play

Open the GitHub Pages deployment for this repository, or serve this directory over HTTP. No install or build step. Internet is required for the pinned Three.js runtime and owner texture PNGs.

- **Step** toggles inside/outside punching range. **Guard** lasts 0.85 seconds.
- **Jab** and **Cross** consume stamina; recover between combinations.
- Counter the opponent's visible wind-up. Win on points after 45 seconds or by knockout.
- Rematch, local best score, synthesized bell/impact sounds and mute are included.
- Keyboard: A step, S guard, J jab, K cross. Touch controls are split for two thumbs.

## Human fighters and animation

The final active roster is **Tüccar** (blue corner) and **Sultan** (red corner). Both GLBs retain their original embedded skin/clothing textures. Runtime code creates 13-joint skeletons, position-based skin weights and skinned meshes. Shoulder, elbow, wrist, spine and head transforms animate guard, jab, cross and hit recoil; the knocked-out fighter falls to the canvas. There are no primitive stand-in bodies.

These are automatically weighted historical human bases, not hand-authored modern boxing scans. Clothing/shoulder deformation and the Sultan's costume accessories are limitations. The earlier archer/blacksmith test GLBs remain in the repository but are not loaded by the game. Next quality steps are manual weight cleanup, dedicated boxing clothing, footwork/IK and polished animation transitions; this slice is not a full boxing simulator or multiplayer game.

## Arena and mobile rendering

Four cylindrical ropes per side, padded corner posts, branded cloth canvas, 192 instanced crowd silhouettes, overhead light panels, warm/cool spotlights, ACES tone mapping, contact-shadow cards and a ringside camera. Original owner textures are downsampled to 512px for ring materials. Character maps keep their source textures.

Redmi 8-oriented defaults: DPR capped at 1; antialiasing off; low-power preference; medium shader precision; 30fps render target; no expensive realtime shadow maps, bloom or postprocessing; low-resolution procedural ring geometry; instanced crowd. Actual framerate depends on hardware/browser. A physical Redmi 8 was not available for validation.

The page runs an immediate WebGL readPixels grid test and displays non-black sample count. window.pixelCheck records samples, resolution and DPR; window.rigInfo records fighter/bone/vertex counts. A non-black canvas alone is not proof of correct models: inspect the rendered fighters too. Phone-sized browser previews have shown both textured humans and non-black pixels (43/49 samples, DPR 1); gameplay, final deployment and rematch should also be checked on the live build.

## Sources, ownership and licenses

Source/license review date: **2027-01-01**.

| Used material | Source | Rights |
|---|---|---|
| Tüccar, tuccar.glb, original embedded textures | [Owner character gallery](https://github.com/mohdsohailbaig786-lab/avtaar-characters); [Mint Turkish Man in Traditional Dress](https://mint.gg/free-3d-models/turkish-man-in-traditional-dress) | CC0 1.0 Universal; commercial use, modification and redistribution allowed; no credit required |
| Sultan, sultan.glb, original embedded textures | [Mint Ottoman Sultan Character](https://mint.gg/free-3d-models/ottoman-sultan-character) via the same owner gallery | CC0 1.0 Universal; commercial use, modification and redistribution allowed; no credit required |
| cream-cotton.png (canvas), slate-hide.png (gloves and pads), brushed-steel.png (posts) | [Owner's Avtaar Textures](https://github.com/mohdsohailbaig786-lab/avtaar-textures/tree/d11e30b9f3e8797328b9bc10a154b7030d1be4b4/textures) | Original code-generated creations belonging to the owner, used with the owner's explicit permission. The source repo does not publish a blanket CC0 dedication; this project does not change its license. No third-party texture packs used. |
| Archived, inactive okcu.glb / demirci.glb | [Mint archer](https://mint.gg/free-3d-models/medieval-archer-character), [Mint blacksmith](https://mint.gg/free-3d-models/medieval-blacksmith-character) via owner gallery | CC0 1.0 Universal |
| Ring geometry, contact-shadow gradient, glove geometry, UI and synthesized audio | Original code for this project | No purchased art, sound samples or external fonts |
| Three.js 0.160.1 and GLTFLoader | [Three.js](https://github.com/mrdoob/three.js/tree/r160), pinned runtime from unpkg | MIT software license, not an art-asset license |

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) does not provide exclusive ownership or clear separate trademark/personality rights. No visible model credit is required. Source notes here document provenance, not a gameplay attribution requirement. Owner-authorized textures must not be misrepresented as independently published CC0 assets.

### Three.js MIT notice

Copyright © 2010-2023 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
