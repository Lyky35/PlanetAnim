# OBJECTIVES — PlanetAnim: "A Spinning Voxel Planet"

Plan of attack derived from `README.md` (the build spec). One deliverable: a single
self-contained `./index.html`.

## Ground Rules (hard constraints)
- [ ] Exactly one file: `./index.html`. No build step, no bundler, no npm, no local assets,
      no image textures, no external models.
- [ ] Inline CSS + ONE inline `<script type="module">`. Third-party code only via importmap → public CDN.
- [ ] Works from `file://` (double-click) AND any static server. Zero console errors in
      current Chrome / Edge / Firefox / Safari.
- [ ] Fully deterministic: same seed → same planet on every machine. No `Math.random()`
      anywhere that touches the world.
- [ ] `<link rel="icon" href="data:,">` so no favicon request.

## Stack (verified reachable 2026-12-26)
- [ ] `three@0.186.1` via importmap (`unpkg.com/three@0.186.1/build/three.module.js` + `examples/jsm/` addons)
- [ ] `simplex-noise@4.0.3` via `cdn.jsdelivr.net/npm/simplex-noise@4.0.3/+esm`
- [ ] Imports: THREE, OrbitControls, EffectComposer, RenderPass, UnrealBloomPass, OutputPass, createNoise2D

## Phase 1 — Skeleton & UI shell
- [ ] HTML boilerplate, inline CSS, loading/progress overlay, control panel.
- [ ] Importmap + module script stub that renders an empty scene without errors.
- [ ] Panel shows the active seed; "New Planet" button reloads with a random seed in the URL.
- [ ] All world options read from URL query params (like `?seed=`), with sane defaults.

## Phase 2 — Determinism core
- [ ] `SEED` from `?seed=<integer>`, default `12082026`.
- [ ] `hash01(x,z)` and `hash3(x,y,z)`: `Math.imul`-based integer hashes salted with the seed
      (per-voxel decisions: colour variation, flowers — never consuming rand() draws).
- [ ] Seeded PRNG (e.g. mulberry32/sfc32) for all world-affecting randomness.
- [ ] Fixed generator order (order changes the planet):
      terrain → river → cities + lights → fleet → satellites → landmarks
      (factories, palace, labs, shipyards, mountains, small shield, large shield).

## Phase 3 — Planet generation
- [ ] Voxel sphere planet, `size` param: min 90, max 252.
- [ ] Temperature model: `ltemp` (lowest, poles → white-ish freeze/snow) → `htemp`
      (highest, equator: lush greens → desert → lava). Gradient pole→equator.
- [ ] Simplex-noise terrain heightmap over the sphere; biome colouring from temp bands.
- [ ] River carve pass.
- [ ] Structure counts (`city`, `solar plants`, `fusion reactor`, `shipyard`, `lab`, `defense`)
      taken from URL. Coverage rule (resolved): **covered% = count / size × 100** —
      e.g. size 100 with 20 factories = 20% of the planet covered. Structure footprints are
      scaled so placed structures cover that share of the surface.

## Phase 4 — Meshing & rendering
- [ ] Voxel → mesh per chunk per colour bucket (InstancedMesh), frustum culling on
      (explicit bounding spheres per chunk).
- [ ] No per-frame allocations: reuse one Object3D, Vector3, Color, Matrix4.
- [ ] Build time < ~10 s for default seed on a normal laptop, progress overlay updating throughout.

## Phase 5 — Structures & landmarks
- [ ] Cities with night lights; solar plants; fusion reactors; shipyards; labs; defense.
- [ ] Factories: dense buildings emitting smoke.
- [ ] Imperial palace: planetary sci-fi capital.
- [ ] Labs: laboratories with lightning around them.
- [ ] Shipyards: spawn small crafts flying over the planet.
- [ ] Small shields: green EM field from medium spire-like buildings.
      **(resolved: NOT random placement — they attach to existing buildings/city clusters,
      chosen with the seeded RNG.)**
- [ ] Large shields: blue EM field from large spires, bubbles covering large swaths of the planet.
- [ ] Mountains as landmark.

