# Scalpellino — Working Plan & Log

**Purpose:** let any future session (human or AI) pick up work without outside context.
Update this file at the end of every step: what was done, test results, what's next,
open questions. The step-by-step log is in `LOG.md` (newest entries at the top).

Design: [`ARCHITECTURE.md`](ARCHITECTURE.md). Rules: [`../CLAUDE.md`](../CLAUDE.md).

---

## Current status

- **Released:** v0.1.0 … v0.13.0 (CI green; v0.13.0 = milestone 13, released 2026-11-24). Milestones 0–11, Random Replicate and Sky Lab are done (see the
  milestone sections below and the log); the user confirmed the choices of M10, Random
  Replicate and v0.10.2 (2026-11-19). **v0.10.3 is built and pushed** (asked by the user
  before Sky Lab): `editor.cpp` split by topic (step 1: code moved unchanged; step 2:
  script commands as tables, selection landing in the core), a prop benchmark (DEV.md
  "Benchmark"), and what it showed: Snap to Land among many props, 2D views drawing
  everything, the 3D view's draw call per prop. Reported; the user tested it on their Mac
  and it is fine (2026-11-19). Next session: Sky Lab.
- **Sky Lab is done** (milestone 10c, design agreed 2026-11-19, Roadmap item 3): v0.10.4
  (window, live 3D preview, bake, sky modes, sun, haze band, ground, sun lock, Rebake),
  v0.10.5 (clouds) and **v0.10.6 (moon, eclipses, stars, comets, rings, rainbow, fog in
  the sky, Blend with Sun, saved skies, Randomize Sky, scene effects stored) are built and
  pushed**; the choices made without asking are listed under "Sky Lab v0.10.4 / v0.10.5 /
  v0.10.6, decided without asking" for the user to confirm. v0.10.6 also fixed JPEG and
  TGA images not loading at all (raylib had them off).
- **Milestone 11, cameras and Camera Preview, is done** (v0.11.0 camera objects, v0.11.1
  Camera Preview and presets; built and pushed). v0.11.0's choices were confirmed by the
  user; v0.11.1's are under "v0.11.1, decided without asking". **v0.11.2** (an aside the
  user asked for): built-in Sky Lab skies and plain sky bottoms kept out of graphics
  memory (choices under "v0.11.2, decided without asking"). Next: **report**, then
  **Render, the Source look, with materials** (Roadmap item 5) when the user says go; its
  open point is the reflection probes' details. The user tried the cameras (2026-11-20):
  the preview must be a draft render ignoring the View menu (Roadmap item 5); they will
  start a **new chat** for the next milestones.
