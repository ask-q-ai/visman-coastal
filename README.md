# VisMan Coastal

Reusable 3D coastal environment components for VisMan scenes. Includes four distinct coastal elements built from ThreeJS primitives, each with bindings for colors and detail.

## Components

### `beach`

A sandy shore with a water zone, wave foam strips, scattered driftwood cylinders, and small rocks.

Bindings:
- `sandColor` — hex color for the sand ground plane. Defaults to `#E8D5A0`.
- `waterColor` — hex color for the shallow water zone. Defaults to `#4AACE8`.

### `cliffs`

A tall rock-face wall with layered outcrops, a grass-capped top, and base rock clusters.

Bindings:
- `cliffColor` — hex color for the main cliff face. Defaults to `#7A6855`.
- `topColor` — hex color for the grassy cliff top. Defaults to `#5A8A30`.

### `harbor`

A working harbor with a wooden dock, pier arm, mooring posts, two boats (hull + cabin + mast), and a dockside warehouse.

Bindings:
- `waterColor` — hex color for the harbor water. Defaults to `#2A6A9A`.
- `dockColor` — hex color for dock planking. Defaults to `#8A6A40`.
- `boatColor` — hex color for the first boat hull. Defaults to `#C83030`.

### `reef`

An underwater reef scene with a sandy seafloor, a translucent water volume, coloured coral formations, branching coral stalks, sea rocks, and anemone shapes.

Bindings:
- `floorColor` — hex color for the seafloor. Defaults to `#C8B880`.
- `waterColor` — hex color for the water volume. Defaults to `#1A5A8A`.
- `coralColor` — hex color for the primary coral sphere. Defaults to `#E85A2A`.
- `coralSize` — radius multiplier for coral spheres. Defaults to `0.7`.

## Importing via `from`

Use `from` with a relative path in any scene:

```yaml
objects:
  - id: my-beach
    from:
      path: ../components/coastal.yaml
      name: beach
    position:
      x: 0
      y: 0
      z: 0
    bindings:
      sandColor: "#E8D5A0"
```

Or via a remote `from` pointing to the published package:

```yaml
objects:
  - id: my-reef
    from:
      githubUser: ask-q-ai
      repo: visman-coastal
      path: components/coastal.yaml
      name: reef
    position:
      x: 0
      y: 0
      z: 0
    bindings:
      coralColor: "#E85A2A"
```

## Demo Scenes

- `scenes/coastal-panorama-demo.yaml` — beach, cliffs, and harbor arranged side by side with canvas labels and a slowly rotating view.
- `scenes/reef-dive-demo.yaml` — underwater reef scene with an animated caustic light overlay (off-domain: what's beneath the surface).