## Phase 6 — Orbital fleet
- [ ] Orbiting objects by URL count: satellites, spacedock, lightfighter, heavyfighter,
      cruiser, battleship, battlecruiser, bomber, destroyer, deathstar, reaper, pathfinder,
      smallcargo, largecargo, colonyship, recycler, spysat, moon.
- [ ] **(resolved: multiple moons allowed.)** Every orbiting object gets its own orbit shell
      radius (golden-angle spread + seeded jitter) and a seeded inclination → orbits never overlap.
- [ ] Animated orbits at varying radii/speeds; ships carry night lights.

## Phase 7 — Sky, day & night
- [ ] Gradient sky dome: SphereGeometry 2600, BackSide ShaderMaterial, `fog:false`;
      uniforms topColor, horizonColor, sunDir, sunColor, sunIntensity.
      Sun glow = `sunColor * (pow(s,240)*1.7 + pow(s,14)*0.3 + pow(s,3)*0.09)` *(typo fixed)*.
- [ ] Clock: DAY_LEN 180 s, start timeOfDay 0.30; `ang = (timeOfDay − 0.25)*TAU`;
      `sunDir = normalize(cos(ang)*0.78, sin(ang), cos(ang)*0.42)`;
      `day = smoothstep(−0.06, 0.20, sunDir.y)`; `night = 1 − day`;
      `dusk = pow(clamp01(1 − |sunDir.y|/0.30), 1.4)`.
- [ ] Colours: top = mix(04070f, 2a63c8, day) toward 2a4a86 by dusk*0.35;
      horizon = mix(0b1530, a9cdea, day) toward ffab6a by dusk*0.85.
- [ ] Sun: DirectionalLight, colour mix(ffa04d → fff3e0, elevation/0.5), intensity day*2.6,
      shadow map 4096, PCFSoftShadowMap, ortho box ±260, follows camera target
      (snapped to 8-voxel steps so shadows don't swim).
- [ ] Moon: 9db4ff, intensity night*0.5, no shadow. HemisphereLight 0.2 + day*0.75.
- [ ] Night lights from all structures and ships; no lights during the day.

## Phase 8 — Post & camera
- [ ] EffectComposer → RenderPass → UnrealBloomPass(strength bloom*(1 + night*0.6),
      radius 0.6, threshold 0.72) → OutputPass.
- [ ] ACESFilmicToneMapping, exposure 1.0, pixelRatio min(devicePixelRatio, pixelSetting).
- [ ] Camera positioned beside the planet: slow spin visible + orbiting objects in view.
      OrbitControls for user input.

## Phase 9 — Verification (before finishing)
- [ ] Syntax: extract module script → `node --check` on a copy with imports stubbed; fix all errors.
- [ ] Headless dry run (Node, stubbed THREE): run generator + mesher with default seed;
      report voxel count, visible-face count, triangle count.
- [ ] Floating-voxel check: 6-neighbour flood fill from every solid voxel at y ≤ 1 must reach
      every solid voxel (bridges/walkways are the usual offenders).
- [ ] Determinism: same seed twice → identical voxel-array hash; different seed → different hash.
- [ ] Browser check only if a browser tool exists in the environment: open index.html,
      wait for overlay to disappear, zero console errors, screenshot overview + night preset.
      Otherwise state that and tell the user to double-click the file.
- [ ] Finish with a short note: how to open, default seed, triangle count, controls.

## Resolved decisions (2026-12-26)
1. **Filename**: `./index.html` — as planned. ✔
2. **Sun glow formula**: corrected to `pow(s,240)*1.7 + pow(s,14)*0.3 + pow(s,3)*0.09`. ✔
3. **Small shields**: non-random — placed around existing buildings (city/factory clusters),
   selected with the seeded RNG. ✔
4. **count → % mapping**: `covered% = count / size × 100` (size 100 + 20 factories = 20%
   covered); footprints scaled to match. ✔
5. **Moons/orbits**: multiple moons allowed; per-object orbit shell radii (golden-angle spread
   + jitter) and seeded inclinations so orbits never overlap. ✔

## Open Questions — none remaining. Spec is locked; ready to build.