- **M12 is split into 7 batches (v0.12.0 … v0.12.6), agreed 2026-11-20** (Roadmap item 5).
  **Batch 1, the render pipeline, is built and pushed (v0.12.0)**: Render button / menu /
  Cmd+Shift+K, terminal window, PNG and log in the Bottega's `renders/`, render options,
  the Camera Preview as a draft render, height fog in renders. Its choices made without
  asking are under "v0.12.0, decided without asking". Reported; the user tried it ("seems
  to work"). **Batch 2 (v0.12.1, baked direct light and shadows) was discussed in depth
  and agreed (2026-11-20)**: VRAD's methods, checked against Valve's SDK 2013 source; see
  "Batch 2 decided with the user" under Roadmap item 5 and the choices flagged "might
  change" under Open questions. **v0.12.1 is built and pushed** (the user said go,
  2026-11-21): baked direct light and shadows (`core/bake.*`, `render/baked_light.*`); its
  choices made without asking are under "v0.12.1, decided without asking" (**the user
  confirmed them, 2026-11-21**). Released (CI green). **Batch 3 (v0.12.2, bounces) was
  discussed and agreed (2026-11-21)**: see "Batch 3 decided with the user" under Roadmap
  item 5. **v0.12.2 is built and pushed** (the user said go, 2026-11-21): bounced light
  (VRAD's radiosity in `core/bake.*`); its choices made without asking are under "v0.12.2,
  decided without asking". Renders of the busy test maps (`tests/bench/render.script`) are
  in `docs/screenshots/m12-13` to `m12-16`. Reported (CI green, released); the user is
  fine with the slow bakes. **Batch 4 (v0.12.3, prop lighting and the light
  grid) was discussed and agreed (2026-11-21)**: see "Batch 4 decided with the user" under
  Roadmap item 5. **v0.12.3 is built and pushed** (the user
  said go, 2026-11-21): props lit by the bake and the light grid; its choices made without
  asking are under "v0.12.3, decided without asking"; the busy maps rendered again
  (`docs/screenshots/m12-20` to `m12-22`). **The 1000-rocks map didn't finish within the
  benchmark's hour** (2.6 million prop vertices at full quality, about 325 rays each, on 2
  threads). Reported; **the user wants an option for fewer rays for props, in the next
  batch** (see Roadmap item 5, batch 5). **Batch 5 (materials) was discussed and agreed
  (2026-11-21)**: see "Batch 5 decided with the user" under Roadmap item 5; the steps after
  it were reordered (decals added); plain-copy variants, batch editing and parent materials
  were added the same day (items 2, 19-25). **v0.12.4 (materials) is built and pushed** (the
  user said go, 2026-11-21): `.vmt` materials, the Material panel, variants, parents, helper
  maps, Source's shaders as GLSL files, glow, cheap chrome, cutouts, cheap glass, detail,
  texlights, `$reflectivity`, Render > Prop light; its choices made without asking are under
  "v0.12.4, decided without asking", the open points under Open questions ("v0.12.4 parked").
  Released (CI green). Busy maps rendered (`docs/screenshots/m12-26` to `m12-29`): rich 1.2 s,
  1000 boxes 21.6 s, 4000 boxes 133.9 s, 1000 rocks with quick prop light 56 minutes (props
  2886 s of it). Next: **report, then discuss v0.12.4b (bump maps) with the user before
  building it**.
  **v0.12.4b discussed (2026-11-21), the user said yes to every recommendation:** (1) Source
  SDK 2013's bump blend: squared weights over their sum; (2) the bake fills all 4 lightmaps
  (direct, sky and bounce per bump direction), as VRAD; (3) Source's green-channel
  convention plus a per-material "flip green" tick (our own `%` key); (4) SSBump as Source
  (`_ssbump` / `$ssbump 1`, read as the 3 coefficients); (5) each terrain layer its own bump
  map over the terrain's 4 lightmaps; (6) props: the glTF's own normal map automatically, a
  `.vmt` beside a model's texture file adds settings; (7) Phong as Source (the 2 strongest
  lights, unshadowed; per-vertex props keep their 2 lights); (8) rim light as Source (ambient
  cube along the view, Fresnel, `$rimlight*` keys); (9) read VRAD's code (needs the user's
  approval of the page) and fix the texlight scale; (10) textures with alpha and no `.vmt`
  stay opaque (Source); (11) expose the sky behind the scene too; (12) materials on
  primitives later. One release. The busy-map render benchmark drops the 1000 rocks.
  Before building, the user asked whether bakes can be faster without changing the look:
  **done (2026-11-21), the same light, released with v0.12.4b:** the tracer (`core/tracer.*`:
  surface-area tree, nearer box first, single-precision storage with the triangle test in
  double, prop models stored once and placed per prop) and a grid to find a face's patches
  (the biggest win: three loops looked through every patch of a face per luxel or ray).
  Busy maps: 1000 boxes 21.6 -> 9.0 s, 4000 boxes 133.9 -> 56.0 s; a 100-prop test scene
  122 -> 15.6 s (2 threads). Renders match the old ones within 2 / 255. Not done: testing 4
  rays at once (VRAD's SSE): after the rest, about 1.5-2x more for a large rewrite of every
  place that shoots rays; left for later. Item 9 (texlight scale, reading VRAD's code) waits
  until the user can approve the page; it blocks nothing else.
  **v0.12.4b is built and released** (the user said go, 2026-11-21; CI green): bump maps (radiosity
  normal mapping, 4 lightmaps per bumped face and terrain, SSBump, flip-green tick), props'
  glTF normal maps and `.vmt` files, Phong and rim light on props, the sky behind the scene
  exposed, and the faster bakes above. Choices made while building are under "v0.12.4b,
  decided without asking".
  **v0.12.4c** (2026-11-22): VRAD's code checked (item 9 and the bump question): texlights
  get VRAD's DIRECT_SCALE, bumped lightmaps the engine's correction (no seam).
  **v0.12.5 decals is built and released, CI green** (batch 6, the user said go, 2026-11-22): the Decal
  tool, decals kept in their brush, projected onto the surfaces in their box, editing like
  props (handles, Properties, Decals > Decal...), order, DecalModulate, renders lit by the
  surface's baked light. Choices made while building are under "v0.12.5, decided without
  asking".
  **v0.12.5b** (the user, 2026-11-22: "holding shift should be for non-snapped rotation"):
  the object rings (lights, cameras incl. the roll ring, primitives, props) turn freely,
  to a tenth of a degree, while Shift is held; without it, 15 degree steps as before.
  Brushes (Option+drag a corner) and decal rings already worked this way. Next: v0.12.6
  reflection probes, discussed with the user first.
  **Batch 7 (v0.12.6 reflection probes) discussed (2026-11-22):** 13 of 16 questions
  answered, then 1, 11 and a blending follow-up (17) the same evening (see "Batch 7
  decided with the user" under Roadmap item 5), and 22 (colouring the surfaces a selected
  probe reflects on: a View toggle, off by default). All agreed.
  **v0.12.6 is built** (the user said go, 2026-11-22): reflection probes (`core/probe.*`,
  `tools/probe_tool.*`, `render/probes.*`): the Probe tool, `env_cubemap` in the map file,
  "building cubemaps" in renders (2 passes, 1 at Draft), blended reflections of the 4 nearest
  probes, the two View toggles. Choices made while building are under "v0.12.6, decided
  without asking". Busy maps (now with probes and a shiny floor): see the LOG entry. Next:
  report, then discuss v0.12.7 (mirrors and glass) with the user.
- **v0.12.6 review fixes (2026-11-23), merged into `main` 2026-11-24 (fast-forward; the
  user chose no release of their own: they ship in v0.12.7, whose notes list them):** the user passed on another AI's review of v0.12.6 (16 findings). Each was
  checked against the code and reproduced in the app first; 15 were bugs and are fixed,
  F13 (see-through faces sorted by their centre) is the documented limitation and stays.
  Saved work: decal order range, equal-order decals stacking the same after reopening
  (`seq=` in the decal line), material undo leaving files changed outside alone, Snap to
  Ground on cut combinations, parent loops refused. Geometry: Carve on one-piece cuts, Edit
  Curve refused on turned curves. Decals: picked only where they show, meshes rebuilt only
  when their brushes change (2.1 s -> 9 ms for 1000), the render push capped at 1 cm.
  Caches: a replaced prop model rebakes, fog rebuilds the cubemaps; shiny decals count for
  the no-probes warning; probe sizes 1 and 2 say "built at 4"; overlap results cleared on
  open. Choices made: "v0.12.6 review fixes, decided without asking" under Open questions.
  See the LOG entry.
- **Batch 8 (v0.12.7 mirrors and glass) discussed (2026-11-24):** the user said yes to all
  11 recommendations ("Batch 8 decided with the user" under Roadmap item 5).
  **v0.12.7 is built** (the user said go, 2026-11-24): mirrors and reflective glass
  (`core/mirror.*`, `render/mirrors.*`, `LightmappedReflective.glsl`), starter materials,
  `%tooltexture`; its notes also list the v0.12.6 review fixes. Choices made while building:
  "v0.12.7, decided without asking". **v0.12.7b is built** (same day): `Refract` (bending
  glass, a frame copy before each face), the glass pane starter material, a built-in ripple
  normal map. Milestone 12's planned batches (v0.12.1 to v0.12.7b) are done. Next, as planned:
  water, clouds and endless planes (milestone 13 in ARCHITECTURE's table; "milestone 6" in
  the batch list), discussed with the user first; water reuses the mirrors.
- **Milestone 13 (water, clouds and endless planes) discussed (2026-11-24):** 15 questions;
  the user chose sun and sky only on endless planes (3), the camera under water later (6),
  cloud planes separate from Sky Lab's clouds (10) and **one release** (15); my
  recommendation for the rest ("Milestone 13 decided with the user" under Roadmap item 6).
  The user said go the same day. **v0.13.0 is built** (one release): water on brushes and on
  endless planes (Source's `Water` shader through the mirror pictures: reflection, murk, cheap
  water, `$reflectentities`, `$bumptransform`, built-in ripples), endless planes (`core/plane.*`,
  `scal_plane`; ground, water, clouds; sun and sky light; to the horizon), the `Clouds` shader,
  cloud shadows in the bake, four starter materials. Choices made while building: "v0.13.0,
  decided without asking" under Open questions. Released (CI green). Milestone 13 is done;
  the user liked it (2026-11-27). Next: camera effects (lowest priority), discussed with the
  user first. **2026-11-27: the user dropped camera effects and the `.glb` export** (Roadmap
  items 7 and 8); the roadmap's planned milestones are all done.
- **Next (agreed 2026-11-30, the user: "makes sense"): an editing batch, milestone 14**
  (v0.14.0): box selection of vertices and terrain points, edge handles, corner handles in 3D,
  sculpting inside the selection and sewing terrain seams, aiming lights at a point, hiding /
  visgroups for every object kind, moving objects together with brushes, the Transform dialog
  on objects, remembered curve settings per shape, texture favourites and recently used. Put
  to the user as numbered questions first (2026-11-30). **Answered so far:** 1 two releases
  (selecting and handles first, then the rest); 7 Hammer's Sew, a menu command run by hand
  (undoable); 9 hiding and visgroups for every kind of object; 10 hidden things still show in
  renders and the bake (already decided before); 11 mixed selections move, clone, delete and
  transform together (Hammer's way); 12 the Transform dialog on objects (move; rotate what
  has a direction; scale sizes primitives and props, spreads the rest about the pivot); 13
  **no** remembered curve settings: defaults every time; 14 texture favourites / recently
  used: not now, maybe later; 15 (terrain faces with more than 4 corners, align to slope,
  pyramid primitive, spiral stairs' centre column, curves editable after turning) need more
  discussion. Questions 2, 3, 4, 5, 6 and 8 were unclear: asked again in plain words.
- **Review fixes (2026-11-20), merged into `main`** (fast-forward from
  `fix/review-findings` after the user's go-ahead; no new version, so only "Latest build"
  is refreshed): version releases are
  built from the commit that added their notes; scenes share the brush list instead of
  copying it per view; edits rebuild only the touched brushes (editor, light preview,
  renderer); 64 MB undo history limit; strict numbers in terrain rows, terrain face /
  size, visgroup and combo; terrain size checked before use; dependency SHA-256 checks.
  A brush and terrain benchmark was added (DEV.md "Benchmark"). Next: watch the first
  version release made with the new release logic. See the LOG entry.
- **Roadmap:** Sky Lab → cameras and Camera Preview →
  Render (Source look, with the material system) → water / cloud planes → camera effects →
  export. **Confirmed by the user (2026-11-20)** up to camera effects; **export is not
  confirmed** (it stays last and optional). Details under "Roadmap" and "Direction".
- **Bottega** (shared folder for Mazzuola, Scalpellino and later tools): the basics are
  built (v0.9.4); models, shaders, presets and renders will use it as they arrive. See
  "Bottega" below.
- How the user likes to work: one release per step, short plain reports, ask before
  starting the next milestone (see `HANDOFF.md`).

## How to work in this repo

Build, tests, the UI script language, CLI flags, CI, releasing and the per-step checklist
are in [`DEV.md`](DEV.md). One-step-per-release: add `docs/releases/vX.Y.Z.md` and push to
`main`.

## Pinned dependencies

| Dep | Version |
|---|---|
| raylib | 6.2 |
| Dear ImGui | v1.93.0-docking |
| rlImGui | commit 5c17e70e98ae9f50ca94bdcad0e3b3536b46a203 |

Each archive's SHA-256 is in `cmake/Deps.cmake` (checked at configure time).

## Open questions (parked)

- **v0.13.0, decided without asking (confirm with the user):**
  - **Water must be level** (its normal within about 2.6 degrees of straight up, as Source's
    water is always level); a tilted water face, water seen from below and water past the
    8-picture budget are cheap water. A water brush's side and bottom faces are therefore cheap
    water (hidden in the pool anyway; Hammer users paint them nodraw).
  - **The murk is drawn into the under-the-surface picture** as height fog from far below up to
    the surface (the view's stretch under the water), with the murk's colour where the sky would
    be; Source stores the depth in the picture's alpha instead. So there is **no shoreline fade**
    (Source fades the reflection where the water is very shallow). The map's own fog is not in
    that picture (as Source); the water surface itself gets the map's fog.
  - **No `$fogcolor`: clear water** (Source warns and uses red). Cheap water then uses the
    shader's default colour (dark blue-green). Distances in `.vmt` are Hammer units x 2.54 (as
    decals' `$decalscale`).
  - **Fresnel: Source's fixed power 5.** The distance fade (Source's defaults 500 to 1000 Hammer
    units, 12.7 to 25.4 m) mixes towards Source's blended cheap pass: the probes over what is
    under the surface by Fresnel + distance.
  - **Ripples** shift the pictures by `$reflectamount` / `$refractamount` picture widths, as our
    LightmappedReflective (Source's default 0.8 would throw them far with our normal maps); the
    starters use 0.04 / 0.03. The built-in `water_ripple_normal` is the default normal map
    (Source's `dev/water_normal` isn't ours). `$bumptransform` (center, scale, rotate,
    translate) is read for the Water shader's normal map.
  - **`$reflectentities`** adds props and primitives; brushes, terrain, decals and endless planes
    are always in the reflection (they are the map). `$envmap` other than env_cubemap: cheap
    water reflects the sky.
  - **A `$basetexture` on water** is drawn lit under the reflection only when the water doesn't
    see under the surface (Source).
  - **Water lets light through in the bake**, `$forcecheap` too.
  - **Endless planes:** `scal_plane` entity (`origin` "0 0 z", `material`, `uaxis` / `vaxis` as
    Valve 220, `rotation`). The kind follows from the material (Water / Clouds shader, else
    ground; a see-through ground lets light through). Drawn 10 km around the camera, beyond
    the camera's far distance (kept just inside the far clip), so it reaches the horizon; seen
    from both sides; no hiding, visgroups or Replicate.
  - **Plane light:** the suns x N.L plus the open sky above the plane's horizon (the sky
    picture, or the ambient colour without one, as VRAD's sky light) and the minimum light;
    3 bump directions too (so bump-mapped grounds work). No point or spot lights; **a ground
    plane doesn't bounce light** (bounce rays that hit it get nothing back).
  - **Clouds:** value noise, octaves 2.03 apart; `$cover` calibrated so that share is covered;
    thicker inside; far away a pixel takes the average thickness (no flicker). Settings:
    `$cover` 50, `$cloudsize` 4000 cm, `$softness` 40, `$complexity` 5, `$opacity` 0.9, `$seed`,
    `$color`, `$shadowcolor` (the thick undersides seen from below). The sun through them:
    `1 - $opacity x thickness`, along the strongest sun for the planes' own light; up to 4 cloud
    planes shade the planes (the bake: any number). Props lit like a Source model get their sun
    dimmed at the prop.
  - **Editor:** new planes: water and ground at height 0, clouds 50 m above the top of the map;
    "Endless plane with the current texture" too. A side view's line picks within 5 pixels
    unless a brush is under the cursor; the 3D surface unless a brush is in front; World >
    Endless planes lists them. Dragging snaps to the grid; Cmd+D copies one grid step up. The 3D
    view's square is 0.75 x the map's size + 20 m each way, unlit, see-through, fading out, the
    farthest from the eye first.
  - **An older Bottega:** the three menu items write their starter material into
    `textures/starter/` if it isn't there and read the libraries again (as Rescan).
  - **Render log:** one line per plane ("endless plane 1 of 3: water at height -40 (...)");
    water's mirror line says "water at height ..., reflecting everything / the map only, and
    under the surface (murky from ... to ... cm)".
- **Milestone 13 parked (later, agreed 2026-11-24, question 6):** a camera under water.
  Source then draws everything through the water's underwater fog and shows the surface from
  below with its own material (`$bottommaterial`, also `$underwateroverlay`). Until then a
  camera under water sees the surface from below with the same water shader, no underwater
  fog.
- **v0.12.7, decided without asking (confirm with the user):**
  - **A mirror that only reflects is solid to light** (a polished floor or a wall mirror
    letting the light through looked wrong); glass that sees through lets light through, as
    agreed (answer 8 talked of glass; this narrows it to see-through glass).
  - **Which planes:** merged when the normals are within about 0.8 degrees and the
    distances within 0.5 cm; ranked by how much of the picture they cover ("nearest and
    biggest first" in one number); planes covering under 0.05% (a glass pane's edges) reflect
    the probes; 8 at most.
  - **Turning parts off:** `$reflecttexture` / `$refracttexture` set to anything not
    starting with `_rt_` (e.g. `none`; an empty value removes the key, so it means the
    default: on). The see-through is skipped when `$minreflectivity` >= 1 (never shown).
  - **The shader:** tints read as gamma (as Source's GammaToLinear); the base texture is lit
    by the flat baked light (Source bump-lights it when a normal map is set); alpha ignored
    (drawn with the solid faces); without a picture, the reflection is the probes along the
    reflected view and the see-through is the probes straight through.
  - **The pictures:** bilinear, clamped at the edges; linear light, fog in linear light
    inside them (the mirror face's own fog is added on top, as Source); the Camera
    Preview's at half its pixels. The log gives no time per mirror (the graphics card does
    the work later); the work shows in "Drawing...".
  - **Texture units:** 12 and 13 are the mirrors'; material textures now 7..11 (the
    largest shader file uses 5).
  - **Starter materials:** written by `bottega::make` only when the marker file is new (a
    new Bottega, or a folder made into one); `mirror` (tool picture Tile_13, tint
    0.85/0.87/0.9, see-through off) and `polished_stone` (Tile_19 lit, reflection tint 0.3,
    see-through off). The UI test Bottegas get them too.
  - **Tests:** the busy-map benchmark's rich map has a mirror on its wall and (v0.12.7b) a
    glass pane.
- **v0.12.7b, decided without asking (confirm with the user):**
  - **Where Refract works:** brush faces in renders and the Camera Preview (a frame copy
    before each face, far to near). Terrain and props show the probes straight through (no
    copy there); the editor shows the tool picture.
  - **The copy:** of the picture as drawn (8-bit: turned back into linear light and divided by
    the exposure; float pictures as they are), bilinear, clamped at the edges; one copy per
    face (as Source per renderable), so several panes cost one copy each.
  - **The shader:** Source's maths; `$bluramount` 1 or more = Source's 4-tap blur (its
    maximum); it replaces what is behind (alpha 1; Source writes the normal map's alpha);
    no `$bumpframe` / time animation (still pictures); `$masked`, `$vertexcolormodulate`,
    `$nowritez`, `$forcealphawrite` not read.
  - **Starter glass pane:** `$refractamount` 0.02, tint 0.85/0.95/0.9, blur 1, `$envmap
    env_cubemap` at 0.12, tool picture Tile_13; its ripples from a new built-in normal map
    `glass_ripple_normal` (256 x 256, sums of sines, made for Scalpellino; a helper map, so
    not in the texture list).

- **v0.12.6 review fixes, decided without asking (confirm with the user, 2026-11-23):**
  - **Decal order** is kept within -1,000,000 .. 1,000,000 (the file reader's old range):
    the field, the dialog, Bring forward / Send back and scripts clamp to it. A file past it
    (only v0.12.5 / v0.12.6 could write one) opens with the order clamped and a note; a
    non-integer order still refuses the file.
  - **Equal orders** stay allowed (the user agreed: placement order saved, not equal orders
    forbidden). Each decal line gets `seq=<n>`: its place among all the map's decals by
    id. Opening gives out ids in that order; files without it keep brush order.
  - **Material undo / redo** compare the file on disk with what the history left there
    (the old text on apply / redo, the new one on undo). If it differs, that file is left
    as it is and the Material panel says "<name> was changed outside Scalpellino since;
    left as it is"; the step still moves on (the history stays in order), the other
    files of the step are written.
  - **Snap to Ground** leaves a combination with nothing left of it where it is and says
    so (in the Primitives panel, as Snap to Land's "nothing below"). Plain combinations
    are sampled on every piece; a subtracted or intersected piece's samples count where
    they lie on the outside (the faces its cut made). Blended ones are as before. Snap to
    Land uses the same samples, so it rests on cut faces too.
  - **Parent loops:** a parent whose own chain of parents leads to one of the selected
    materials is left out of the Parent list, and refused if asked for anyway (scripts).
  - **Edit Curve on a changed curve** is refused with a message (undo the change, or Bake
    curve) when its corners don't match the settings moved into place (0.05 cm). Shapes
    that turn onto themselves still edit. Keeping turned curves editable (storing the
    turn with the settings) is parked below.
  - **Decal picking in 3D:** where the ray hits a surface and the decal's picture is
    drawn there (in its box, within reach, the surface facing it). A decal can't be picked
    where it hangs past the edge of its surface any more; 2D picking is unchanged (its
    outline).
  - **Decal meshes** are kept with the brushes (id and stamp) they were built on and the
    brushes' boxes by stamp; after an edit, a decal is rebuilt only if it or one of the
    brushes in its box changed, or a brush came into or left its box. Measured in the core:
    1000 decals on 1000 brushes, a full rebuild 2144 ms -> 9 ms.
  - **Decal push in renders:** about 3 depth steps as before, but at most 1 cm (at least
    0.05). Checked at 30 m with a 0.1 cm near plane: hidden behind a 2 cm panel 8 cm in
    front, and drawn in full without the panel.
  - **Model fingerprint:** a prop model's meshes (positions, texture coordinates,
    indices), its materials' cutout settings, colours and embedded pictures; worked out
    when the file is loaded and hashed into the bake key. A texture file next to the
    model counts by its name only.
  - **Fog in the cubemaps' key:** on / off, and when on its colour, start, end, base and
    thickness.
  - **Probe sizes:** "1 x 1 (built at 4 x 4)" and "2 x 2 (built at 4 x 4)" in the list;
    the file keeps the size as set (Hammer's).
  - **Find Overlaps** results are cleared and its window closed when a map is opened or a
    new one started.
  - **Scripts:** `refused <command>` (the command must be refused); `editcurve` fails
    when editing doesn't start; `closedialogs` also closes the Error message.
- **v0.12.6 review, parked:** keeping turned or mirrored curves editable (store the
  turn / mirror with the curve's settings and apply it after generating); sorting
  see-through faces by the distance to their plane instead of their centre (F13, a known
  limitation; it would fix two parallel panes but no order per face is right every time).

- **v0.12.6 parked (later, agreed):** Hammer's `sides` face list on a probe (kept in the file,
  not used); an optional box (parallax correction) per probe (Source 2 / mods).
- **v0.12.6, decided without asking (confirm with the user):**
  - **Blending weights:** 1 / (d^2 + 16^2) (16 cm keeps the weight finite at a probe), a probe
    behind the surface x 0.05, the 5th largest weight taken off the 4 kept (so a probe fades
    out just as another replaces it; at exactly equal distances an even share). The same in
    `core/probe.cpp` (tested) and the shader. Props blend per pixel like surfaces (Source gives
    a model one probe).
  - **Building:** each face drawn 2x larger and averaged down (Draft: as is), near plane 1 cm,
    a 1-pixel margin; the background (no sky) and the sky turned linear; fog mixed in linear
    light (renders mix it in sRGB: a small difference only inside probes); decals and
    see-through faces blend in linear light there too. Hammer's 1 x 1 and 2 x 2 are drawn 4 x 4
    (the smallest that works with the border).
  - **The atlas:** RGB 16-bit float; slot border side / 4 (at least 2); mipmaps made per slot,
    as many as the border allows (at most 6); the level from how fast the reflection turns
    per pixel; tiles in rows of 4096 pixels; more than 64 million pixels: not built (a
    warning, the sky instead). Texture units 14 and 15 are the probes' (material textures
    now 7..13).
  - **Kept in memory** while the bake key, the probes, the decals, the material files written
    through the panel (the files stamp) and texture filtering are the same. A `.vmt` edited
    outside the app and then Rescanned only rebuilds if the bake changes.
  - **Placing:** a 3D click snaps to the grid along the surface, the height above a floor
    (normal z > 0.7) and the distance from a wall exact; a click on nothing says so. The
    tool strip button is "Probe"; menus say "Reflection probe tool".
  - **Looks in the editor:** a grey-blue ball with a highlight (red frame when selected) in
    every view. Mirror balls: 24 cm, each its own picture (not blended), the sharpest level,
    sRGB without exposure. Reach colouring: blue, up to 65% opacity by the probe's share,
    brush faces and terrain only (props not coloured), the 128 probes nearest the selected
    one considered.
  - **Log:** "reflected by N shiny faces" = shiny brush faces whose centre gives the probe more
    than 1% weight; "inside a brush" = inside every face plane of a brush by 0.5 cm; the
    no-probes warning counts shiny brush faces and terrains (not props). Since the review
    fixes (2026-11-23) decals count too, and the line says "shiny surfaces".
  - **Tests:** `v124_materials.script` now expects the no-probes warning; the busy-map
    benchmark has probes (3, 16, 36) and a shiny floor (Rock_Face, `$envmaptint` 0.3).

- **Batch 7 (v0.12.6 probes), still open (2026-11-22):** question 1 (save probes as
  Hammer's `env_cubemap` or our own `scal_probe`), question 11 (which `$envmap` value means
  "the nearest probes" and which means "only the sky"), and question 17 (blending details:
  how many probes, how they are weighed). **Answered the same evening:** see items 1, 11
  and 17 of "Batch 7 decided with the user"; question 22 (the probe-use colouring) too
  (a View toggle, off by default). Nothing open.

- **v0.12.5 parked (later, agreed "for now"):** a face list per decal (add / remove faces
  by hand, as info_overlay's sides); two separate objects (infodecal and overlay) if one
  turns out not to be enough; decals on math primitives once they get materials.
- **v0.12.4b parked (to discuss with the user):**
  - **Bump blend energy and texlight brightness: answered from VRAD's code (v0.12.4c,
    2026-11-22, the user said check it).** Bump: VRAD bakes each bump map as plain cosine
    light; the engine then scales a luxel's 3 bump values so their average is the flat
    value (VRAD keeps a copy: `LinearToBumpedLightmap`, "matches the engine's conversion");
    the SDK 2013 shader blends with squared weights over their sum and no other scale. Done
    the same way: no seam. Texlights: `CreateDirectLights` multiplies by `DIRECT_SCALE`
    (100 x 100), as entity lights' "unit 100 distance" scale; ours lacked it (the test
    scene needed 60000, now 6, the same picture).
  - **Materials on primitives:** later (agreed, item 12); they show their material's base
    texture only.

- **Light grid "for now" choices (user, 2026-11-21):** a regular HL2-style grid (not
  per-leaf samples) and props reading the nearest sample (no blending); might change.
- **Prop lighting origin (maybe, user 2026-11-21):** Source's `lightingorigin` key (measure a
  prop's light at another point) if the bounding box centre turns out wrong for some props.
- **Batch 2 (v0.12.1) choices flagged "might change" (user, 2026-11-20).** Agreed for
  now (see "Batch 2 decided with the user" under Roadmap item 5); look at them again
  after the user has tried the bake:
  - **Rough light preview keeps its old fade** (`(1 - d/reach)^2`, ambient everywhere)
    while renders use VRAD's falloff and sky light. Check later whether the editor feels
    off next to the renders; if so, give the preview the same formulas (still no shadows).
  - **Sky Lab's lighting fields stay unused in the Source render:** soft shadows /
    shadow softness (the sun's spread is the sun light's own field, as in Hammer),
    shadow strength (would fake the light) and sky dome. Sun diffuse is used (a
    brightness multiplier on the sun). Revisit if something is missed.
  - **Primitive lightmap density:** one lightmap scale per primitive, shared by a
    combination; very thin parts may leak light. Might change once tried.
  - **Primitives and props don't bounce light** (as Source: only brush faces are bounce
    patches). **Changed in batch 3 (user, 2026-11-21): they do reflect light onto other
    things** (a deliberate difference from Source); see "Batch 3 decided with the user".
  - **Default texture scale (decided, not scheduled):** the user will change the default
    for new faces to Source's real size (0.25 in Hammer units = about 0.64 in cm), since
    the lighting now converts Source's numbers to cm. Existing maps unchanged. When:
    open (not part of v0.12.1 unless the user says so).
  - The earlier proposal recorded here (5 questions, from another chat the same evening)
    is superseded by the in-depth discussion: shadow detail = lightmap scale per face
    (Q1), sun spread on the sun light, no size on point / spot lights (Q2, Hammer has
    none), sky light (Q3, yes), primitives lit already in v0.12.1 (Q4), linear light
    (Q5: brighter than the texture is allowed; no fixed 2x overbright).

- **Curve generator parameters** in a `.map` (`core/curves.cpp curveFromKeys`) still read
  numbers loosely (`atoi`, `strtod`): not in the review's list; worth the same strict
  reading some time (a bad value there only changes a generated shape).

- **v0.12.5 (decals), decided without asking (confirm with the user):**
  - **Kept in the brush** (`Brush::decals`), so undo, copies, deletes and transforms follow
    the brush with no extra bookkeeping; in the map file as a `//@ decal` line in the brush
    block. A decal left in several pieces by clip / carve stays on the piece nearest to it.
  - **Size from the picture:** texels x `$decalscale` x 1 Hammer unit (2.54 cm), as Source's
    infodecal; `$decalscale` (default 1) added to LightmappedGeneric, UnlitGeneric and
    DecalModulate; Decals > Size from its picture sets it again.
  - **Which surfaces:** within its box (reach: 4 Hammer units in front and behind, typed in
    Properties) and facing it within 75 degrees, projected straight along its facing (as
    info_overlay). So it wraps over bevels and gentle slopes, but not round a square corner
    (that face is left out rather than smeared).
  - **Turn** is measured from world up on walls, from +Y on floors and ceilings,
    counter-clockwise seen from the front. Mirroring its brush never mirrors the picture.
  - **Renders:** a decal's picture alpha always blends (even without `$translucent`: most
    Source decal materials set it; a plain picture with alpha still works as a poster). Drawn
    without writing depth, lifted towards the camera by about 3 depth-buffer steps at its
    distance (raylib has no polygon offset). Every decal is drawn, also on brushes hidden in
    the editor (as renders draw those brushes). The render log says how many.
  - **DecalModulate** as Source: `mix(0.5, picture, alpha)` times what is there, twice; fog
    fades it to grey. Shader files say so with a new header line `// blend: modulate`.
  - **Editor 3D view:** the picture shaded like the surface under it (the editor's own flat
    shading), DecalModulate multiplied; in the flat-colours view a tinted rectangle. 2D
    views: the outline and a short tick along its facing; a click within 7 pixels of the
    outline selects it; no dragging in 2D (3D handles or typed values).
  - **Decal tool:** clicking an existing decal selects it; Option+click puts a new one over
    it. The new one faces the surface clicked, snapped to the grid along that surface.
  - **Handles:** corner drags round to 0.1 cm; the ring turns in 15 degree steps (Shift:
    freely), as the object rings; sliding snaps to the grid along the surface and moves the
    decal to the brush it ends up on.
  - **Order:** new decals get 0 (the later one on top among equals); Bring forward / Send
    back add / take 1.
  - **Visgroups:** a decal has its own visgroup ("+" and "New from selection" take selected
    decals too); it is also hidden with its brush.

- **v0.12.4c (VRAD's code checked), decided without asking (confirm with the user):**
  - Texlights keep a 1-Hammer-unit minimum distance (VRAD's emit_surface has none; it only
    matters within 2.5 cm of a light and avoids single blown-out luxels).
  - The bump correction is done in linear light on the final values (the engine does it on
    8-bit gamma values for LDR); per-vertex bumped props (our own addition, VRAD 2013
    bakes no bump light for props) get the same correction per vertex.
  - The bake key now includes the bake's version, so bakes cached before this one are
    made again.
  - Released as v0.12.4c (a fix step, one release per step).

- **v0.12.4b (bump maps, Phong, rim light), decided without asking (confirm with the user):**
  - **The texture's frame in shaders** comes from screen derivatives of the position and
    texture coordinates (no tangents stored), built like VRAD's `GetBumpNormals`: x along u,
    y along v (flipped for a mirrored texture), so the shader and the bake agree. On brushes
    the bake takes s / t from the face's texture axes; on props from the UVs per vertex.
  - **Where the 3 bump maps go:** beside the flat map in the lightmap page (4 side by side),
    below it when 4 would be wider than a page; the shader gets the offset in the vertex
    normal's z.
  - **Props per vertex:** 4 values a vertex (flat, then the 3 directions); bounce rays are
    traced for the 3 directions only above the surface. **Props like a Source model** with a
    bump map: the bumped normal lit per pixel by the ambient cube and the 2 lights
    (Half-Lambert), as Source's model shaders do.
  - **A prop material's `.vmt`:** beside its texture file (same name), else `<glTF material
    name>.vmt` in the model's folder (embedded textures have no file). Its texture values
    are files in that folder first (as written, or with .png / .jpg / .jpeg / .tga / .bmp),
    then textures of the library. Parents (`patch`) aren't followed for props yet. The
    glTF's normal map is the `$bumpmap` with `%flipgreen 1` (glTF is green-up) unless the
    `.vmt` names another bump map or sets `%flipgreen`.
  - **Phong** as SDK 2013's `phong`: `pow(R.L, exponent) x N.L x light x Fresnel ranges x
    boost x tint x mask`; Fresnel = `(1 - N.V)^2` through the 3 ranges; the exponent
    texture's red x 149 + 1; the mask is the bump map's alpha, or the base alpha with
    `$basemapalphaphongmask`. **Rim light:** `max(lights' rim, ambient cube along the view)
    x (1 - N.V)^4 x boost`, times the exponent texture's alpha with `$rimmask`. Per-vertex
    props get their 2 lights and cube from the bake for this (they had them only when lit
    like a Source model). The model shader reads `$basealphaenvmapmask` inverted, as
    Source's VertexLitGeneric.
  - **The sky behind the scene** (renders and the Camera Preview): its picture made linear
    (power 2.2), times the exposure, back to sRGB.
  - **A bumped face** for the bake is one whose material has a non-empty `$bumpmap` (helper
    pictures included); a terrain is bumped if its texture or any layer's material is.
  - **The render log** gets "bump maps: N faces with 4 lightmaps, M props with 4 light
    values a vertex".
  - **The Material panel's keys column** is as wide as the longest key, at most half the
    panel; longer keys are cut and shown whole in the tooltip (`$normalmapalphaenvmapmask`
    ran into its field).
  - **Version:** the notes are `v0.12.4b.md`, the release tag `v0.12.4b`; the app reports
    0.12.4 (CMake and the Mac's version strings take numbers only).

- **v0.12.4 (materials), decided without asking (confirm with the user):**
  - **Built-in textures are read only** (they are inside the app); the panel says so. A
    variant of one is written to the Bottega's `textures/` (its `$basetexture` names the
    built-in texture); no Bottega: it asks for one.
  - **What the panel edits:** the Textures panel's selection (click: one; Cmd+click: add /
    remove; Shift+click: a range in the list as shown). **Picking faces selects their
    materials** (the current texture, the one Apply puts on faces, doesn't change). The
    panel is a **Material** section in Properties under the face settings (Texture tool):
    shader, parent, Make a variant / New parent from these / Edit the parent, then a field per
    setting of the shader file's header, labelled with Source's key (`$envmaptint`); bright =
    the material sets it, dim = from the parent or the shader; **x** resets it. Colours: a
    swatch plus the value typed as Source writes it (`[r g b]`, may pass 1). Texlight: a
    "glows" tick box, a colour and a brightness.
  - **Files:** a `.vmt` is made on the first change, in Source's layout (keys lower case,
    `$basetexture` written out); unknown keys and blocks (Proxies...) are kept, comments are
    not. Every change is an undo step but doesn't mark the map unsaved (the files are saved
    at once); after each change all texture folders are read again (loaded pictures kept).
    Edits skip built-in materials with a message.
  - **Parents:** `include` is written from the library folder's root (`textures/walls/
    brick_base.vmt` in the Bottega, as Source's `materials/...`) and also found beside the
    material. **New parent from these** goes beside the selected materials if they share a
    folder, else at the root of their library folder; it holds the first material's
    settings (not its picture or helper maps); each child keeps what differs (written with
    `insert`, as Valve's own example) and a `""` for a setting the parent has but it didn't.
    Moving to another parent keeps a material's own settings that differ; "(none)" writes
    everything into its own file (it looks the same). A material with a parent takes its
    shader from it (greyed: Source's patch can't change the shader). `replace` only changes
    keys the parent has, as Source.
  - **Helper maps:** `_normal`, `_normalmap`, `_bump`, `_ssbump` (also `$ssbump 1`) ->
    `$bumpmap`; `_mask`, `_envmapmask`, `_spec` -> `$envmapmask`; `_selfillum`, `_illum` ->
    `$selfillummask`; same folder only; they fill a key only when the material doesn't set
    it; a variant gets its base texture's helpers. Browser marks: **V** variant, **\*** has a
    `.vmt`, **H** helper. A variant's suggested name is `<name>_variant`.
  - **Shader files:** the header line syntax `// setting: <key> <type> [default] | help`
    (types texture, float, int, bool, color, text, light); `// kind: material` is the only
    kind read for now; the body defines `vec4 shade()` and has no `#version`; errors show
    in the terminal with the file's own line numbers. The Bottega's `shaders/` is searched
    first (a LightmappedGeneric there replaces the app's).
  - **Where the files are used:** brushes and terrain (each painted layer with its own
    material) through the files; props through VertexLitGeneric with their model's own
    materials; primitives keep their own shader and show the base texture (parked).
  - **Drawing:** without a `.vmt` a texture is opaque even if it has alpha (Source; parked
    as it changes older renders); `$alpha` < 1 counts as see-through; see-through faces are
    sorted by their centre (terrain by its box), not per pixel. The normal for reflections
    travels in the vertex colour (8 bits). Exposure multiplies the whole result, reflection
    included (parked).
  - **Cheap chrome** reflects a 128-pixel-wide copy of the map's sky (about Source's default
    32-a-side cubemap, so it is soft, not a mirror); below the sky picture's cut, its plain
    colour; no sky picture: the ambient colour. Any `$envmap` value reflects the sky for now.
  - **Source's details followed:** detail is mod2x only (`$detailblendmode` not read yet),
    read without the sRGB curve; `$basealphaenvmapmask` uses the alpha in
    LightmappedGeneric and 1 - alpha in VertexLitGeneric; `$alphatestreference` default 0.5;
    `$fresnelreflection` default 1 (no Fresnel).
  - **Texlights:** brush faces and terrain (its face texture) give light; primitives, props
    and painted layers don't. Faces are cut into patches as for the bounce (4 luxels), also
    when there are no bounces (VRAD only cuts then); each light sits 1 cm off the face; the
    glowing face doesn't light itself (add `$selfillum` to make it look bright). A value
    without a brightness means 200 (Hammer's default). Props lit like a Source model may
    take a texlight patch as one of their 2 lights (as a point light). Brightness: see the
    parked question.
  - **Cut-out shadows:** brush faces only; the picture's alpha at full size, nearest texel,
    wrapped; their texture shift / scale are part of the bake key. See-through faces still
    get lightmaps and bounce light (as VRAD).
  - **`$reflectivity`** is Source's `[r g b]` (linear), still capped at 0.99 x bounce strength.
  - **Prop light quick:** a quarter of the sky rays, sun samples and bounce rays for props
    baked per vertex (as Draft), for the whole render; saved in `render.txt` (`proplight`);
    part of the bake key. The busy-map benchmark renders the rocks with it.
  - **The render log** lists the materials with settings, the shaders used, and warnings
    (a `.vmt` that can't be read, a missing parent or texture, a shader that doesn't compile).
- **v0.12.3 (props and the light grid), decided without asking (confirm with the user):**
  - **Per-vertex samples** start 0.5 units off along the vertex normal (then the usual 0.3);
    the bounce at a vertex is gathered like the primitives' cells (162 rays to the patches,
    Draft 40).
  - **A prop that casts no shadows** shadows itself through a ray test of its own triangles.
    For props lit like a Source model, the lights' visibility ignores the prop's own
    triangles (it is measured from inside it).
  - **Like a Source model:** a light counts if a ray from the lighting origin reaches it
    (Source chooses by visibility data, without a ray); they are ranked by their strength
    at the origin; the 2 strongest are drawn per pixel with Half-Lambert and VRAD's falloff,
    the others are added to the cube by how much each side faces them.
  - **Lighting origin moved out of solids:** up in 16 steps of a 16th of the prop's height.
  - **The grid** covers everything (brushes, primitives, props), centred on it, at most 2
    million samples (else none, with a note). Samples inside primitives are skipped too.
    Each side of a cube averages the rays by how much they face it; rays that hit nothing
    take the sky (picture x sky light %), rays that hit a surface its patch's light x its
    reflectivity; with bounce strength 0 (no patches) the cubes hold only the sky.
  - **Drawing:** in renders props are drawn one call per prop (not instanced), their vertex
    light read from a float texture by vertex number. The editor's drawing is unchanged.
  - **The grid view:** 12-unit cubes, sRGB (clipped), in the editor's 3D view only; it shows
    the last bake made or reused (a render or a Camera Preview Update).
- **v0.12.2 (bounces), decided without asking (confirm with the user):**
  - **Face patches:** VRAD's split along the widest world axis while a piece is 4 luxels or
    more across (maxchop = minchop = 4); Draft's coarser lightmaps make them twice as big.
    A patch's direct light is the average of the luxels on it (VRAD's AddSampleToPatch),
    without the minimum light.
  - **Terrain patches:** blocks of cells about 4 luxels wide; their reflectivity is the face
    texture's, blended toward each painted layer by its average strength in the block.
  - **Primitive patches:** their surface cells (within half a cell of the surface) in blocks
    of 4 x 4 x 4 cells, split by facing (6 directions); area = cells x cell^2; colour of the
    nearest piece (texture average x its colour, linear).
  - **Prop patches:** triangles grouped by patch-sized cells (160 units) and 6 facings;
    their direct light is computed at the patch's centre (props have no lightmaps yet);
    colour = the model's materials (texture average x colour factor) by how many triangles
    use each. Only props that cast shadows reflect (the others aren't in the ray tests).
  - **Transfers:** both patches must face each other (VRAD leaves that to visibility); the
    polygon form factor is taken unsigned (either winding order); transfers under
    1e-5 x pi are dropped (VRAD: 1e-7), which keeps big maps quicker; rays start 1 unit off
    the patches. Normalized to pi per receiver as VRAD.
  - **Onto the lightmaps:** each luxel blends its face's own patches with weights falling to
    0 at 1.25 patch widths (an approximation of VRAD's radial blending; nearest patch if
    none is that close); terrain: bilinear between its blocks.
  - **Primitives' gather:** 162 rays (Draft 40) from each surface cell; the hit patch's
    direct + bounced light x its reflectivity, cosine-weighted and normalized like the sky
    light.
  - **Stop rule as VRAD:** the light added by a bounce, summed over all patches, under 1 in
    VRAD's 0..255 units in every channel. Bounce strength 0 = no radiosity at all (no
    bounce lines).
  - **Textures that can't be read** bounce 20% grey.
  - **The log** adds where the time went (direct light, transfers, bounces).
  - **Transfers are found pair by pair once (i < j, one ray for both directions)**, and only
    between patches near enough to pass the minimum (patches sorted by area into grids):
    the same transfers as checking every pair, about twice as quick.
  - **Measured (2 threads, cloud workspace, `tests/bench/run.sh ... render`):** the rich
    map 1.5 s; 1000 boxes + 8 terrains 23 s (direct 15, transfers 7); 4000 boxes + 16
    terrains 137 s (direct 59, transfers 76); 1000 rocks of 5000 triangles 287 s (direct
    39, transfers 234: 52 000 patches, mostly the rocks'). Transfers grow with the square
    of the patch count. Reported to the user before adding anything (agreed). **The user
    is fine with these bake times (2026-11-21): no speed-up or cutoff added.**
- **v0.12.1 (baked light and shadows), decided without asking (confirm with the user):**
  - **Default lightmap scale 40 cm** (Hammer's 16 units are 40.64; rounded), allowed 1 to
    512. Faces needing more than 512 luxels a side get a coarser lightmap (doubled until it
    fits; the log says how many).
  - **Sky light strength:** a new Environment field "sky light (%)", default 100 = the sky
    picture's colours as they are (linear). With no sky picture the sky's colour is the
    ambient colour. This replaces "the Environment ambient as a multiplier" (recorded
    before building): a percentage was clearer. Sky Lab's IBL tick box and intensity stay
    unused (the sky picture always lights).
  - **Minimum light** = the ambient colour turned linear (^2.2), added everywhere: looks like
    the old flat ambient.
  - **Primitive lightmaps:** at least 4 cells across the object's largest side, at most 128
    per side; cells within 1.75 cells of the surface are lit at the nearest surface point,
    the others take their neighbours' light (so reading between cells never mixes in black).
  - **Quality:** Draft = lightmaps 2x coarser, a quarter of the sky rays (40) and sun
    samples, no extra samples (VRAD -fast). Normal = 162 sky rays, 30 sun samples when
    spread, luxels that differ from a neighbour by more than 0.02 + 10% sampled again 3 x 3.
    High = 4 x 4 extra samples and 4x the sky rays. Extra samples use a quarter of the sky
    rays (quicker; the sky light changes slowly).
  - **Samples:** luxels outside their face are moved onto it (a little inside its edge);
    rays start 0.3 cm off the surface; terrain edge luxels sit 0.2% inside.
  - **Smoothing** joins faces of different brushes too (as VRAD smooths all world faces);
    coplanar faces count once.
  - **The log notes the inverse-square lights once** ("N lights fade with the inverse
    square...") instead of per light: every light has a reach, so a per-light note would
    list them all.
  - **Spot exponent default 1** (Hammer's FGD default); 0 or 1 = straight fade.
  - **Sun brightness:** Sky Lab's sun diffuse multiplies it only when the map has Sky Lab
    settings.
  - **Exposure** (stops, on the camera) = a multiplier of 2^stops on the light.
  - **The bake key** hashes everything that lights the map (brushes, terrain heights,
    lights, primitives, props and their models, environment, the sky picture), so moving
    the camera or a bookmark keeps the bake.
  - **Camera Preview** bakes on Update, on the editor's thread (Draft; all threads), so the
    editor waits a moment on big maps. Kept like a render's.
  - **Lightmaps on the graphics card** are 32-bit float RGB (atlas pages 2048 wide, a
    one-luxel border copied from the edge); a primitive's 3D lightmap is one texture with
    its slices side by side, read trilinearly.
  - **Switching a light to 50% / 0%** starts the 50% distance at a quarter of the reach.
  - **Known gaps:** props aren't lit by the bake yet (v0.12.3); the render log can't show
    "light bake stopped" if Esc comes before the bake starts (it then just stops).
- **v0.12.0 (Render, the pipeline), decided without asking (confirm with the user):**
  - **A new Render menu** (between World and View): Render..., Update Camera Preview
    (moved there from the World menu), Quality, Anti-aliasing, Texture filtering. The
    status bar button is orange and greyed out while the map has no camera.
  - **The options are the user's settings** (`render.txt` next to the layout), not saved in
    the map. Defaults: Normal, 2x, smooth.
  - **Quality** sets the anti-aliasing for now: Draft off, Normal 2x, High 3x; the
    anti-aliasing menu also has 4x. Choosing a quality overrides the anti-aliasing chosen
    before. Too large to draw (over 16384 pixels a side or 50 million pixels, e.g. 4K at
    3x): it uses less and the log says so.
  - **Anti-aliasing** averages in linear light (as light adds up), not in the stored values.
  - **Smooth filtering** = trilinear with mipmaps; crisp = nearest pixel. The preview uses
    the render option too, not the editor's Texture > Filtering.
  - **File names:** an unsaved map is `untitled`; letters, digits, - and _ kept, the rest
    becomes _ (`camera 1` -> `camera_1`); local time; two renders in the same second get
    `_2`. Only a saved render writes its log; stopped or failed ones leave no files.
  - **The window:** modal, the log with a timestamp per line (seconds since the start),
    warnings in orange; Close (or Esc / Return) once finished; it keeps the last log until
    the next render. No camera: the window says so. One step per frame (map, lighting,
    drawing, scaling down, saving), so Esc stops between steps (not in the middle of the
    drawing).
  - **What a picture holds:** missing models are left out (a warning), missing textures are
    drawn as the checker (a warning), a map without lights gets a note (only the ambient).
    While Sky Lab is open, renders and the preview use the map's baked sky, not the
    window's live one (the old preview used the live one).
  - **Height fog in renders:** the stretch of the line of sight inside the fog layer, from
    the camera's real height (the baked sky assumes an eye at height 0).

- **v0.11.2 (built-in skies, sky memory), decided without asking (confirm with the user):**
  - The built-in skies are the 13 distinct skies of the Sky Lab test scripts, named
    by what they show; "fog in the sky" left out (the fog is the map's, not the sky's).
  - They are part of the app (no files to install), listed under "Built-in" below the
    user's own saved skies; they can't be changed or removed (save a changed one under
    your own name).
  - **The cut:** "plain" means every pixel of the row within 2 (of 255) of the bottom
    colour; the margin past the fade is **5 degrees**; never above the horizon; only when
    it saves 5% or more; any sky picture, not only Sky Lab's; Sky Lab's own live preview
    (while its window is open) isn't cut (it is small and short-lived).

- **v0.11.1 (Camera Preview, presets), decided without asking: the user said the choices
  "seem good so far" (2026-11-20; not tried in the app yet).** Kept for reference:
  - **Cmd+K** draws the preview (K is the camera key; also the panel's Update button and
    World > Update Camera Preview).
  - **Layout:** the right column is now Textures (top half) / Properties / Camera Preview
    (the lower 42% of the bottom half). The saved layout resets once to this (dock
    layout version bumped). Without a camera the preview's space goes to Properties.
  - **What it shows now:** textures always; the map's sky and fog whatever the View menu
    toggles say; the rough light preview only when it is on (it costs time); hidden
    brushes, and primitives / props hidden with the View toggles, stay out; Sky Lab's
    live sky while Sky Lab is open (as the 3D view). **Overruled by the user
    (2026-11-20):** the preview must ignore every View option and show hidden things;
    to fix in M12 (see Roadmap item 5).
  - **Size:** drawn as large as the panel at the picture's shape, at screen resolution
    (not the picture's pixel size); resizing the panel scales the last picture until the
    next update. "Out of date" shows when the map (anything undoable) or the active
    camera changed since; View toggles and Sky Lab's live edits don't count.
  - **Near** cuts through solid brushes as they are (you see through, nothing is capped);
    looking into a hollowed room through its wall works.
  - **Orthographic** cameras see the sky as almost one colour (every ray is parallel).
  - **Presets** hold the settings only (lens, near / far, size, orthographic and its
    width, exposure), not position, angles, name or colour. Names are cleaned for files
    ("Portrait/50" becomes "Portrait_50"); saving under an existing name replaces it;
    deleting a preset is deleting its file in the Bottega (no button). Presets need the
    Bottega, as saved skies do.

- **v0.11.0 (cameras), decided without asking: confirmed by the user (2026-11-20, "seems
  sensible").** Kept here for reference:
  - **Shortcut Shift+K** (K is free; C is the curve tool); the tool is in the World and
    Tools menus and the tools strip.
  - **Defaults:** 50 mm lens (39.6 degrees), 1920 x 1080, near 4 units, far 100000 (1 km),
    orthographic width 1024 units, amber marker. The field of view is measured across the
    picture's **longer** side and mm are on a **36 mm (full-frame) sensor** across that
    side, so a portrait picture keeps the lens's angle along its height.
  - **Active camera:** the first camera made is active; new and duplicated cameras never
    take over; deleting the active one makes the first one left (map order) active; a
    file with none or several active opens with the first. Unticking "active" isn't
    possible (make another one active instead).
  - **Names** `camera 1`, `camera 2`... (the lowest free number); a duplicate gets the next
    free name, offset by one grid step like other duplicates.
  - **Roll:** positive tips the camera to the right (clockwise seen from behind it). The
    roll ring is yellow, 1.35 x the other rings, round the view direction; in a 2D view it
    shows only when the view direction points enough toward or away from you (else it
    would be a line you can't turn by dragging; type the roll).
  - **Rings** turn a camera about its own position (like a light), keeping its frame (the
    world rings also change roll when the camera is tilted, as turning a real camera does).
  - **Aim at a clicked point:** in a 2D view the point is taken at the camera's own depth
    (the top view aims level); in 3D the first brush or terrain surface under the cursor
    (primitives and props aren't hit yet), else 10 m along the ray. The roll is kept.
  - **Drawing:** pyramid 56 px long on screen toward the picture frame (an orthographic
    camera: a box as wide as its picture, which can be large), a small triangle on the
    top edge for "up"; marker a diamond in the camera's colour, a white dot on the active
    one; inactive cameras dimmer.
  - **Properties** edits one camera at a time (several selected: the count, the rings and
    aim work on all); the camera tool lists the map's cameras with a dot to make one
    active and a click to select it.
  - **Saved** as `scal_camera` (keys listed in ARCHITECTURE §6 "Cameras"); angles
    Hammer-style (pitch positive down), like lights' `angles`.
  - **Not for cameras (like lights):** Multi- / Random Replicate, Snap to Land, hiding and
    visgroups, Cmd+E. The 3D rectangle select includes them. Exposure is stored only;
    depth of field waits for the camera effects.

- **Sky Lab v0.10.4, decided without asking (confirm with the user):**
  - **Lock on by default:** the first time Sky Lab opens in a map with a sun light, the
    lock is ticked and the sky's sun starts on the light (untick to separate them).
  - **Names of baked skies:** a saved map's sky is `skies/skylab/<map name>`; an unsaved
    map gets the first free `skies/skylab/untitled_<n>` and keeps it, so two unsaved maps
    never share a file. Applying again overwrites the map's own file.
  - **Directions:** azimuth is measured like a light's yaw (0 = +X, counterclockwise seen
    from above); the compass disc is drawn like the top view (+Y up); the inner ring is
    the horizon, the edge 30 degrees below it.
  - **Units:** disk size in degrees across (default 2.5; Bryce has a 0..100 slider),
    horizon illusion in % larger at the horizon; the other values 0..100 as in Bryce.
  - **Fields:** a slider and a typed field side by side for every value (like Bryce); no
    shortcut, World menu only (World > Sky Lab..., World > Rebake Sky Lab sky).
  - **Atmosphere off** is one plain colour all round (no ground colour), as Bryce uses it
    for plain backgrounds; haze still shows if left on (Bryce: set haze to 0).
  - **Ambient** can also be edited in Sky Lab (Scene lighting); it is the same value as
    World > Environment's.
  - **A missing PNG** (another machine, a new Bottega) is baked again when the map is
    opened, if a Bottega is set; that is no undo step and doesn't mark the map changed.
  - **Sky colours:** Soft and Darker come from a small light-scattering model of the air
    (a table per sky), then a colour grade toward Bryce's clean blue (Soft paler, Darker
    deeper). A tiny fixed dither stops banding in the 8-bit PNG.
  - **Presets and Randomize Sky** were agreed but not scheduled: they come with v0.10.6.
  - The NASA moon map is in `assets/moon/` (1024x512) already, used from v0.10.6. **Credit
    it as "NASA's Scientific Visualization Studio"** (user, 2026-11-20): THIRD_PARTY.md,
    `assets/moon/CREDIT.txt`, and next to the built-in moon in Sky Lab when it is used.
- **Sky Lab v0.10.5 (clouds), decided without asking (confirm with the user):**
  - **Each layer has its own** cover, frequency, amplitude, turbulence and complexity
    (Bryce moves both layers with one set of sliders). Turbulence and complexity are
    sliders (Bryce: +/- buttons on the cloud texture; no Deep Texture Editor, as agreed).
  - **One cloud height** for both: cumulus from 0.6 to 4.6 km, stratus two and a half
    times higher. As in Bryce it also widens the haze band; the default (35) leaves
    v0.10.4 skies as they were. Layers follow the planet's curve and fade toward the
    horizon.
  - **Pattern seed** with a New pattern button (not in Bryce; Bryce changes the pattern
    through its texture library).
  - **Colours:** the lit side takes the sun's light (white at midday, the sunset's colours
    low down), the shaded side is the cumulus colour times the sky's colour (blue-grey),
    stratus are thin and bright with a touch of the sky dome colour. Stratus are streaked
    along one direction set by the seed. **At night clouds are dark shapes** until the
    moon lights them (v0.10.6).
  - Cloud shadows and the darker scene under heavy cover are stored for the renderer.
  - **Bakes use all of the machine's threads** (the core now links threads). 2048 wide
    with both layers: 0.4 s on 2 threads here; 8192: 5.5 s.
- **Sky Lab v0.10.6 (night sky and effects), decided without asking (confirm):**
  - **Moon phase** 0..100 is the month (0 new, 50 full); **the lit side always faces the
    sun**, as in the real sky (so 25 and 75 look alike). The moon has its own size,
    intensity and glow (Bryce shares the sun's); horizon illusion is shared.
  - **Own moon images** go in the Bottega's `skies/moons/` (left out of the sky list);
    2:1 = a map wrapped on the ball, square = a photo of the face; bigger than 1024 wide
    is scaled down. The built-in moon shows "NASA's Scientific Visualization Studio".
  - **Stars:** the random field has real-sky brightnesses and colours (Bryce: all the same
    brightness); comets work with both fields (Bryce: random only). Instead of Bryce's
    trackball, **latitude and star time** (the sidereal hour) place the sky; north is +Y,
    east +X. Stars show only where the sky is dark (night, a total eclipse).
  - **Rings** round both the sun and the moon; radius 50 = 22 degrees, the secondary at
    about 46.
  - **Rainbow:** "radius" is the bow's width, as Bryce's guide says (the bow itself stays
    at 42 degrees, the secondary at 51).
  - **Fog in the sky:** the eye is at height 0; thickness 0 (all older maps) keeps the fog
    out of the sky; the sky is out of date when the map's fog changes (Rebake).
  - **Blend with Sun** works on Soft and Darker skies; its defaults (on, colour 60,
    luminance 100) give exactly the v0.10.4 / v0.10.5 skies (checked byte for byte).
  - **Saved skies** are named files in the Bottega's `presets/skies` (not Bryce's seven
    memory dots); loading one keeps this map's sun lock and baked size. Randomize keeps
    the lock, the baked size and the moon texture.
  - Stored for the renderer: Volumetric World, colour perspective (default 0 1 88, from the
    guide's example), IBL with an intensity.
  - **Found and fixed:** raylib was built without JPEG and TGA, so `.jpg` / `.tga`
    textures, skies and JPEG textures inside models silently loaded as nothing. Both are
    on now.
- **Milestone 8, answered by the user (2026-11-16):** sky in the 3D view toggled from the
  View menu; a very rough light preview, not computed while off; fog on/off, off by
  default; the sun's direction separate from the sky; selected lights get xyz rotation
  rings.
- **World, decided without asking (confirm with the user):**
  - Lights are selected apart from brushes (a plain click on one drops the other);
    the select tool also picks lights; only lights move by dragging their marker.
  - Ring turns snap to 15 degrees (typed pitch/yaw for anything else).
  - The light preview cuts faces into ~64-unit triangles so lights in the middle of big
    faces show; brightness 200 = the texture as it is at the light.
  - Sky, preview, fog and figure toggles are editor settings (not saved in the map);
    the figure's position and the bookmarks are saved in the map.
  - Built-in skies: the three panoramas (the matching cube crosses are the same skies).
- **Math primitives, decided with the user (2026-11-18):** they sit beside brushes (low-
  poly shapes stay); objects like lights; brush tools don't touch them; Bryce-style
  combining wanted; saved maps keep them as primitives, only exports make meshes;
  per-axis size allowed; kinds: sphere, cube (rounded), cylinder, cone, torus, capsule,
  disc.
- **Math primitives, confirmed by the user (2026-11-18):** the choices below are fine.
- **Math primitives, decided without asking:**
  - A click selects the whole combination; Properties lists the pieces to pick one.
  - Size handles only on a single selected primitive; rings around any selection.
  - A combination can use up to 4 different textures (more fall back to the colour);
    16 pieces per combination are drawn.
  - The cut surface of a subtract piece shows that piece's own texture (as in Bryce).
  - New primitives get the current texture (or "flat colour" in Properties).
- **Props (M10), from the user:** a prop is a model with its textures; Scalpellino opens
  both `.glb` and `.mazz`. `.mazz` reading follows Mazzuola's file format, which is final
  at its milestone 1 (Mazzuola's plan still lists "Scalpellino reading .mazz or .glb
  only?" as open: the answer is both).
- **Props (M10), decided with the user (2026-11-18):**
  - **Instancing:** each model is loaded once; every copy is drawn from that one mesh, so
    scattering hundreds (Random Replicate) costs little.
  - **Lighting:** v1 props get the editor shading plus fog; the rough light preview on
    props comes later.
  - **Scale:** per-axis sizes are possible (typed fields and handles), but **uniform by
    default**, for props **and for primitives** (a change to how primitive handles work
    now: today Shift scales evenly; to be reversed so even scaling is the default, with a
    modifier for per-axis; details to settle when building it).
  - **Shortcut and panel:** Props tool on **Shift+P**; a Props panel next to Textures,
    searchable by name (thumbnails later).
  - **Placing:** like a primitive: it is moved around the same way and can be snapped to
    a surface (Snap to Land), Return creates, Esc cancels.
  - **Loader:** cgltf (single header, MIT, pinned) in `src/io`, not raylib's `LoadModel`:
    the core stays graphics-free and headless-testable, and picking and landing need the
    triangles on the CPU. The user had no preference (technical choice). Also used for the
    M13 export.
  - **Where models live:** in Bottega's `models/`, one self-contained folder per model;
    a prop stores its relative name (see "Bottega").
- **Props (M10), decided without asking (confirm with the user):** static meshes only
  (animations, skins, cameras, lights ignored); base colour plus optional texture,
  embedded or external, several materials per model, grey where a texture is missing;
  alpha opaque and cutout only; metres x 100, Y-up to Z-up, the model's origin is its
  pivot; saved as a `scal_prop` point entity (path, origin, rotation, scale; unknown keys
  kept); a missing file shows as a box with a warning and is kept on save; models reload
  through Bottega's Rescan command (no watching, not automatic); 2D views show a rotated bounding
  box, 3D picking uses triangles; Snap to Land works on props (landing generalised to any
  object); hiding / visgroups as for primitives (not yet); `.mazz` after `.glb`, behind a
  loader interface; a small generated `.glb` as test asset; a triangle-budget warning.
- **Props (M10), built (v0.10.0). Decided while building, confirmed by the user (2026-11-19):**
  - **`.mazz` is not read yet**: it waits for Mazzuola's final file format; the loader sits
    behind `ModelStore`, so it is an extra reader later.
  - **Model names:** a folder with one model file is that folder's model (`models/tree`,
    whatever the file is called); with several files the one named like the folder is the
    model, else each file is its own model; loose `.glb` files in `models/` are models too.
    Spaces become `_`.
  - **Handles:** even scaling is now the default for primitives too, **Shift = one axis**
    (the two old UI scripts were adjusted).
  - **Depth in 2D views:** a click in the top view puts the prop on top of the last box
    drawn (else z = 0); in the front and side views the depth is the middle of it. Type
    the exact place in Properties.
  - Props are deselected by every other object tool, as lights and primitives are; Snap to
    Land / Ground, Duplicate (offset by the grid size), Delete and Multi-Replicate (turns
    and scales props about the pivot) work on them. Hiding and visgroups do not cover props yet.
  - cgltf 1.15 is vendored in `third_party/cgltf` (archive downloads are blocked here) with
    its global symbols renamed (`src/io/cgltf_rename.h`), because raylib bundles its own copy.
  - 3D drawing: each model is uploaded once (mesh chunks of at most 65535 vertices) and
    every prop is drawn from it with its own matrix; backface culling is off for props;
    editor shading, alpha cutout and fog in one shader; light preview on props later.
  - Triangle budget per model: 200000; a prop whose model is above it shows a "heavy
    model" warning in Properties (it is still drawn).
- **v0.10.3 (asked by the user: split, both steps; benchmark for my own use; target
  hundreds to thousands of props), decided without asking:**
  - The script interpreter became tables of commands inside the Editor (not a separate
    class): the commands use the editor's internals, so a separate class would have meant
    rewriting every line for no gain. Equivalence checked: all 402 `expect` lines in the
    scripts reach the same check as before.
  - Drawing props: GPU instancing, frustum culling, 2D culling. Screenshots match the old
    path (culling: identical; instancing: 1–6 edge pixels differ from rounding).
  - Not done: building the scene once per redraw instead of per view (0.4 ms x 4 at 5000
    props: not worth it yet); distance / LOD for heavy models (the software GPU here can't
    say whether a real one needs it).
- **v0.10.2, decided without asking; confirmed by the user (2026-11-19):**
  - **Snap to Land, what counts as below:** surfaces under the object's middle height.
    So it ignores a shelf over it and a neighbour it overlaps, and comes up out of what
    it is sunk into only up to half its height (sunk deeper, it goes down).
  - **Several selected objects:** one lands on another selected object only if it started
    entirely above it (stacks stay stacks; scattered copies all reach the ground).
  - **Rectangle select:** 3D view only (the 2D views could get it too: ask); selects what is
    *wholly* inside (so the floor isn't swept up); Cmd+drag adds; a drag that starts on a
    selected object's ring or size handle still turns / sizes it.
  - **Show primitives / props:** View menu tick boxes, no shortcut; not saved in the map;
    Cmd+U and adding a new one show them again.
  - **Model name clashes:** the first file in name order keeps the name, the others are
    listed in the Props panel (keys are not changed, so existing maps still find their models).
- **Outside review (another AI, at v0.10.1), checked 2026-11-19:**
  - Fixed in v0.10.2 (each with tests that failed before): NaN / infinity accepted in
    `.map` numbers; props landing on their box corners; "unsaved" after undoing back to the
    saved state; model name clashes silently hiding a file; project version 0.0.1 (now taken
    from the newest release notes).
  - **Done in v0.10.3 (were parked):** split `src/app/editor.cpp` (~4,300 lines) into smaller
    modules step by step; measure drawing of many props (each prop is one draw call per
    mesh; meshes are shared) on the Mac before considering GPU instancing. Ask the user
    when to do these.
- **Random Replicate (v0.10.1), decided without asking; confirmed by the user (2026-11-19):**
  - **Shortcut Cmd+Shift+R** (Edit menu); Cmd+R stays Rescan.
  - **The selection is one piece:** each copy of the whole selection gets one offset, turn
    and size, about the selection's centre (as in Bryce), not each object on its own.
  - **Ranges:** offset and turn are -x .. +x per axis (defaults: 400 units in X and Y, 0 in
    Z; turn 0 / 0 / 180 degrees); size from / to in % (default 80–120), the same on all
    axes unless "each axis its own size" is ticked. Up to 2000 copies.
  - **Seed:** a typed number plus a **New seed** button; the same seed gives the same
    copies on every machine. The settings are remembered while the app runs, not saved
    in the map.
  - **Brushes only move**, rounded to whole grid steps while grid snapping is on.
  - **No landing built in:** the copies stay selected, so Cmd+J (Snap to Land) drops them
    onto the land; the window says so.
  - Multi-Replicate and Random Replicate windows never stay open together.
- **Idle CPU test (agreed 2026-11-18; done):** `tests/ui/idle.sh` runs with a map open
  (terrain, primitives, lights, sky, fog, light preview on, map saved and re-opened) and
  expects 0 CPU ticks over 10 s; a busy control proves the measurement; in CI at 1x and 2x.
  See DEV.md. (No new script command was needed: a script without `quit` leaves the app
  idle.)
- **v0.9.2, decided without asking (confirm with the user):** blend is set per piece
  (selecting the whole combination sets it for all); textures melt over the widest blend
  in the combination; Multi-Replicate's default offset is 4 grid steps along X; Snap to
  Land handles selected objects lowest first, so stacked ones land on their new spots.
- **Bottega:** decided with the user; see its section.
- **Primitives extras, later:** "align to slope" for Snap to Land; hiding primitives / visgroups; the Transform dialog on
  objects; Bryce's other shapes (pyramid; the endless ground plane came with v0.13.0) if wanted.
- **World extras, later:** hiding lights / lights in visgroups; moving lights together
  with brushes in one drag; aiming a light at a clicked point; lights in the Transform
  dialog.

- **Curve tool extras:** drag curved-wall depth in other views; stairs centre column;
  dome / cone / torus / helix ramp; per-shape remembered settings.
- **Terrain, decided without asking (confirm with the user):**
  - A sculpt stroke is applied when the mouse is released. It's an edit, like moving,
    not a creation, so the Return rule doesn't apply. Esc during a drag cancels it.
  - Clip, carve and hollow turn a terrain brush back into a plain brush. Vertex editing
    and snap to grid keep the terrain while its face stays one face (v0.7.1).
  - In 2D views the full grid is drawn. In 3D, a selected terrain shows only its outline.
  - v0.7.1: Make terrain = pick faces (Return makes, Esc stops); selecting brushes no
    longer takes their top face. Max 8 textures per patch (face + 7 painted). Painting
    is by shares (order doesn't matter). In 2D, brush corners win over terrain points
    on the same spot; terrain points are the only handles picked in the 3D view.
- **Terrain extras, later:** faces with more than 4 corners (e.g. a cylinder's cap: clip
  it for now); marquee (box) selection of terrain points; sculpting limited to the
  selection; edges between different grid sizes or where a triangle's split edge meets
  a quad's plain edge (they only match where grid points meet).

- **Texture browser, later:** tags, folders/collections, favourites, recently used,
  sorting by size, previews of how a texture tiles (user: "eventually a lot of
  functionality, e.g. tags; for now searchable by name is fine").
- **Native dialogs are untested on a real Mac by the AI** (CI compiles them; no GUI there).
  Ask the user to try Cmd+O / Cmd+Shift+S / Texture → Add folder → Browse.

- **Vertex tool extras:** edge handles (drag an edge = both its corners), marquee
  (drag-box) vertex selection, corner handles in the 3D view. Not in v0.2.0.
- **Grid-friendly angles:** user asked for "rotate by exact dimensions"; delivered as typed
  angles + Pythagorean angles. Note for the user: slopes like 1:2 can't keep rotated
  corners on whole numbers (irrational sin/cos) — build such slopes with the vertex tool.

- **Fly-mode up/down keys:** Q/E for now. User hasn't specified.
- **Multi-selection click:** a plain click (no drag) on a brush that is part of a
  multi-selection narrows the selection to that brush; dragging moves the group.

## Milestone 2 — Precision (done, v0.2.0)

Delivered: vertex tool, snap vertices to grid, pivot, grid-friendly (Pythagorean)
rotation angles, microgrid + custom grid sizes. See log. Not done (parked, below):
edge handles, marquee vertex selection, vertex handles in the 3D view.

## Milestone 3 — Textures (done, v0.3.0)

Delivered: texture library (built-in + user folders), textured 3D view, browser with
search by name, texture tool (pick faces), Face panel, Texture menu. User wants later:
**tags and much more browser functionality** (parked below).

## Milestone 4 — Shaping (done, v0.4.0)

Delivered: clip tool (2-point drag + 3 draggable points, keep both/front/back, typed
points), carve with selection, hollow. Not done: merging carve fragments into fewer
pieces (carve can leave more pieces than strictly needed).

## Milestone 5 — Curve tool (done, v0.5.0)

Delivered: arch (square top, legs), ring / pipe / cylinder (sweep), curved wall
(quadratic, bend handle), spiral stairs (top view), arched opening (box cut + arch-slice
refill), generated groups (regenerable, follow moves, bake), Properties panel with typed
fields, handles in all 2D views (incl. depth), Return/Esc. Not done (parked): editing
curved-wall depth by dragging in other views (typed only), centre column option for
stairs, more shapes (dome, cone, torus, helix ramp).

## Milestone 6 — Workflow + shapes (done, v0.6.0)

Delivered: block primitives, dome / helix ramp / straight stairs / stairs column,
hide/show + visgroups (saved), overlap finder with camera jumps, views to origin.

## Milestone 7 — Terrain (done, v0.7.0)

Delivered: terrain from 4-cornered faces (2–32 cells), resampling grid-size change,
sculpt (raise / lower / smooth / flatten / noise) and paint / erase with typed radius,
amount, strength and falloff, a circle laid on the surface, dab spacing, one undo step
per stroke, stitched neighbours (shared points), heightmap import, `.map` storage, 3D
blend of two textures, picking raised terrain. Original draft kept below.

### Draft (as planned)

User: "a terrain tool like Hammer's, maybe better"; keep it in our own `.map`; export
decided at the end.
1. Data: a terrain patch = a brush face turned into an N x N grid (power, e.g. 8/16/32)
   of height offsets along the face normal + per-vertex blend alpha (2 textures). Stored
   in the `.map` as an entity (`classname` `scal_terrain`) or `//@` metadata on the brush.
2. Rendering: triangulated grid in 2D/3D views; textured with blend in the 3D view.
3. Sculpt tool: raise / lower / smooth / flatten / noise; radius, strength, falloff as
   typed fields + on-screen circle (no mouse wheel); works across patch borders.
4. Paint tool: blend between the face texture and a second texture.
5. Neighbouring patches stay stitched (shared edge heights averaged / locked).
6. Heightmap import (PNG -> heights). Undo for strokes (one command per stroke).
7. Tests: grid maths, stitching, smoothing, round trip; UI scripts.

## Milestone 8 — World (done, v0.8.0)

Delivered: point / spot / sun lights with rotation rings, sky picker (panoramas and cube
crosses, a setting rather than a sealed box), ambient, fog, rough editor preview with
View-menu toggles (sky, light preview, fog), camera bookmarks, 175 cm scale figure.

## Milestone 9 — Math primitives (done, v0.9.0 … v0.9.3)

Delivered: Bryce-style sphere, rounded cube, cylinder, cone, torus, capsule, disc drawn
exactly per pixel; combining (add / subtract / intersect) and blending (v0.9.2); object
handles shared with lights (move, rings, size handles); units changed to 1 unit = 1 cm,
Snap to Land / Ground, Multi-Replicate (v0.9.2); ImGui ID fix (v0.9.1); single pieces of
a combination and a non-blocking Multi-Replicate window (v0.9.3).

## Roadmap (revised 2026-11-18; steps 4 to 7 confirmed by the user 2026-11-20, step 8 not)

1. **M10 Props (done, v0.10.0)** — static models with their textures, no physics. `.glb`
   first; `.mazz` once Mazzuola's file format is final. Placed, turned and sized like primitives (shared
   object handles), Snap to Land works on them, reload when the file changes. Texture
   filtering follows Scalpellino's Crisp / Smooth switch.
2. **Random Replicate (done, v0.10.1)** (Bryce) — scatter copies with random offset / turn /
   size ranges, for props and primitives (brushes: offset only, as with Multi-Replicate).
3. **Sky Lab** — **done (v0.10.4 to v0.10.6)**. (Bryce; agreed with the user in a separate chat, missed here until they
   pointed it out) — make skies instead of only loading images. **Everything Bryce's Sky
   Lab has** (user: "it is amazing"): sun and moon (position, size, glow, colour, moon
   phase, halos / rings), stars and comets, cloud layers (cumulus / stratus, height,
   cover, frequency, amplitude, colours), atmosphere (sky colours, haze, fog, colour
   perspective, rainbow), sky modes (soft / darker / custom / off). The Bryce guide (the
   user's PDF) is the reference: ask the user to attach it again before building.
   - **Baked:** a live preview while tweaking; the result is a panorama for the existing
     sky loader (no cost when idle). The settings are saved in the map, so Sky Lab can be
     reopened and tweaked.
   - **Sun lock:** if the map has a sun light, Sky Lab shows a tick box that locks the
     sky's sun position to that light. No sun light, no tick box.
   - Generated skies go to Bottega's `skies/` once Bottega exists.
   - Comes after Random Replicate, before the renderer, so renders get good skies.
   - **Design agreed with the user (2026-11-19)**, from the Bryce 7 Artist Guide's Sky Lab
     chapter (Sun & Moon, Cloud Cover, Atmosphere, IBL tabs; the Sky & Fog palette's sky
     modes, memory dots and Randomize):
     - **The split:** Sky Lab has every control and all of them are saved in the map.
       What is part of the sky *picture* is baked now: sky modes (Soft, Darker, Custom,
       Atmosphere Off) and sun-dependent colours; sun and moon (position, disk, glow, size,
       horizon illusion, colour, rings); moon phase, earthshine, edge softness, texture;
       stars (random with a seed, or Earth's sky from the Yale Bright Star Catalogue),
       comets; cumulus and stratus clouds (cover, height, frequency, amplitude, colour,
       turbulence, complexity, spherical); the haze band, fog in the sky, rainbow, Blend
       with Sun. What lights the *scene* is stored now and used by the renderer (M12):
       shadow strength and softness, sun diffuse and specular, sky dome colour, ambient
       (the existing setting), cloud shadows, colour perspective, Volumetric World, fog
       and haze on objects, IBL (the baked sky lighting the scene).
     - **Left out:** cloud motion (speed, direction, turbulence over time), Link Clouds to
       View, Fixed Cloud Plane (animation-only or meaningless for one baked picture). Link
       Sun to View is parked until cameras (M11). No Deep Texture Editor: clouds get typed
       noise settings.
     - **Window:** World > Sky Lab..., a window that doesn't block the editor (like
       Multi-Replicate), tabs Sun & Moon / Clouds / Atmosphere, every value typeable, a
       small compass disc to drag the sun, a flat strip of the whole panorama. **The 3D
       view is the live preview** while the window is open (its sky shows even if the View
       toggle is off, and goes back when the window closes): computed at about 256x128
       while a value is dragged, once at about 1024x512 on release, nothing while idle.
       Apply bakes and is one undo step; OK applies and closes; Cancel drops the changes.
     - **Generation** in `src/core` on the CPU (testable headless, the same everywhere).
       Bake 2048x1024 by default, 4096 and 8192 as options, with a progress bar. 8-bit
       PNG; HDR waits for the renderer. Sky colours: a simple scattering model tuned
       toward Bryce's soft blue look (not physically exact).
     - **Saving:** the settings as the worldspawn key `_scal_skylab`; the PNG in Bottega's
       `skies/`. The settings decide the picture, so a missing PNG is rebaked from the map.
       **No Bottega set: Sky Lab asks for one** (user).
     - **Below the horizon:** the haze colour fades to a ground colour the user picks.
     - **Sun lock** (only if the map has a sun light): with it ticked, moving the sun in
       Sky Lab turns the sun light too (one undo step); turning the sun light later marks
       the sky "out of date" with a **Rebake** button (Sky Lab and World menu), never an
       automatic rebake.
     - **The moon moves freely** (not Bryce's always-opposite-the-sun); its phase is a
       slider. **Eclipses** wanted (user); see below.
     - **Fog:** one fog shared by Environment and Sky Lab: today's distance fog plus Bryce's
       base height and thickness (fog lying in valleys); the editor's rough fog stays
       distance-only.
     - **Presets:** Bryce's saved-sky slots and Randomize Sky, presets in Bottega's
       `presets/skies`.
     - **Moon texture:** the user's NASA colour moon map (LROC, 2:1), shipped at 1024x512 as
       the built-in moon, wrapped on a ball so phases fall on the real shape. The user's own
       image: square = a photo of the face, 2:1 = a map; bigger is scaled to 1024 wide.
     - **Releases:** v0.10.4 window, preview, bake, sky modes, sun, haze band, sun lock;
       v0.10.5 clouds; v0.10.6 moon, stars, comets, rings, rainbow, Blend with Sun, fog in
       the sky, eclipses.
   - **Eclipses, decided without asking (told the user, confirm):** solar: the moon is
     always drawn in front of the sun; the covered share darkens the sky and the glow; fully
     covered gives a corona (strength, size) and lets stars show; a smaller moon leaves a
     ring; a "Move moon onto sun" button; the moon's face is dark (earthshine only) during
     a solar eclipse whatever the phase. Lunar: an amount slider (0..1) and a colour (copper
     red), Earth's round shadow moving across the disk.
4. **Cameras and Camera Preview** (M11; done: v0.11.0, v0.11.1) — camera objects (many, one
   active), options and presets (field of view, image size...), and the small preview: an
   approximation of the final picture, shaders included, updated only on a keybind or
   button, shown only while the map has a camera. Full option list under "Direction" →
   "Camera options".
   - **Decided with the user (2026-11-20):**
     - **The preview before the renderer exists:** in M11 the Camera Preview shows the
       camera's view drawn the way the editor's 3D view draws it (textures, sky, fog, the
       rough light preview when it is on), at the image's shape (its width : height). The
       renderer replaces it in M12 with the real approximation (shaders and the rest).
     - **Where:** a **docked panel**, not a floating window or a viewport.
     - **No extras beyond the agreed list:** no "camera from the 3D view", no "look
       through the camera" in the 3D view (both offered, user: neither).
     - **Releases:** two steps. **v0.11.0** camera objects and their options (place, aim
       with rings, roll, lens, near / far, image size, orthographic, aim at a point, name,
       colour, active); **v0.11.1** saved camera presets (Bottega's
       `presets/camera_presets`) and the Camera Preview. Docs updated before starting
       (user).
     - Depth of field stays with the camera effects (item 7); exposure is stored for HDR.
5. **Render, the Source look, with materials** (confirmed; next) — the render window (the
   terminal; options in the Render menu, the size is the camera's, see "Batch 1 decided") that opens on Render, a terminal-style log (+ log file), baking the lights
   (shadows), reflection probes, mirror reflections on flat surfaces, a PNG saved to
   `renders/` (Bottega's once it exists). Only what the camera sees is drawn (frustum,
   back faces, nodraw). **The material system is part of this milestone** (a surface's
   look is its material): GLSL shaders from Bottega's `shaders/`, reflection kind per
   material. The Source look comes from how Source renders, never from filters.
   - **Decided with the user (2026-11-20), after trying the cameras:**
     - **The Camera Preview is a draft render:** the M12 renderer itself at lower
       settings (smaller picture, coarser baked light, fewer bounces...), not a separate
       cheaper imitation, so it can't disagree with the final render. It runs only on
       Update / Cmd+K, so taking a few seconds is fine. This replaces v0.11.1's editor
       look in the preview.
     - **The preview and renders ignore the View menu entirely** (it is for the editor):
       sky, fog, lights / light preview, primitives, props, textured / flat all as the map
       has them, whatever is switched off in the editor. Today's preview follows some of
       these (rough light preview, Show primitives / props, hidden things): fix it **in
       M12**, not before (user: they are only testing the app for now, nothing to be
       misled by yet).
     - **Hidden things are in the preview and the render:** Hide selected / hidden
       visgroups are an editing aid only (as Hammer still compiles hidden visgroups). A
       "leave out of the render" setting could come later if wanted (not asked for).
   - **Split into batches, agreed with the user (2026-11-20).** One release each; each
     batch is discussed in depth before it starts and built only when the user says go,
     then reported:
     1. **v0.12.0 the render pipeline:** render window, terminal log + log file, PNG to
        Bottega `renders/`; the Camera Preview becomes a draft render (same code, Draft
        settings), ignoring the View menu and including hidden things. Lighting is the
        rough light preview's (always on) until batch 2.
     2. **v0.12.1 baked direct light and shadows:** lightmaps on brush faces and terrain
        (point, spot, sun, sky light); primitives and props cast shadows; **primitives
        also receive baked light already** (their own 3D lightmaps; agreed 2026-11-20).
     3. **v0.12.2 bounces:** radiosity ("Bounce #n added RGB(...)"), bounce colour from
        the textures.
     4. **v0.12.3 prop lighting and the light grid (built):** baked per-vertex light for props
        (VRAD's `-StaticPropLighting`), or per prop "like a Source model" (the nearest
        sample of a real 3D grid of ambient cubes + its 2 strongest lights); primitives
        already have their lightmaps from v0.12.1.
     5. **v0.12.4 materials:** `.vmt` material files, variants, the Material panel,
        Source's shaders as GLSL files, cheap chrome (sky reflection), cheap glass, glow,
        detail textures, cutouts, texlights, `$reflectivity`, and the fewer-rays option for
        props (agreed 2026-11-21, see "Batch 5 decided").
     6. **v0.12.4b bump maps:** Source's radiosity normal mapping (4 lightmaps on bumped
        faces), SSBump, bump on props, Phong and rim light on props.
     7. **v0.12.5 decals (built)** (Hammer's `infodecal` / `info_overlay` as one object;
        added by the user 2026-11-21): posters, cracks, stains, puddles on surfaces.
        Agreed 2026-11-22: see "Batch 6 decided with the user".
     8. **v0.12.6 reflection probes (built):** placed by hand, "building cubemaps"; chrome
        (shiny materials reflect the 4 nearest probes, blended, instead of the sky), probe
        quality follows Render > Quality. See "Batch 7 decided with the user".
     9. **v0.12.7 mirrors and glass:** mirror reflections on flat surfaces, and glass that
        bends what is behind it (Source's `Refract`); both draw the scene into a picture
        first. Agreed 2026-11-24: see "Batch 8 decided with the user" (two releases:
        v0.12.7 mirrors, v0.12.7b `Refract` glass).
     Then milestone 6: water (cheap water and water, as Source), clouds and endless
     planes, made with the material system. HDR stays a later refinement. Probe, decal
     and mirror details are settled in their own discussions.
   - **Batch 1 decided with the user (2026-11-20):**
     - **The editor waits while rendering** (it doesn't have to stay usable); only the
       terminal window updates. The render uses the map as it is when Render is clicked.
     - **Where:** a **Render button at the left end of the status bar** and a new
       **Render menu** (Render..., Update Camera Preview); shortcut **Cmd+Shift+K**.
     - **Picture size = the active camera's size**; the render window has no size field
       (change it on the camera). This replaces "image size in the render window" below.
     - **Render options:** quality presets Draft / Normal / High (later also the light
       bake and probe quality), anti-aliasing (drawn larger, scaled down), texture
       filtering (a render option, smooth with mipmaps by default; not the editor's Crisp
       / Smooth switch).
     - **Saved in the Bottega's `renders/`** as `<map>_<camera>_<date-time>.png` with the
       log next to it (`.log`); no Bottega set: it asks for one (as Sky Lab).
     - **The window** is just the terminal showing the process; **Esc stops** a render,
       Close when done. No other buttons.
     - Draws what the map has: textures (nodraw skipped), primitives, props, hidden
       things, the map's sky, distance fog and Sky Lab's height fog.
     - **Built (v0.12.0)**; choices made while building are under "v0.12.0, decided
       without asking".
   - **Batch 2 decided with the user (2026-11-20), v0.12.1 baked direct light and
     shadows.** Goal: as close to Source's VRAD as possible while also lighting
     primitives. The user's research (Source / VRAD write-up) was checked against Valve's
     Source SDK 2013 code (`utils/vrad/lightmap.cpp`, `vrad.cpp`,
     `leaf_ambient_lighting.cpp`, `mathlib/color_conversion.cpp`, stdshaders); the
     formulas are under "VRAD reference" below. Numbered as asked:
     1. **Units: Source's numbers are converted to cm (x2.54)** (Hammer units are
        inches): the 100-unit brightness reference becomes 254 cm, the default lightmap
        scale 16 becomes about 40 cm. Only constants inside the bake; fields and files
        stay in cm, nothing built changes size (user: yes, as long as it doesn't break).
     2. **Default texture scale** will change to Source's real size (see Open questions;
        not part of this batch unless asked).
     3. **Lightmap scale per face** (Face panel, applies to all picked faces), default
        16 Hammer units (about 40 cm), 1 to 128; saved in the brush's `//@` line. The
        lightmap axes follow the face's texture axes, as Hammer's `lightmapVecs`.
     4. **Falloff of a new light: Hammer's default, inverse-square** (light at its
        brightness at 254 cm), cut off only where VRAD's minimum light makes it
        negligible. Slower bakes are fine (user).
     5. **Falloff modes in Properties:** Inverse-square (Hammer) / 50% - 0% distance
        (with hard falloff) / Custom constant - linear - quadratic. Saved as Hammer's
        keys (`_fifty_percent_distance`, `_zero_percent_distance`, `_hardfalloff`,
        `_constant_attn`, `_linear_attn`, `_quadratic_attn`).
     6. **Lights in existing maps are read as Hammer reads them:** today's reach is
        `_zero_percent_distance`, which does nothing without a 50% distance, so old lights
        become inverse-square and need retuning (only test maps exist). The bake log
        notes each light with a 0% but no 50% distance.
     7. **The rough light preview is not changed** (flagged, see Open questions).
     8. **VRAD's quirks followed:** `_light` colour to linear with ^2.2, spot cones
        capped at 90 degrees (log warning), the spot's extra cosine to its axis,
        `_exponent` between the cones.
     9. **Sun spread as in Hammer:** a spread-angle field on the sun light
        (`SunSpreadAngle`, 0 = hard). Sky Lab's soft shadows don't drive it (flagged).
     10. **Sky Lab's Bryce lighting fields:** sun diffuse = a brightness multiplier on the
         sun; shadow strength and sky dome unused (flagged).
     11. **Sky light read from the sky picture:** each of the 162 sky rays that escapes
         takes the map's sky colour in that direction (the baked Sky Lab panorama or the
         sky image). VRAD's method, the sky's colours. How bright: a "sky light (%)"
         field in Environment, default 100 (built so in v0.12.1; see its "decided without
         asking").
     12. **No flat ambient by default:** a "minimum light" option (today's ambient
         everywhere) exists, off. Rooms without sky are dark until bounces (v0.12.2).
     13. **Lightmaps kept in memory only**, one cache per quality, reused while the map
         doesn't change. A disk cache only if bakes prove slow.
     14. **Quality presets:** Draft (also the Camera Preview) like VRAD `-fast`: lightmap
         pixels 2x coarser, a quarter of the sky rays and sun samples, no extra samples;
         Normal like VRAD's defaults (extra samples where neighbours differ); High like
         `-final`. No separate fields.
     15. **Smoothing:** faces less than 45 degrees apart are lit smoothly (VRAD's
         default; a map setting for the angle). Smoothing groups only if ever needed.
     16. **Bilinear lightmap filtering** in renders (Source's soft, slightly blocky look).
     17. **nodraw faces block light** (in Source nodraw faces aren't in the light
         compile, hence Valve's `toolsblocklight`; a deliberate
         difference, so hidden faces never leak).
     18. **Terrain:** one lightmap over the terrain face, like a Source displacement,
         smoothed with the terrain's normals.
     19. **Primitives receive baked light in v0.12.1:** each primitive (a combination:
         one for all its pieces) has a small 3D lightmap around it; each cell is lit at
         the nearest surface point (found with `comboDistance`), with the same light code
         as the brushes; the shader reads it at the hit point.
     20. **Primitive lightmap density:** a lightmap scale per primitive, brush default
         (flagged: thin parts may leak).
     21. **Props cast shadows from their real triangles** (like VRAD `-StaticPropPolys`),
         with a "casts shadows" tick box (Source's `disableshadows`); they stay lit the
         rough way until v0.12.3.
     22. **Primitives and props don't bounce light** (as Source; flagged).
     23. **Linear light:** baked and stored as linear floats, texture x light, then
         sRGB (Source's HDR path without tone mapping); light may exceed the texture.
     24. **Camera exposure** is used now as a plain multiplier (no auto exposure).
     25. **Esc stops the bake** like the rest of the render; the log shows VRAD-style
         steps.
     26. **One release** (v0.12.1). If primitive lightmaps stall while the brush bake
         works, tell the user and ship brushes / terrain first.
     - **Built (v0.12.1, 2026-11-21)** as one release; choices made while building are under
       "v0.12.1, decided without asking" (confirmed by the user, 2026-11-21).
   - **Batch 3 decided with the user (2026-11-21), v0.12.2 bounces (radiosity).** As VRAD
     (see "VRAD reference" below), numbered as asked:
     1. **VRAD's radiosity:** surfaces cut into patches; each patch's direct light is passed
        between patches that see each other (form factors, Jacobi iterations), then blended
        onto the lightmaps. Not a per-luxel ray gather.
     2. **Patch size: VRAD's default**, 4 luxels (about 160 cm at the default lightmap
        scale); Draft twice as coarse; no map setting for now.
     3. **Patches onto luxels as VRAD:** blended smoothly (VRAD's radial blending), so the
        bounce stays soft and doesn't follow the luxel grid.
     4. **All direct light bounces** (sun at full strength, VRAD's `indirect_sun` 1; sky
        light; point and spot lights). The minimum light doesn't.
     5. **Reflectivity = the texture's average colour, linear, capped at 0.99** (VRAD); a
        per-material override (`$reflectivity`) comes with materials.
     6. **A map-wide bounce strength** in Environment, like VRAD's `-reflectivityScale`
        (default 1; saved in `_scal_bake`).
     7. **Terrain bounces and receives** (VRAD makes patches on displacements).
     8. **Primitives receive bounce light now:** each cell of a primitive's 3D lightmap
        gathers what the patches around it give off (VRAD's ambient-cube gather: rays in
        the 162 directions, each taking the hit patch's light times its reflectivity).
     9. **Primitives and props also reflect light onto other things** (user: "we can
        diverge from Source in this case"). They get patches of their own (primitives from
        their surface, props from their triangles) that take part in the bounce like brush
        faces. Their reflectivity: a primitive's texture average or flat colour, a prop's
        model textures' average (decided while building if unclear; flagged in Open
        questions then). Props still aren't lit by the bake themselves until v0.12.3.
     10. **nodraw faces** block light and bounce nothing.
     11. **Bounces:** Normal and High as VRAD (up to 100, stop when a bounce adds less than
         1/255 in every channel); Draft and the Camera Preview stop at 10.
     12. **No visibility data:** every patch pair gets a ray test, pairs too far apart to
         matter are skipped (as VRAD drops tiny transfers). Measure; if a big map bakes too
         slowly, tell the user before adding anything (e.g. a cutoff distance).
     13. **The log as VRAD:** `Bounce #n added RGB(r, g, b)` for each bounce, then the
         patch and transfer counts.
     14. **Glowing textures** (texlights, `lights.rad`) come with materials (v0.12.4).
     15. **One release** (v0.12.2).
     16. The v0.12.1 choices made without asking stand (sky light %, lightmap scale 40,
         at least 4 cells across a primitive, the Camera Preview baking while the editor
         waits).
     - **Built (v0.12.2, 2026-11-21)** as one release; choices made while building are under
       "v0.12.2, decided without asking". The user also asked for renders of the busy test
       maps: `tests/bench/render.script`.
   - **Batch 4 decided with the user (2026-11-21), v0.12.3 prop lighting.** Numbered as
     asked:
     1. **Props are baked per vertex** (VRAD's `-StaticPropLighting`): direct light with
        shadows (their own too) at every vertex. Not per-texel prop lightmaps (models would
        need a second UV set).
     2. **A per-prop "lighting" choice in Properties:** "baked per vertex" (default) or "like
        a Source model" (ambient cube + the 2 strongest lights, Half-Lambert, no shadows on
        itself).
     3. **Bounce light on props:** each vertex gathers from the patches around it (as the
        primitives' cells do).
     4. **A real light grid, now** (user, after a first reading of "keep it for later" was
        wrong: the user wants the grid built). Reflections don't need it (Source's come from
        env_cubemap probes, v0.12.5; mirrors redraw the lit scene), but a future tool to walk
        around these maps might, and the code will be there.
        - **4a. Layout:** a regular grid as Half-Life 2 (one sample every 4 x 4 x 8 feet =
          48 x 48 x 96 Hammer units, about 122 x 122 x 244 cm) over the map's bounds;
          samples inside solid brushes skipped. "For now": Source's later per-leaf random
          samples need BSP leaves, which Scalpellino doesn't have.
        - **4b. A "like a Source model" prop reads the nearest sample** to its lighting
          origin, no blending (as Source). "For now".
        - **4c. Memory only**, like the lightmaps (a walk-around tool would probably rebake
          on its own; the code exists).
        - **4d. View menu toggle** (off by default): each sample drawn as a small cube
          coloured by its 6 directions in the 3D view, after a render or a Camera Preview
          bake. Static (nothing moves).
     5. **Where a prop's light is measured:** its bounding box centre, moved out of brushes
        if inside (as Source). **Maybe:** Source's `lightingorigin` (another point) later.
     6. **The ambient cube holds what VRAD's does:** light reflected off surfaces plus sky
        light (162 rays), no direct light from lights; the 2 strongest lights are added when
        drawing, the others folded into the cube (as Source).
     7. **Vertex samples** move a little along the vertex normal (as VRAD); fully buried
        vertices go dark (authentic).
     8. **Props that don't cast shadows are still lit** (their shadows on themselves count;
        only their shadows on other things are off).
     9. **Full quality** for props, however heavy (measure in the busy-map renders).
     10. **Shading as the brushes:** texture (linear) x the prop's baked light x exposure,
         back to sRGB; the editor and its rough preview unchanged.
     11. **Primitives don't get the "like a Source model" option** (their 3D lightmaps do
         better).
     12. **Camera Preview** bakes props too, at Draft (a quarter of the rays).
     13. **One release** (v0.12.3).
     - **Built (v0.12.3, 2026-11-21)**; choices made while building are under "v0.12.3,
       decided without asking".
   - **Batch 7 decided with the user (2026-11-22), v0.12.6 reflection probes.** Checked
     against VBSP's `cubemap.cpp` (SDK 2013): the default cubemap is the skybox at 32 a side
     (so "no probe = the sky" is Source's own behaviour); a face takes the probe nearest its
     centre, preferring probes in front of it, no visibility test; `cubemapsize` 0 = 32, else
     2^(n-1). Numbered as asked:
     1. **Saved as Hammer's `env_cubemap`** point entity (`origin`, `cubemapsize`; unknown
        keys kept), so Hammer / TrenchBroom recognise it. In the UI it is a "reflection probe".
     2. **Probe tool on Shift+E** (World and Tools menus): click in a view, Return creates,
        Esc cancels, like lights. A 3D click on a floor puts it **170 cm** above it (the
        user's height; Source's eye height is 64 units = 163 cm); on a wall or ceiling 81 cm
        (32 units) out from it.
     3. **Editor look:** a plain marker ball, plus a View toggle (off by default) showing each
        probe as a mirror ball of its last built picture (static, like the light grid view,
        after a render or Camera Preview Update).
     4. **Which probe: blended (a deliberate difference from Source, which takes one probe
        per face / prop).** Each shaded point blends its nearest 2-4 probes (Source 2-like),
        so there are no jumps between faces and one big terrain doesn't hang on a single
        probe. **Details (question 17, agreed):** every pixel blends its 4 nearest probes,
        weighed by 1 / distance^2, probes behind the surface weighed down (keeps Source's
        preference for probes in front of a face). All probes in one texture so any pixel
        reaches any probe. Where probes see different things a reflection can show both
        faintly (accepted).
     5. **Hammer's `sides` override: later** (parked, like the decals' face list).
        **Question 22 (agreed):** a View menu toggle, off by default: while on, selecting a
        probe colours the surfaces that use it in the 3D view (strong where it counts most,
        fading where other probes take over). Only shiny surfaces (`$envmap env_cubemap`)
        are coloured (my recommendation; the user didn't pick, can change). Drawn only when
        the selection changes.
     6. **Size per probe as Hammer's `cubemapsize`** (default 32 a side), scaled by the
        render's Quality: Draft half, Normal as set, High double (at most 512). The Camera
        Preview builds at Draft.
     7. **A probe sees the full render from its point:** lit brushes, terrain, primitives,
        props, decals, see-through faces, sky and fog (fog measured from the probe).
     8. **Reflections in reflections:** two passes at Normal and High (shiny things inside a
        probe reflect the first pass's probes), one pass at Draft (they reflect the sky).
        Source's `buildcubemaps` passes aren't in public code; Valve's advice is to build
        twice.
     9. **Linear float probes** (Source's HDR path, 16-bit float), captured before exposure:
        a lamp seen in a reflection stays brighter than white; the camera's exposure applies
        once.
     10. **Seamless cube filtering** (no seams at the cube's edges). **A difference from
         Source** (DirectX 9 filters each cube face alone, so at 32 a side the edges can
         show): say so in ARCHITECTURE and the release notes. No extra blur; softness comes
         from the small size, as Source.
     11. **`$envmap env_cubemap` = the probes** (the sky when the map has none, as Source);
         **any other value** (e.g. `$envmap sky`) **= only the map's sky** (cheap chrome). No
         named sky pictures as values.
     12. **No box (parallax) correction**, as Source 2013; an optional box per probe noted
         as "maybe later" (Source 2 / mods). Mirrors (v0.12.7) handle flat floors.
     13. **Memory only**, rebuilt when the bake, materials, props or probes change (like the
         lightmaps); nothing saved to the Bottega.
     14. **Render log:** a "building cubemaps" step, one line per probe (number, position,
         size, time), the total; warnings for a probe inside a solid brush and for shiny
         surfaces in a map without probes.
     15. **Editing like lights:** click to select, drag in 2D, Properties (position, size),
         Delete, Cmd+D, the 3D rectangle select; no visgroups, hiding or Replicate.
     16. **One release** (v0.12.6); mirrors and glass stay in v0.12.7.
     - **Also answered the same evening:** (18) the "decided without asking" lists stay as
       they are, neither confirmed nor rejected; (19) the default texture scale change
       stays "later"; (20) the old v0.3.1 release is left as it is (old releases aren't
       used; the note about it was removed from PLAN.md); (21) the rough light preview
       keeps its old fade for now (maybe changed in the far future).
   - **Batch 8 decided with the user (2026-11-24), v0.12.7 mirrors and glass.** Checked in
     Valve's SDK 2013 (scratch folder, not kept): `func_reflective_glass` + the
     `LightmappedReflective` shader draw the scene again from a mirrored camera into
     `_rt_WaterReflection` (1024 x 1024, clip plane at the glass) and what is behind the glass
     into `_rt_WaterRefraction`, mixed by Fresnel ($reflecttint, $reflectamount, $refracttint,
     $refractamount, $normalmap, $envmapmask, $fresnelpower 5, $min/$maxreflectivity); only
     the first reflective plane in view gets a reflection (`IsReflectiveGlassInView`).
     `Refract` bends a copy of the picture drawn so far by its normal map ($refractamount,
     $refracttint, $refracttinttexture, $bluramount 0-2, $envmap...). The user said yes to
     all 11 recommendations:
     1. **The material makes the mirror:** a `.vmt` with `LightmappedReflective` on any brush
        face (no brush entity, unlike Hammer's `func_reflective_glass`).
     2. **Several mirrors per picture, up to a limit (8), nearest and biggest first;** the rest
        reflect the probes, and the log says which (Source: one plane per view).
     3. **A mirror seen inside a mirror shows the probe reflection** (no deeper level).
     4. **A mirror's picture is the render's own size, halved at Draft** (Source: 1024 x 1024
        stretched; a difference, noted in the docs).
     5. **A mirror shows everything a render does:** lit map, props, primitives, decals, sky,
        fog; shiny things in it reflect the probes.
     6. **Only flat brush faces become real mirrors;** on terrain, props and primitives a
        mirror material reflects the probes (water gets real mirrors in milestone 6).
     7. **Both kinds of bending glass, as Source:** `Refract` bends a copy of the picture so
        far (cheap; can't bend what is off-screen); `LightmappedReflective` draws what is
        behind the glass into its own picture and mixes it with the reflection.
     8. **Mirrors and bending glass let light through in the bake** (as cheap glass; VRAD lets
        light through glass brush entities and see-through materials).
     9. **The Camera Preview shows mirrors and bending glass**, at Draft sharpness.
     10. **Three starter materials in a new Bottega** (a mirror, a polished stone floor, a
         bending glass pane). The user: fine, but they **may be removed eventually**.
     11. **Two releases:** v0.12.7 mirrors (with `LightmappedReflective`'s see-through), then
         v0.12.7b `Refract` glass.
     Unchanged: the editor's own views show these materials as their base texture; water
     (milestone 6) reuses the mirror drawing.
   - **Batch 6 decided with the user (2026-11-22), v0.12.5 decals.** Always called
     **decal** in the UI and docs (never "sticker").
     1. **One object** (for now): a decal with info_overlay's features (free size, rotation,
        projected onto faces); placing one starts at infodecal's size (the picture's size x
        `$decalscale`), so the simple case is one click.
     2. **Decal tool** (Shift+D, also in the Tools menu): click a surface in the 3D view, a
        preview appears, **Return** commits, **Esc** cancels. Uses the current texture.
     3. **Editing:** handles in the 3D view (corners size it, a ring rotates it, dragging
        slides it along the surface), typed fields in Properties and a "Decal..." dialog for
        exact values. No mouse wheel.
     4. **Surfaces:** every face within reach of its box, projected along its facing (wraps
        over edges), as infodecal (for now; a face list to add / remove faces may come later).
     5. **Attached** to the brush it was placed on: moves, rotates and copies with it.
     6. **On** brushes and terrain now; math primitives when they get materials; not props.
     7. **Blending:** normal (alpha, cutout, see-through) and Source's **DecalModulate**
        (darkens / lightens what is under it), as a new shader file.
     8. **Full materials:** a decal's own bump map over the face's 4 lightmaps when there,
        `$envmap` (wet puddles), as Source.
     9. **Editor:** the 3D view shows the base picture with its alpha, unlit and flat (as
        Hammer); renders and the Camera Preview shade them fully; 2D views show an outline.
     10. **Order when they overlap:** placement order (Bring forward / Send back in the menu
        and Properties) **and** an order number you can type for precision (both edit the
        same number).
     11. **The bake ignores decals** (as Source): they don't block or tint light, and adding
        one doesn't need a new bake.
     12. **Selecting:** like props (select, delete, rectangle-select in the 3D view), with
        their own entry in the selection filters and visgroups.
   - **Batch 5 decided with the user (2026-11-21), v0.12.4 materials and v0.12.4b bump
     maps.** The user agreed with the recommendations ("it all seems to be good"), with
     changes; numbered as asked:
     1. **`.vmt` syntax with Source's key names** (`LightmappedGeneric { "$basetexture"
        "..." }`), so Source materials read almost as they are.
     2. **Every texture is a material already; a `.vmt` next to it adds settings, and
        variants make more** (user: a "wet" copy of a tileset). As Source, several `.vmt`
        can use one texture. The Material panel's **"Make a variant..."** copies the
        current material into a new `.vmt` next to it under a typed name (e.g. `..._wet`),
        same texture; it shows in the texture browser as its own entry (with a small mark)
        and goes on faces like a texture. Faces store the name (texture or variant), so maps
        don't change. **A variant starts as a plain copy** (the user chose this over
        presets, 2026-11-21): identical until edited in the Material panel.
     3. **Shaders:** Source's own (`LightmappedGeneric`, `VertexLitGeneric`, `UnlitGeneric`)
        ship with the app as GLSL files with the agreed header; a `.vmt` names its shader;
        the user's shaders in Bottega `shaders/` get the same inputs (texture, baked light,
        normal, view direction, reflection).
     4. **A Material panel** in the Texture tool (fields for every setting, for the picked
        face's material) that writes the `.vmt`; the files stay editable as text.
     5. **The editor shows the base texture** (no bump, shine or glow); materials show in
        renders and the Camera Preview.
     6. **Bump maps on brushes and terrain** (radiosity normal mapping, 4 lightmaps on
        bumped faces) — in **v0.12.4b**.
     7. **Bump on props** (both lighting modes; per-vertex props store 4 values per vertex)
        in v0.12.4b; **primitives later**.
     8. **SSBump** in v0.12.4b.
     9. **Cheap chrome** (`$envmap` reflecting the sky picture, with mask, tint and Fresnel)
        in v0.12.4; **chrome** (the nearest probe) with the probes (v0.12.6). The user's
        idea: cheap and full versions, as Source's cheap water and water.
     10. **Glow** (`$selfillum`, the texture's alpha marks what glows).
     11. **Texlights:** a material key (colour + brightness) makes a surface light the map
         in the bake, as VRAD's surface lights (direct light with shadows, and it bounces).
     12. **Detail textures:** the "mod2x" blend (others when needed).
     13. **Alpha cutouts on brush textures** (`$alphatest`) cast cut-out shadows in the
         bake (as VRAD's -TextureShadows; Source's default for brushes is solid).
     14. **Cheap glass** (`$translucent`, blended, with a sky reflection, no bending; doesn't
         block light, as VRAD) in v0.12.4; **glass** (`Refract`) with mirrors (v0.12.7).
     15. **Phong and rim light on props** (`$phong`, `$rimlight`), from the 2 strongest
         lights and the ambient cube (per-vertex props store their 2 lights too) — in
         v0.12.4b. Not on brushes (Source's world shader has none).
     16. **`$reflectivity`** overrides how much a material bounces.
     17. **Fewer rays for props: in the Render menu**, next to Quality: "Prop light: full /
         quick (a quarter of the rays)", default full, for the whole render.
     18. **Two releases:** v0.12.4 (files, variants, panel, glow, detail, cutouts, cheap
         glass, cheap chrome, `$reflectivity`, texlights, the props option) and v0.12.4b
         (bump maps, SSBump, Phong and rim).
     19. **Batch editing (asked by the user for big imports, e.g. 1000 textures), in
         v0.12.4.** Select many textures and the Material panel edits all of them: a
         setting that differs shows as "mixed"; changing a field changes only that field on
         every selected material, the rest stays; one undo for the whole change. Each
         texture keeps its own picture (and later its own bump map).
     20. **Parent materials (the user wants them now, against my "later"):** a material
         can include a shared parent (Source's `patch` shader: `include` the parent `.vmt`,
         `replace` / `insert` what differs, e.g. `$basetexture`), so e.g. all bricks point
         to one `brick_base` and changing it changes all of them. The Material panel shows
         the parent and which settings are the material's own. Batch editing can set the
         parent of all selected. Each child is still a small `.vmt` of a few lines (that is
         how Source ties a texture to its material); the shared settings live once in the
         parent. Details settled while building.
     21. **Selecting in the texture browser:** Shift-click a range, Cmd-click adds /
         removes one; also in the menus, and **written in the browser window** (a hint
         line) as well as in Help → Controls and the README.
     22. **Finding textures fast:** filter by name or folder, then **"Select all shown"**;
         and **"Select the textures of the selected faces"** (pick in the map).
     23. **Helper maps found by name:** `<name>_normal`, `_ssbump`, `_mask` (and similar)
         hook onto `<name>` on import and are hidden from the browser (a toggle shows
         them); they can also be linked by hand. Masks in v0.12.4, bump maps in v0.12.4b.
     24. **No batch variants:** "Make a variant..." works on one material at a time, so
         hundreds of unwanted files can't be made by accident (the user's choice).
     25. **Where `.vmt` files live: next to their texture, inside `textures/`** (no
         separate `materials/` folder; agreed 2026-11-21). As Source (its `materials/`
         holds `.vmt` and texture side by side): they move together, model folders stay
         self-contained, and a material's name is its texture's path, so maps don't
         change. A parent lives in the folder of the textures it serves (a parent shared
         across folders in `textures/` itself). Mazzuola and later texture tools skip
         `.vmt` files when listing pictures.
     - **Built (v0.12.4, 2026-11-21)** as items 1-5, 9-14, 16, 17, 19-25 say; choices made
       while building are under "v0.12.4, decided without asking", open points under "v0.12.4
       parked". v0.12.4b (items 6-8, 15, bump maps) is discussed with the user first.
     - **Built (v0.12.4b, 2026-11-21)** as items 6-8 and 15 and the 12 v0.12.4b answers say
       (item 9 waits); choices made while building are under "v0.12.4b, decided without
       asking", open points under "v0.12.4b parked".
     - **Other Source shaders:** `UnlitGeneric` in v0.12.4; `Refract` with mirrors;
       blending several textures is covered by the terrain's painted layers (brushes
       later if missed); character, particle and moving-screen shaders are left out.
     - **Also agreed:** sun and sky light count a ray that hits nothing as sky (there are
       no sky brushes); the bake runs on the processor with all threads, in the core
       (testable without a graphics card), with ray tests against brushes, terrain,
       primitives (`rayHitPrims` / `comboIntervals`) and props (`rayHitModel`, needs an
       acceleration structure); the editor stays as it is.
   - **VRAD reference (from the SDK 2013 code, for building batches 2 to 4):**
     - Colour: `_light "r g b brightness"`: each channel `(c/255)^2.2 * 255`, times
       brightness / 255.
     - Classic falloff `I / (c + l*d + q*d^2)`; all zero means c = 1; intensity is
       multiplied by `c + 100 l + 10000 q` (full brightness at 100 units).
     - 50% / 0%: a monotonic inverse quadratic through 1 at 0, 2 at d50 and 256 at d0
       (`SolveInverseQuadraticMonotonic`), rescaled so it is exactly 2 at d50 (half
       light). d0 < d50: warning, d0 = 2 d50. `_hardfalloff`: smoothstep to 0 from
       `0.75 d0 + 0.25 d50` to d0. Otherwise, if the quadratic would turn brighter,
       capped at that distance and faded to 0 by 10x it.
     - Spot: `_inner_cone` default 10, `_cone` at least the inner; both capped at 90;
       180 / 180 = point light. No light outside the outer cone; falloff also times the
       cosine to the axis; between the cones `t = (dot - cosOuter) / (cosInner -
       cosOuter)`, then `t^_exponent` (when not 0 or 1).
     - Sun: `N.L` times the share of sample rays that reach the sky; with a spread,
       rays jittered within `sin(SunSpreadAngle)`.
     - Sky ambient: 162 directions (`NUMVERTEXNORMALS`), weighted by cosine and divided
       by the summed cosine, so open sky gives the full `_ambient`; `_ambient` missing =
       half the sun's intensity. Draft: a quarter of the rays.
     - Smoothing: faces without smoothing groups are smoothed when under 45 degrees.
     - Patches (batch 3): a binary split in lightmap-pixel units, `maxchop = minchop = 4`
       (about 64 Hammer units at scale 16); reflectivity clamped to 0.99; bounce until 100
       or until a bounce adds less than 1 in every channel, logged as `Bounce #n added
       RGB(r, g, b)`; patch-to-patch form factor, the exact polygon one when patches are
       close ("5 times rule"); sky patches receive nothing.
     - Ambient cubes (batch 4): 162 rays per sample; a ray hitting a surface takes its
       lighting times its reflectivity, one reaching the sky takes the sky ambient;
       projected onto 6 directions; point / spot / sun light is left out (models get it at
       runtime: the 2 strongest lights, Half-Lambert `(0.5 N.L + 0.5)^2`). Read with
       `C(n) = nx^2 A[x+/-] + ny^2 A[y+/-] + nz^2 A[z+/-]`.
     - Stored lightmaps: ColorRGBExp32, decoded `c * 2^e / 255` (we keep floats).
     - Bump-mapped faces (batch 5, leave room now): 3 more lightmaps along the basis
       `(sqrt(2/3), 0, 1/sqrt3)`, `(-1/sqrt6, 1/sqrt2, 1/sqrt3)`, `(-1/sqrt6, -1/sqrt2,
       1/sqrt3)`; SDK 2013 blends them with squared, saturated dots divided by their sum.
     - Static props: per-vertex light baked by `-StaticPropLighting`; SDK 2013's
       multiplayer branch also has per-texel prop lightmaps (a precedent for the
       primitives' lightmaps).
6. **Water, cloud and endless planes** (confirmed) — materials made with the system above.
   Milestone 13 in ARCHITECTURE's table (the batch list calls it "milestone 6").
   - **Milestone 13 decided with the user (2026-11-24).** Checked in Valve's SDK 2013 first
     (the `Water` shader and the engine's water view code): a water surface is the top face
     of a brush painted with a Water material (the other faces nodraw); drawn like our
     mirrors (a reflection from the mirrored camera and a picture of what is under it,
     mixed by Fresnel and rippled by a normal map); murky with depth (`$fogcolor`,
     `$fogstart`, `$fogend`); reflects only the map and the sky unless `$reflectentities`;
     cheap water reflects the probes (`$forcecheap`, or fading in with distance:
     `$cheapwaterstartdistance` / `$cheapwaterenddistance`); one water height per picture.
     Endless planes are Bryce's, not Source's. The user's answers (my recommendation where
     they said nothing):
     1. **Water on brushes, as Source:** the top face of a brush painted with a water
        material (pools, rivers, lakes inside the map); Source water materials just work;
        reuses the mirror drawing.
     2. **Endless planes are one new object type** carrying any material (water, ground,
        clouds), a flat layer at a chosen height running to the horizon, saved as our own
        entity; three quick menu items ("Endless water / ground / cloud plane") make one with
        a fitting starter material.
     3. **Light on endless planes: sun and sky only, everywhere, as Bryce** (the user chose
        this over lightmapping them near the map): no shadows fall on a plane.
     4. **What water reflects, as Source:** the map's brushes and the sky; props and
        primitives only with `$reflectentities 1` (the starter water has it on).
     5. **Murky water, as Source:** what is seen through the surface fades into `$fogcolor`
        between `$fogstart` and `$fogend`, by how far the view travels under the water.
     6. **A camera under water: later (parked, written down under Open questions).** For now a
        camera under water sees the surface from below without Source's underwater fog or
        `$bottommaterial`.
     7. **Cheap water, all of Source's:** `$forcecheap` (probes only) and the distance fade
        from full to cheap water.
     8. **Water shares the mirror budget:** up to 8 planes per picture, mirrors and water
        together, the ones covering most of the picture first; the rest become cheap water.
     9. **Waves: one still normal map** with Source's scale setting (`$bumptransform`); new
        built-in water ripples (made like the glass ones) when a material names none. No
        time setting.
     10. **Cloud planes: a Clouds shader on an endless plane** (see-through cloud shapes made
         from noise; cover, size, softness, colour; lit by the sun from above, darker
         underneath). The user: **Sky Lab's clouds and cloud planes are separate things**
         (a cloud plane doesn't read or change Sky Lab's settings; it only looks alike).
     11. **Cloud shadows in the bake:** the sun is dimmed by how thick the cloud plane is
         above each point.
     12. **Light through the planes in the bake:** water lets light through, a ground plane
         blocks it, clouds dim the sun (11).
     13. **In the editor:** side views draw a line across the view at the plane's height; the
         top view draws nothing (select it in the 3D view or a list); the 3D view a large
         square of its tool picture around the map, fading out. Select by clicking its line
         or its surface; height in Properties or by dragging the line in a side view.
     14. **Starter materials in a new Bottega:** water (clear blue-green, reflects
         everything), murky_water (brown, with fog), ground (a lit grass or earth texture),
         clouds. They may be removed later.
     15. **One release** (v0.13.0), not three.
7. **Camera effects — dropped (the user, 2026-11-27):** "we don't need camera effects"
   (dithering, palette, bloom and similar). Not to be built or suggested.
8. **Export — dropped for now (the user, 2026-11-27):** no `.glb` export; "we might change
   this in the far future". Godot not a goal.
9. **Editing batch (milestone 14, agreed 2026-11-30)** — the parked editing extras that
   matter in daily work (see Current status); discussed with the user first.
- **Later / maybe:** a ray-tracing renderer (Bryce look; real reflections and bending
  glass), `.wad` textures, Lua generators, texture tags.

## Bottega (shared folder) — basics built in v0.9.4 (folder setting, Rescan, marker, textures and skies)

User's idea (2026-11-18): one folder that Mazzuola, Scalpellino and later texture tools
read and write. Agreed so far:
- Layout: `textures/` (the library), `models/` (one folder per model), `maps/`,
  `palettes/`, `skies/`, `shaders/`, `renders/`, `presets/` (camera presets in
  `presets/camera_presets`). **No `heightmaps/`** (user: a mistake).
- `palettes/`: format decided when Mazzuola gets there.
- `renders/`: the renders Scalpellino makes (M11).
- `shaders/`: a **drop-in folder**: any shader file put there becomes available, so a
  future tool that makes shaders, or one that reuses them, just reads and writes it.
  (User, 2026-11-18: the point is easy import, so this is not only "shared look
  shaders".) Scalpellino's own internal shaders (primitive drawing, fog, light preview)
  stay inside the app. **Open:** the shader file format, see below.
- **Decided with the user (2026-11-18):**
  - Bottega is a normal folder anywhere; each tool asks once, in its settings, where it
    is; an empty folder is offered the sub-folders.
  - Maps store paths relative to the Bottega root (`textures/walls/Brick_Red`,
    `models/tree`), so moving Bottega doesn't break maps. **Only for what lives in the
    Bottega** (user, 2026-11-19): the built-in (shipped, dev) textures keep plain names
    like `Bricks_24`, and so do the user's extra folders.
  - A model folder keeps its own textures (self-contained) and may also use the shared
    `textures/` library.
  - **No automatic or constant rescanning** (not even on window focus): a **Rescan**
    command, as a menu entry, a button and a shortcut. Idle stays free.
  - A small marker file at the root with a format version.
  - The user's existing texture and sky folders keep working as extra folders beside
    Bottega.
- **Built in v0.9.4 (core in `src/core/bottega.*`, tests in `tests/test_core.cpp` and
  `tests/ui/v094_bottega.script`):** File > Bottega folder... (typed path, Browse, status
  line, make the sub-folders; the path is kept in the user's settings, `bottega.txt`);
  marker file `bottega.txt` holding `bottega 1` (user: fine); a folder with files but no
  marker can be made a Bottega, files kept (user: yes); File > Rescan Bottega, **Cmd+R**
  (user: fine) and the Textures panel's Rescan do one full re-read (textures, skies;
  models, shaders and presets join when they are built); search order Bottega, extra
  folders, built-ins, first match wins; Bottega skies are named by path too (decided
  without asking, same rule as textures). A name that can't be found stays in the map.
  Folders for models, shaders, palettes, renders and presets are made but nothing reads
  them yet. Cmd+R itself is not scripted (scripts call the same `rescan` function).
- **Shader format, agreed with the user (2026-11-18):** GLSL files, one per shader, with a
  few comment lines at the top giving its name, its kind and its settings, so a tool can
  list a shader and show its settings without running it. Fits the Source renderer (see
  "Direction"). Priority (user): material shaders, water and clouds matter far more than
  the camera effects.
- **Direction, from the user (2026-11-18), corrects earlier assumptions:**
  - **The goal is exporting cool pictures** (renders), not game levels. The user will
    probably never open the `.glb` in another editor; export is not important now. A tool
    to walk through a map would be a separate tool in the far future.
  - **Shaders work when the render is made and show in the final image.** Nothing moves or
    animates in Scalpellino's editor; no "Animate" toggle. (Earlier docs treated shaders
    as live viewport effects; that was a misunderstanding.)
  - **Material shaders, water, clouds and the like matter far more than the Camera
    Preview effects.** Material shaders apply wherever a texture can go: brush faces,
    primitives, props and the endless water / cloud planes.
  - **How Scalpellino is used (user, 2026-11-18):** the user builds a small 3D scene and
    renders it to an image from where the **camera** is. The camera is a real **object in
    the map**, placed and aimed like a spot light. The **small preview** shows the
    camera's view and exists **only if the map has a camera**. (This is the "Camera
    Preview".)
  - **What Render does (user):** a terminal-style window shows the work as it goes
    ("baking lights... 1 ... 2 ... 10", then the next job, and so on); it takes as long as
    it needs; the result is a still image saved to `renders/`. The **light baking
    (shadows) is part of the render**, not a separate step. The look is Source /
    Half-Life (Hammer era); Bryce is where the tools (primitives, replicate, sky lab,
    water and cloud planes) come from.
  - **Camera object vs bookmarks (user):** the camera is an object in the map, nothing
    to do with the camera bookmarks (editor-only saved views of the 3D view for moving
    around); both stay.
  - **Camera Preview (user):** an approximation of the final picture, in between a full
    render and the normal editor view. It updates **only when asked** (a keybind or a
    button), never live, and shows only while the map has a camera. **It approximates the
    heavy stuff too, shaders included** (user, 2026-11-18). Exactly what is approximated
    (lights, reflections, water) is settled with the reflections discussion. The normal
    editor view shows materials as a simple placeholder (colour or texture from the
    shader's header) (decided without asking, confirm).
  - **Docs still to rewrite to match:** ARCHITECTURE §9 and the roadmap rows for M11 and
    M12 (they describe a viewport mode and a "low-res look"). Not done yet.
  - **Camera settings (user):** the camera has many options, with presets: field of view
    and, among others, the image size. The user decides the image size on the camera.
    (Earlier also in the render window; **replaced 2026-11-20: the render always uses the
    camera's size**, see Roadmap item 5, "Batch 1 decided".)
  - **One active camera (user):** a map can hold several cameras, but only one is
    **active**; the Camera Preview and Render use only that one. Making another camera
    active deactivates the old one.
  - **Reflections (user, 2026-11-18):** the user wants several levels of reflection,
    chosen per material and by the render options: environment only (sky), baked
    reflections of the surroundings, and mirror reflections on flat surfaces
    (water, floors; scene included). Real reflections and bending glass on any shape
    (the Bryce look) need a ray tracer. **Correction (user, 2026-11-21):** the user never
    called the sky-only level "the Y2K chrome look" (an earlier note added that). Chrome
    waits for the reflection probes; reflecting only the sky is a cheaper variant
    ("cheap chrome", like Source's cheap water next to its real water).
  - **No filters (user, firm):** the Source look must come from **how Source renders**
    (baked lightmaps, baked probes, real textures, fog), **never from filters or
    post-effects laid over the picture to imitate it**. Camera effects (dither, palette,
    bloom) are optional extras and not the look.
  - **One renderer (user):** the **Source-style renderer** (fast, on the graphics card,
    baked lighting) is the important one and comes first. The user loves the Source look
    and does not want it made with a ray tracer. A **ray-tracing renderer** (Bryce look)
    is only a **maybe-future expansion, not pressing**; the Source renderer may well be
    enough.
  - **Baked reflections (user, remembered from Hammer / Source 2):** shiny surfaces can
    reflect a baked picture of their surroundings, like Hammer's `env_cubemap` and Source
    2's reflection probes. Reflection **probes are placed by hand** (user: no automatic
    placement in rooms). During Render a "building cubemaps" step captures the views from
    each probe; with no probe a shiny surface reflects the sky. Probe quality is a preset
    (draft / normal / high) in the render options (user: yes). Mirror reflections on flat
    surfaces are drawn live in the render. Level of detail beyond this is open.
  - **Shaders:** GLSL files (agreed earlier) fit the Source renderer. They are
    **drop-in files in Bottega's `shaders/`**, run at render time and in the Camera
    Preview, and are not live in the editor. A material can choose its reflection kind.
    Glass that bends the view (refraction) is only approximate in a Source-style
    renderer; to discuss when materials are planned.
  - **Source features to include (user, 2026-11-18; reference: the Valve Developer
    Community page "Source Engine Features", a feature list, not a method):**
    1. radiosity lightmaps with several bounces (the render log's "baking lights 1..10");
    2. a baked light grid so primitives and props pick up the baked light (they are not
       flat faces, so they can't carry lightmaps; Source does the same for its models);
    3. reflection probes (cubemaps); 4. water with reflection, refraction and Fresnel;
    5. materials with specular, emissive, detail textures and multi-texture blending;
    6. alpha cutouts (foliage, fences); 7. fog; 8. HDR lighting (a later refinement);
    9. **rim lighting** (the user added it); 10. bloom and colour correction only as
    optional extras. Skipped: dynamic shadows, particles, motion blur, wrinkle maps (nothing
    moves in Scalpellino) and physical material properties (gameplay).
  - **Camera options (user, 2026-11-18: all of it):** aimed like a spot light (rings and
    typed values), everything typeable.
    - *Lens and framing:* field of view as degrees or lens length in mm (they convert);
      lens presets (ultra-wide 14, wide 24, normal 50, portrait 85, telephoto 135 mm);
      **roll** (a third ring); **near and far distance** (near cuts away what is closer,
      to look into a room through its wall).
    - *Image:* size presets (1280x720, 1920x1080, 3840x2160, square, portrait 4:5, 3:2,
      4:3) plus any typed width x height, set on the camera and in the render window; a
      **frame guide** showing the picture edges in the Camera Preview.
    - *Placing:* **aim at a point** (typed or clicked); name, marker colour, active
      checkbox (activating one deactivates the others); drawn in the views as a little
      pyramid with its field of view.
    - *Extras:* **orthographic mode** (no perspective; isometric-style pictures);
      **depth of field** (focus distance and blur, a camera effect, so with the optional
      ones, later); **exposure** for when HDR arrives.
    - *Presets:* the user can **save their own presets** (for example a favourite lens
      plus size). They live in Bottega, in **`presets/camera_presets`** (user), so other
      tools share them.
  - **Probe details:** agreed 2026-11-22 ("Batch 7 decided with the user", Roadmap item
    5). (The order of the renderer part of the roadmap was confirmed
    by the user on 2026-11-20.)

## Milestone 1 plan — Brushes (done)

## Log

The step-by-step log is in [`LOG.md`](LOG.md) (recent) and [`LOG-archive.md`](LOG-archive.md)
(older), newest first.
