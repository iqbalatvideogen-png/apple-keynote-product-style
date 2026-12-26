---
name: apple-keynote-product-style
description: "Directs and renders Apple-keynote-style 3D product launch films in code: a studio cyclorama, PBR materials (anodised metal, glass, fabric, emissive light rings), a dark-to-light reveal, turntable orbit, three feature callouts with leader lines and a hero lockup, in 16:9 and 9:16. Also turns a software repository into a launch film (read the README, pick three features, write the copy, build the shots). Use when the user asks for a \"product launch video\", \"product reveal\", \"Apple-style ad\", \"keynote style 3D\", \"hero product shot\", \"turntable render\", \"launch trailer for my app/repo/CLI\", \"Product Hunt video\" or \"3D device showcase\"."
---

# Product Launch 3D

A 15-30 s film that makes one product feel inevitable: darkness, a line of light on its edge, the full form, three reasons to care, the name. Everything is code (Three.js PBR + Canvas2D type), deterministic, and native in both aspects. `templates/scene.html` renders a 16 s sample of a fictional speaker, "Lumen One".

## When to use

- Hardware or physical product reveals (real CAD/GLB model or a stylised stand-in).
- Software launches that need a tangible hero object (a device showing the app, an abstract "token" object, a 3D logo).
- Repo, CLI or SaaS launch films built from a README.

## When not to use

- Screen-recording tutorials and UI walkthroughs: use `claude-code-mastery-playbook` or `kinetic-typography-style` for type-led promos.
- Explaining how the product works inside: use `branch-education-cutaway-style` or `bytebytego-system-design-style`.
- Data-heavy comparisons with competitors: use `visual-capitalist-data-style` (and check claims with `source-verification`).
- AI-generated product footage: use `ai-video-model-prompting`.

## Inputs

Ask once, batched:

| Input | Default |
|---|---|
| Product name, one-line promise, audience | required |
| Model: GLB/GLTF file, CAD export, or stylised primitive stand-in | stand-in built from lathe/extrude shapes |
| Three features (or the repo/README to pick them from) | the skill picks, user approves |
| Brand colours, font, logo usage rules | neutral graphite + one accent |
| Claims that need proof (numbers, "fastest") | none on screen without a source |
| Aspect, length, CTA | 16:9 + 9:16, 16-20 s, name + URL |

## Workflow

1. **Feature pick.** For a repo: read README, docs index, changelog and examples. List candidate features with the user benefit each delivers. Pick three that are (a) visible, (b) different from each other, (c) true today. Write each as a title (<= 4 words) and a body (<= 6 words). See `references/repo-to-launch.md`. **Gate: features + copy approval.**
2. **Hero object.** Import the model or build a stand-in. Check scale (real-world metres), pivot at the base centre, normals and UVs. Assign materials from the PBR table.
3. **Choreography.** Fill the beat sheet (below) with camera keys per aspect. Put feature anchors in product-local coordinates so callouts follow the turntable.
4. **Sample.** Adapt `templates/scene.html` (`PRODUCT`, `FEATURES`, `CAMK`, materials). Render both aspects. **Gate: style + sample approval.**
5. **Polish.** Light tuning per shot, bloom on emissives, sound spotting from `__scene.events`.
6. Render with `deterministic-canvas-engine`, mix with `sound-design-mix`, QA with `video-quality-review`, publish kit with `youtube-publishing-kit`.

## Style bible

**Beat sheet (16 s; scale proportionally).**

| Time | Beat | Light | Camera |
|---|---|---|---|
| 0-3 | Silhouette reveal | cool rim left fades up 0.4-1.6 s, warm rim right 1.3-2.4 s, key off; emissive wakes at 2.2 s with a 0.25 s flicker | static, slight push |
| 3-7 | Form | key spot expo-in over 1.6 s | 3/4 orbit up to 25 deg elevation |
| 7-12.5 | Three features, about 1.8 s each | unchanged | move to each anchor; product fills 45-60% of frame |
| 12.5-16 | Hero lockup | emissive shifts to the warm brand accent | pull back; product on one third, type on the other |

**Studio.** Cyclorama: floor curving into the back wall (radius 5 m), graphite `#1A1B1F`, roughness 0.92, receives shadows. Background `#050506`. Vignette to 60% black at corners.

**Lights.** Key spot `#FFF0DE` from front-left-high, penumbra 0.6, soft shadows (2048 map). Rim spots: cool `#9CCBFF` back-left, warm `#FFD6A8` back-right. Environment: `RoomEnvironment` through PMREM for reflections. Tone mapping ACES, exposure 1.0.

**Materials (MeshPhysical/Standard).**

| Surface | Settings |
|---|---|
| Anodised aluminium | color `#C9CCD2`, metalness 1, roughness 0.22 |
| Glass / glossy black | color `#0B0C0F`, roughness 0.06, clearcoat 1, clearcoatRoughness 0.03 |
| Fabric / soft-touch | color `#1E2026`, roughness 0.7, sheen 0.6, sheenColor `#3C4252` |
| Emissive light | emissive brand accent (default `#7CC4FF` -> `#FFB36B`), intensity 3, breathing +-15% at 0.4 Hz |
| Matte plastic | roughness 0.55, metalness 0 |

**Callouts.** Anchor dot 7 px accent + expanding ring; 2 px leader drawn with expoOut over 0.6 s; copy appears 0.35 s after the line. Copy never sits on the product: 16:9 uses a reserved column at 30% or 70% width opposite the anchor; 9:16 uses a band at the top safe area. Title 46-56 px weight 700; body 30-34 px in `#9A9CA3`.

