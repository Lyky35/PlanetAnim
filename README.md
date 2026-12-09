Build "a spinning voxel planet": a huge living, procedurally generated planet, as one self-contained file named index.html in the current working directory.

Ground Rules
1) Work only inside the current working directory. Create exactly one file: ./index.html. Do not read, list, move, upload or change any other file on this computer, and do not assume any username, home folder, operating system or installed app.
2) No build step, no bundler, no npm install, no local assets, no image textures, no external models. Inline CSS plus ONE inline <script type="module">. Third-party code only through an importmap pointing at a public CDN.
3) The page must work in two ways: double-click to open from disk (file://), and through any static server (python3 -m http.server, npx serve). It must open in a current Chrome, Edge, Firefox or Safari with ZERO console errors.
4) Everything is generated from code and a seed. Same seed, same planet, on every machine.

Stack
Feel free to find other stacks, effects etc if they fit.

- three@0.186.1 through an importmap: "three": "https://unpkg.com/three@0.186.1/build/three.module.js", "three/addons/": "https://unpkg.com/three@0.186.1/examples/jsm/"
- simplex-noise@4.0.3: "https://cdn.jsdelivr.net/npm/simplex-noise@4.0.3/+esm"
- Imports: THREE, OrbitControls, EffectComposer, RenderPass, UnrealBloomPass, OutputPass, createNoise2D.
- <link rel="icon" href="data:,"> so the browser asks for no favicon.

SEED AND DETERMINISM

- Seed source: URL ?seed=<integer>, else the default SEED = 12082026
Show the seed in the panel. A "New Planet" button reloads the page with a random seed in the URL, so every planet can be shared as a link.

- hash01(x,z) and hash3(x,y,z): Math.imul-based integer hashes salted with the seed. Use them for per-voxel decisions (colour variation, flowers) so those never consume rand() calls.

- Never use Math.random() for anything that changes the world. Run the generators in this fixed order, because a different order gives a different planet: terrain → river → cities + lights → fleet → satelites → building landmarks (factories, palace, labs, shipyards, mountains, small shield, large shield).

- The world options should use source URL just like SEED

Size = where smallest is 90, and largest is 252

ltemp = it dictates lowest temp on the planet (Negative makes it white-ish freeze/snow, from its poles down.)
htemp = it dictates highest temp on the planet (Higher temps go from lush greens, desert, and lava when it reaches such temps.)
The planet should go from lowest on poles to highest on equator. 


Each "count" should take specific amount thats provided in url, and calculate % of the planet based on size of the planet.
Coverage rule: covered% = count / size * 100. Example: planet size 100 with 20 factories = 20% of the planet covered by them. Structure footprints are scaled so the placed structures cover that share of the surface.

city = count
solar plants = count
fusion reactor = count
shipyard = count
lab = count
defense = count

In orbit of the planet it should be objects by amount

satellites = count
spacedock = count
lightfighter = count
heavyfighter = count
cruiser = count
battleship = count
battlecruiser = count
bomber = count
destroyer = count
deathstar = count
reaper = count
pathfinder = count
smallcargo = count
largecargo = count
colonyship = count
recycler = count
spysat = count
moon = count

Multiple moons are allowed. Every orbiting object gets its own orbit shell radius (golden-angle spread + seeded jitter) and a seeded inclination, so orbits never overlap.

LANDMARKS
- Factories should be dense buildings that emit some smoke
- It should be an imperial palace like planetary sci-fi capital
- labs should be laboratories with some lightning around them
- shipyards should spawn small crafts flying on the planet
- small shield should be a visible green electromagnetic field from medium size spire like buildings. They are NOT placed randomly: they attach to existing buildings (city/factory clusters), picked with the seeded RNG.
- large shield should be a visible blue electromagnetic field from large size spire like buildings and cover whole large swats of the planet in that blue bubbles.

