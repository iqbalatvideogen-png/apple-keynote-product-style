# Lighting and materials cookbook

## Three-point studio for small products (Three.js units = metres, product ~2 m wide in the template)

| Light | Type | Colour | Position | Intensity (physical, template scale) | Role |
|---|---|---|---|---|---|
| Key | SpotLight, angle 0.42, penumbra 0.6 | `#FFF0DE` | (-4.5, 6.5, 5) | 60-140 | form + shadow |
| Rim L | SpotLight | `#9CCBFF` | (-3.5, 2.5, -4) | 40-80 | cool edge |
| Rim R | SpotLight | `#FFD6A8` | (3.5, 2.2, -4) | 30-60 | warm edge |
| Env | RoomEnvironment via PMREM | - | - | envMapIntensity 0.3-1.4 per material | reflections |
| Practical | PointLight at the emissive | accent | on product | 1-2 | spill on product top |

Dark products: key 60-80, rims strong. Light products: key 120+, rims weak, darker background for contrast.

## Reveal patterns

- **Rim sequence** (template): cool rim, warm rim, emissive, key. Silhouette reads before the form.
- **Light bar sweep**: a long thin RectAreaLight moves across the top surface; only for glossy tops.
- **Iris**: start with a spot penumbra 0 and angle 0.05 on the hero detail; widen to 0.42 over 1.2 s.

## Material notes

- Metals need an environment; without one they render black.
- Clearcoat gives the "glass over black" look of displays and glossy tops.
- Sheen sells fabric; keep sheenColor dark or it looks dusty.
- Emissive + a cheap bloom pass (blur copy added at 30-40%) reads as light; true UnrealBloom is optional.
- Transmission (glass) is slow in software rendering; budget preview renders at half resolution.

## Camera lenses

16:9: 28-32 deg vertical FOV (product photography feel). 9:16: 42-46 deg with a farther camera. Avoid < 20 deg (flat) and > 50 deg (distortion on product edges).

## Product light as a feature (from the demo)

`examples/demo/demo.html` ("Kelvo", an invented desk lamp) makes the product's own light the hero:

- A SpotLight at the lamp head, aimed down, makes a real pool on the cyclorama; its colour and intensity follow a `lightState(t)` function (on, colour temperature 0..1, dim 0..1).
- Colour temperature as a 3-stop ramp: warm `#FFB36B` (about 2700 K) -> `#FFE2C2` -> cool `#EEF2FF` (about 6500 K). The same value drives the emissive halo, the slider glow and an on-screen ramp bar with a marker, so the claim is shown, not just written.
- Dim the key light while the product light changes, or the change is invisible.
- Hold feature framings: move the camera in the first 1.6 s of a feature window, then drift slowly, so callouts stay pinned to readable anchors.
- Invented products only, labelled "Fictional product" on screen; no real logos, names or silhouettes of real products.