**Type.** Inter / SF Pro Display / Helvetica Neue. Teaser 34 px tracked 6 px. Product name 120-132 px weight 800, tracking -2 to -3 px; tagline 46-48 px in the warm accent. Legal/disclaimer 22-24 px `#C4C7CE`.

**Motion.** Turntable 0.12 rad/s; camera easeInOutCubic between keys; nothing linear except the turntable. No camera shake. Bloom: blurred copy of the frame added at 35% (deterministic).

**Sound.** Sub swell under the reveal, a short "power on" blip on the emissive, soft whoomp on the key light, a UI tick per callout, logo hit on the name. Music bed ducks 9 dB under any voice.

### Demo

`examples/demo/` holds a finished 34 s, 16:9 launch film for "Kelvo", an invented desk lamp (no real brand, product or logo; labelled fictional on screen): rim lights draw the silhouette, the ring of light wakes, the key comes up for a 3/4 orbit, three features with leader-line callouts (colour temperature that follows the day, a halo not a glare, touch to dim), a noon-to-midnight turn where the lamp warms, dims and lowers on its own, then the hero lockup. Silent with captions from `cc.srt`. Rebuild from the library root: `python3 tools/make_demo.py apple-keynote-product-style --gl swiftshader --workers 2`.

## Variations

1. **Daylight Studio** - warm cyclorama `#F5EFE6` -> `#EAE2D3`, charcoal type `#111827`, cobalt accent `#2563EB`; for consumer and lifestyle products.
2. **Bento Spec Wall** - after the hero, cut to a 3x2 (16:9) or 2x3 (9:16) grid of spec tiles on `#ECEFF4`, camera dives into one tile per feature.
3. **Terminal Launch** - hero object is a floating glass terminal pane over an aurora gradient; for CLIs and dev tools; copy in monospace.
4. **Commit City** - for repos: contribution-grid towers rise, one tower turns gold for the release; star count only if real.
5. **Liquid Glass** - transmissive glass objects (MeshPhysical transmission 1, ior 1.45, thickness 0.5) over pale backgrounds; for design-led brands.

## Quality checklist

- [ ] Every on-screen claim is true and, if numeric, sourced; no invented benchmarks, users or star counts.
- [ ] Exactly three features, each <= 4-word title, each tied to a visible anchor.
- [ ] Callout copy never overlaps the product or leaves the safe area (check 3 times per feature).
- [ ] Product silhouette reads in the first 2 s even before the key light.
- [ ] Logo and trademark used per brand rules; fictional products labelled.
- [ ] Both aspects composed separately; hero lockup balanced (product one third, type opposite).
- [ ] Deterministic re-seek; emissive flicker is a function of t.

## Common mistakes

- Pale, washed product from too much key light: dark products need low key and strong rims.
- Feature copy written as specs ("6-core DSP") instead of benefits ("Room-filling sound").
- Camera too close in 9:16 so callouts collide with edges; give 9:16 its own rail.
- Floor visible as a hard horizon line: use the curved cyclorama.
- Five features in 15 s: nobody remembers any.
- Legal or "fictional product" note at the bottom edge: it sits under the captions. Put it under the tagline, above `CCB`.
- SFX gains written in dB under the `gain` key: make_demo reads `gain` as linear 0..1, so -14 becomes silence. Use `gain_db` for decibels.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Reflections look flat | Add `scene.environment` from PMREM; raise envMapIntensity on metal to 1.2. |
| Product floats | Enable shadows on key; add a soft contact shadow; check pivot at base. |
| Bright floor blob during reveal | Do not aim reveal lights at the floor; use rims behind the product. |
| Imported GLB is huge/tiny | Normalise bounding box height to the real size in metres. |
| Headless capture is black | WebGL needs SwiftShader flags; see `deterministic-canvas-engine`. |
| Product's back half missing, looks like a crescent or floats | The cyclorama curve started inside the product (template had `cyc.position.z = 1.5` with a 1 m product), so the rising floor buried it. Start the curve behind the product: `cyc.position.z = -(product radius + 0.5)`. |
| Small emissive detail (slider, LED strip) invisible | Thin geometry under a clearcoat top disappears: lift it 0.01-0.02 above the surface, give it at least 0.015 tube radius, emissive 3, and aim it at the camera that features it. |
| Feature beat shows the change but not its cause | Keep the light source and its effect in one frame: the demo's noon-to-midnight turn frames the head and its floor pool together and dims the key light while the lamp's colour shifts. |
| Readcheck fails `safe_area` on right-column copy | A 52 px feature title of ~20 characters is about 510 px wide: start the right column at `W * 0.66`, not `0.70`, so title, body and any bar stay inside `SAFE.x1` (1824). |

## Works with

- Receives from: `channel-niche-strategy`, `retention-scriptwriting` (copy), `storyboard-shot-planning`.
- Hands to: `deterministic-canvas-engine`, `sound-design-mix`, `video-assembly-render`, `youtube-publishing-kit`, `video-quality-review`.
- Siblings: `kinetic-typography-style` (type-only promos), `branch-education-cutaway-style` (inside the product), `camera-direction-cinematics`.

References: `references/repo-to-launch.md`, `references/lighting-and-materials.md`. Example: `examples/cli-tool-launch.md`.