SKY, DAY & NIGHT
- Gradient sky dome (SphereGeometry 2600, BackSide ShaderMaterial, fog false) with uniforms topColor, horizonColor, sunDir, sunColor, sunIntensity. Sun glow = sunColor*(pow(s,240)*1.7 + pow(s,14)*0.3 + pow(s,3)*0.09).
- Clock: DAY_LEN 180 s, start timeOfDay 0.30. ang = (timeOfDay − 0.25)*TAU; sunDir = normalize(cos(ang)*0.78, sin(ang), cos(ang)*0.42); day = smoothstep(−0.06, 0.20, sunDir.y); night = 1 − day; dusk = pow(clamp01(1 − |sunDir.y|/0.30), 1.4).
Colours: top = mix(04070f, 2a63c8, day) toward 2a4a86 by dusk0.35; horizon = mix(0b1530, a9cdea, day) toward ffab6a by dusk0.85.
- Sun: DirectionalLight, colour mix(ffa04d → fff3e0, elevation/0.5), intensity day2.6, shadow map 4096, PCFSoftShadowMap, orthographic box ±260, follows the camera target (snapped to 8-voxel steps so shadows don't swim). Moon: 9db4ff, intensity night0.5, no shadow. HemisphereLight 0.2 + day*0.75.
- Night lights from all structures, and ships, no lights during the day
- Post: EffectComposer → RenderPass → UnrealBloomPass(strength bloom*(1 + night*0.6), radius 0.6, threshold 0.72) → OutputPass. ACESFilmicToneMapping, exposure 1.0, pixelRatio min(devicePixelRatio, pixelSetting).

CAMERA
It should position itself on the side of the planet so we can see it slowly spin, and we can see orbiting objects.

PERFORMANCE
- One mesh per chunk per bucket, frustum culling on (set each chunk's bounding sphere). No per-frame allocations: reuse one Object3D, Vector3, Color and Matrix4 for all instance updates.
- Build time for the default seed under ~10 s on a normal laptop, with the progress overlay updating the whole time.


VERIFY BEFORE YOU FINISH (use whatever tools your environment has; never touch files outside this folder)
Syntax: extract the module script and check it (for example node --check on a copy with the import lines replaced by stubs). Fix every error.
Headless dry run, if Node is available: run the world generator and the mesher with stubbed THREE objects and the default seed. Check that it finishes, report the voxel count, the visible-face count and the triangle count, and check 0 floating voxels (a flood fill from every solid voxel at y ≤ 1 over 6 neighbours must reach every solid voxel; bridges, wall walkways, torii and boats were the usual offenders).
Determinism: run the generator twice with the same seed and compare a hash of the voxel array; the hashes must match. Run once with another seed and confirm the hash differs.
Browser check, only if your environment already provides a browser tool: open index.html, wait until the loading overlay disappears, confirm zero console errors and take a screenshot of the overview and the night festival preset. If no browser is available, say so and tell the user to open the file by double-clicking it.
Finish with a short note: how to open the file, the default seed, the triangle count, and the controls.



POST-SPEC UPDATES (owner direction, after the first release)
- Structures stand on the true radial: each site frame's up axis is the surface
  normal (fractional tangents, digitised in cellAt), so buildings grow straight
  up into space everywhere on the sphere. A constructive connectivity sweep
  bridges the odd digitisation gap instead of deleting voxels (0 floaters kept).
- The planet is bigger by default: size 288 (was 160), closer camera framing,
  and structure heights scale with planet size so towers keep their presence.
- Ships fly in fleets: each ship class rides one orbit shell whose members carry
  fixed formation offsets (wedge / line astern / climb), so formations fly rigid.
- It is space now: the sun is a fixed star that never moves; day and night come
  from the planet spinning beneath it (one turn per ?daylen). The sky is a black
  starfield with the analytic sun glow; city windows glow only on the hemisphere
  facing away from the sun (in-shader terminator gate).
- Everything smooth: the voxel grid is gone. The surface is one continuous
  radially-displaced sphere mesh (2.4·R segments, capped 400) with
  temperature-band biome colours, elevation rock and snow, slope-exposed cliff
  rock and a flat ice cap; oceans are a translucent smooth sphere (lava seas
  share its topology with per-vertex alpha), rivers are the seeded downhill
  walks pressed into the mesh as blue channels, and cities / labs / shipyards /
  palaces / factories are oriented low-poly primitives (instanced per
  material+shape) with procedural emissive windows gated to the night hemisphere
  in-shader. Moons are noise-displaced smooth spheres. Same seed, same planet.
- Planet-scale proportions: cities are centred on their sites (the lot budget
  fills the whole square instead of stopping mid-scan), terrain relief and
  building heights were rebalanced against the radius (relief ≈ 0.10·R,
  height scale 0.5–0.9), the default size grew to 288 (clamp 90–384) and the
  camera moved in so the disc fills the frame.
- Continental terrain (owner pass): the continent field is a domain-warped
  LOW-frequency fbm (2 octaves, f=1.2) so the globe carries a few big cohesive
  landmasses instead of an archipelago; mid/high octaves stay out of it. The
  sea level is adaptive — the field is sampled on a fixed Fibonacci sphere and
  the 60th percentile is used, so every seed lands ~40% land. Relief is flat
  shelves (0.042·R) with mountain RANGES: ridged noise (f=4.6, 3 oct) confined
  to continent interiors AND low-frequency belts, so relief reads as folded
  chains with rock and snow bands instead of scattered cones.
- Rivers walk the smooth continent field (detail noise must not drive routing:
  it makes every shelf look sloped and traps downhill walks in place), sources
  are picked inland, momentum keeps the heading straight on flats and the
  meander is a seeded lateral sine applied at push time — no feedback loop, no
  spiralling. Each vertex is sunk once into the mesh and painted as a channel.
- Structures stand truly radial: the site basis is right-handed (makeBasis with
  −(u×r) as z); feeding the reflection to Quaternion.setFromRotationMatrix used
  to lay buildings sideways.
- Saved camera views: ?cam=x,y,z[,d] places the camera in planet-local
  coordinates (re-applied with the initial spin); an optional fourth value is
  the zoom — absolute distance from the planet centre in world units, sign
  ignored, clamped to [1.15·R, 7·R]. The "Copy view" button copies the full
  URL (seed / size / daylen / tod / cam incl. zoom) so any view can be
  revisited.
- Real-continent scale pass (owner direction): continent frequency dropped to
  f=1.05 so the globe carries a few huge masses, and coastal fracturing —
  mid-frequency noise masked to near-sea-level — cuts bays, peninsulas and
  inland seas into the coastlines without shredding the masses into
  archipelagos. Structures were scaled down to match (BS = 0.55 applied to
  every part offset, size and height): cities now read as city-states on
  continents instead of sprawling over peninsulas.
- Weather: two seeded equirectangular cloud shells (cumulus + shearing cirrus)
  built from 3D simplex noise on the sphere direction — seamless, no polar
  seam, thin polar caps. They drift against the spinning surface (one layer
  faster, one slower the other way), are lit by the fixed sun so the night
  side darkens with the city lights below, and sit above the tallest peaks.
- Volumetric weather (owner pass): the cloud texture is 2048×1024, 5 octaves
  (the last one a 37×-frequency "fluff" layer) with baked crown/base shading
  so individual systems read as lit-from-above masses, not flat stickers.
  The cumulus shell casts shadows: its custom depth pass keeps only the
  dense parts (alphaTest), so the terrain below gets dappled cloud shadows.
  At night an additive warm haze rides just under the clouds, gated per-
  fragment by the terminator — city lights bleeding into the cloud bases.
- Terrain detail: mesh density raised to 3.6·R (cap 560) and a second
  micro-relief octave (f=15.7) so the extra polygons actually show as
  surface grain instead of a smooth shell.
- Default start view is the owner's framing: planet-local (−240.87, 129.71,
  88.69) at size 288 — ~2.0·R from the centre, and that distance IS the
  default zoom (it scales with ?size). ?cam= still overrides it.
- Earth-like air currents (owner pass): the weather is ONE cumulus shell that
  rides inside the planet group, and its motion is ONE rigid longitude scroll
  for every latitude. Zonal wind belts (trade/westerly/polar shear) were tried
  twice and removed for good: any latitude-dependent differential shears a
  system into spaghetti filaments within minutes of watching, and the owner
  asked twice for clouds that keep their shape and simply flow. A uniform
  u-scroll is a rigid rotation about the pole, so systems translate forever
  without stretching. Density is painted at 4096×2048 (4× the pixels of the
  old layer). The shadow-casting depth pass samples the identical scrolled
  field, keeping dappled shadows welded to the moving puffs, and the night
  city-light haze scrolls with the same drift.
- Volumetric cumulus, no boil (owner pass): the old shell displaced its
  vertices outward along the scrolled field, and the moving field boiling
  under a 160×80 vertex grid made the whole layer vibrate; displacement is
  gone. The fragment shader now raymarches the band (R*1.02..R*1.10) as a
  real volume: eight front-to-back steps with per-step optical depth scaled
  by step length, a sun-direction occlusion tap per step for self-shadowing,
  baked crown shading for relief, and a static blue-noise dither with no time
  term so nothing shimmers. Sampling uses textureLod at a distance-derived
  lod — the march hits disjoint uv points per fragment, where derivative mip
  selection smears the layer into a grey sheet — and the contribution fades
  out near the silhouette, where tangent chords several band-thicknesses long
  always cross some system and would otherwise ring the planet with a hard
  speckled limb. Sun and camera enter the shader in the cloud mesh's own
  object space (spin AND the weather park rotation). Bloom's threshold sits
  above day-side cloud luminance so sunlit cumulus cannot bleed a grey skirt.
- Weather systems, not noodles (owner complaint): thresholding a zero-mean
  fbm near its mean percolates into a filament lattice. Density is gated by
  a low-frequency coverage mask, so clear subtropical deserts open between
  decks; inside a system the density blends a connected billowy deck with
  denser puff cores, and outside it the fair-weather cumulus breaks into
  discrete humulis fields (a second cell-frequency gate) instead of a grey
  film over the ocean. The cumulus shell also draws above the translucent
  ocean/lava shells in the transparent pass (renderOrder) — the ocean at
  renderOrder 5/6 was painting over the clouds and veiling them.
- Procedural starship hulls (owner pass; they replace the embedded naval
  glTFs, which read as ordinary sea ships): every flying class gets its own
  silhouette in the reference shelf's vocabulary — needle interceptors
  (light/heavy fighters), blunt-nosed bomber mantas with a glowing spine,
  quad-pod pathfinders with a sensor dish, long cruisers with dorsal spine and
  nacelles, sponson destroyers with a top turret, modular stacked
  battlecruisers, low-slung grey battleships with segmented ridges, faceted
  stealth reapers with red slits, ribbed pod haulers, container trains on a
  spine, habitat saucers with a glowing rim, and claw tugs with an amber
  scoop. All are lofts of superellipse station rings swept along +Z with
  plates, fins, pods and ion bells; hulls carry real girth (a 1:40 needle
  read as a sliver, not a warship). Lengths are per-class in fleet units;
  glow parts share the body's instance buffer so engines and nav lights ride
  every formation member. The Death Star keeps its special builder.
- Milky Way sky (owner pass): the gradient dome now samples an embedded
  equirectangular panorama of the real southern sky (see attributions) under
  the analytic sun glow, so the backdrop carries genuine star clouds instead of
  procedural points; the dome stays a shader on a BackSide sphere and the whole
  panorama travels inside the one file.
- Fleets crawl (owner pass): warship and merchant orbits run at a third of the
  old angular speed so formations read as processions; the solar satellites,
  spy satellites and moons keep their original pace.
- Glassy hardware (owner pass): solar plants and solar satellites are now
  clearcoated physical materials reflecting a PMREM environment baked from the
  sky panorama — mirror glints instead of dead grey slabs.
- ?cam= parsing is lenient: any comma list with at least three finite values
  places the camera, a fourth sets the zoom, anything beyond is ignored.
- Ocean reads as water, not splats (owner pass): the translucent sea shell got
  a 256×128 grid (was 144×72) with saturated depth-graded blues, a turquoise
  shelf ramp mixed in just above sea level, and opacity raised to 0.92 — the
  old flat slate-blue blobs were this shell showing through inland basins at
  low resolution and low contrast.
- Cloud coverage doubled (owner request) by widening the coverage-mask and
  deck/fair-weather smoothsteps; systems still keep their shape (rigid scroll).
- Large shields cap at 4× the largest small shield (owner request): small
  shields generate first and record their radius, large bubbles clamp to
  4·smallRmax (or 0.055·R when a seed has none) so they never swallow the
  globe.
- Fleet formations key their spacing to the class length: the formation
  stand-off is now 1.55·SHIP_LEN per member (was a fixed 4.2 units), so
  nine-unit battleships no longer interpenetrate their own hulls.
- Voxel-box index fix (long-standing): addBox pushed 24 vertices per box but
  advanced the vertex counter by 4 and indexed every face from the first
  face's corners, so all box-based parts — satellite wings, space docks,
  nav lights, window strips, hull pods — rendered as collapsed stale quads.
  Each face now owns its four corners and the counter advances 24; every
  model finally shows its real geometry.
- Solar hardware glints (owner request): satellite and spy-sat wings were
  rebuilt as outstretched arrays (chrome bus, frame booms, blue cell fields
  with bright grid stripes) and the chrome/panel materials got lower roughness
  and higher environment intensity so the panels catch the sun at any range.
- Fighters grew twin tail fins outboard of the spine and wingtip pods that
  carry the nav lamps (a single centre fin read as a toy plane).
- Cloud shadows and limb visibility (owner request): the shadow depth pass
  cut at alpha 0.4 while the visible volume renders from 0.10, so most of a
  deck cast nothing — the threshold dropped to 0.12 and dappled shadows now
  follow the moving puffs. The polar density fade that emptied the caps above
  ~59° was extended to the pole (with an explicit polar mip bump so the
  equirectangular texel convergence cannot alias into a speckled star), and
  the wide limb fade — which made scrolling systems dissolve and re-form as
  they drifted through it — was replaced by a single-tap silhouette horizon
  haze below the raymarch's knee: clouds stay visible right to the edge,
  grazing chords no longer speckle, and the tangent-chord cap keeps the ring
  soft.
- Real night side (owner request): the sun used to be derived by rotating the
  camera direction by −spin0, which pinned day onto whichever side the camera
  faced forever. It is now a fixed star anchored to the default view's camera
  placement: the hemisphere away from it stays dark at any spin or camera
  position, and ?tod= turns the planet under the star like a time-of-day knob.
  Night is night: the cloud volume's night floor dropped 0.20 → 0.045 (the
  grey "daylight" clouds are gone), the flat hemisphere fill dropped 0.45 →
  0.25, and the atmosphere rim is now gated by the sun — bright on the sun-side
  limb, nearly absent on the night limb. City lights and the warm cloud-base
  haze still carry the dark hemisphere.
- Options menu (owner request): gear button top-right opens a drawer with
  camera presets (Overview / Close orbit / Polar, rotated with the planet's
  spin) and count sliders for structures, fleet and sky objects, each bounded
  by the URL/panel maximums; Apply disposes the built world and rebuilds it
  live with a progress overlay, reusing the boot overlay's element.

ATTRIBUTIONS
- Sky panorama: "The Entire Sky in One Picture" — ESO, S. Brunier et al.,
  eso0932a (the Milky Way over La Silla), licensed CC BY 4.0.
  Source: https://cdn.eso.org/images/large/eso0932a.jpg (embedded, base64).
