# Pelican Cyclist (CC0 3D Asset)

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](./LICENSE)

A free, game-ready **rigged and animated 3D pelican on a vintage coastal cruiser**—complete with brass aviator goggles, a striped coastal scarf, and a wicker front basket carrying hardcover books and a rolled copy of the *Pelican Post*.

Released under **CC0 1.0 Universal (Public Domain)** so you can drop the `.glb` or `.blend` straight into any game, Three.js scene, shader benchmark, or creative project—personal or commercial, no strings attached.

![Pelican Cyclist riding along the coast](docs/hero.jpg)

---

## Turnaround Views

![Pelican Cyclist 4-view Blender turnaround](docs/turnaround.png)

---

## What's Included

Both files are **100% self-contained** (textures packed, all 4 looping animations baked, and all 17 hierarchical rig pivots preserved):

| File | Size | Description |
| :--- | :---: | :--- |
| [`pelican-cyclist.glb`](pelican-cyclist.glb) | ~1.3 MB | Game-ready glTF 2.0 binary (Y-up, `+Z` forward, flush on `Y = 0`) with 4 baked animations and embedded textures. Ready for Three.js, Godot, Unity, Unreal, Babylon.js, and web viewers. |
| [`pelican-cyclist.blend`](pelican-cyclist.blend) | ~860 KB | Source Blender file (Blender 5.2) with packed textures, 17 clean pivots, and 4 NLA tracks (`Ride` active on playback). |

---

## Animations

All 4 clips are baked at **30 FPS**, drive all **17 pivots** cleanly (safe to switch/crossfade between clips), and loop seamlessly with exact 2-bone leg IK keeping both webbed feet planted on the pedals:

| Clip | Duration | Loop | Description |
| :--- | :---: | :---: | :--- |
| `Ride` | `2.0 s` | Yes | Relaxed coastal pedalling cycle (2 crank revolutions, 4 wheel revolutions), subtle handlebar weave, torso rock, and flowing scarf flutter. |
| `Idle` | `3.0 s` | Yes | Parked stance with feet on the pedals, gentle breathing bob, curious pelican head tilts, and light breeze on the scarf. |
| `Glide` | `2.0 s` | Yes | Fast coastal coasting with wings spread wide and fluttering in the wind, forward lean, and energetic scarf ripple. |
| `Honk` | `1.0 s` | Yes | Playful double head-up beak-tilt nod with a little chest puff while gripping the handlebars. |

<p align="center">
  <img src="docs/turntable.gif" alt="Pelican Cyclist 360-degree Ride turntable" width="460" />
  <img src="docs/glide.png" alt="Pelican Cyclist Glide animation with wings spread" width="460" />
</p>

---

## Asset Specs

| Property | Value |
| :--- | :--- |
| **Triangles** | `39,928` |
| **Vertices** | `25,368` |
| **Rig** | `17` named hierarchical pivots (pure `(1, 1, 1)` scale) |
| **Materials** | `34` PBR materials (British Racing Green frame, gumwall tires, weathered brass, chestnut leather, rattan wicker, plumage with vertex colors) |
| **Textures** | `1` embedded PNG (`pelican_post` newspaper texture, packed in both `.glb` and `.blend`) |
| **Orientation** | glTF: `+Y` up, `+Z` forward, tires flush on `Y = 0` · Blender: `+Z` up, `-Y` forward, tires flush on `Z = 0` |
| **Wheel Radius** | `0.36 m` (for matching ground speed to wheel spin) |

---

## Rig Hierarchy

In addition to playing the baked clips, every moving part is exposed as a cleanly named pivot if you want to steer, lean, or animate procedurally:

```text
pelican_bike
├── frame_mesh
├── fork_handlebar          (steering pivot)
│   └── wheel_front         (front wheel spin)
├── wheel_rear              (rear wheel spin)
├── crankset                (pedal crank rotation)
│   ├── pedal_left          (counter-rotates to stay level)
│   └── pedal_right         (counter-rotates to stay level)
└── pelican_body            (hips / saddle root)
    ├── pelican_head        (yaw / pitch / tilt)
    ├── wing_left           (shoulder pivot)
    ├── wing_right          (shoulder pivot)
    ├── scarf_tail          (flowing tail pivot)
    ├── thigh_left → shin_left → foot_left
    └── thigh_right → shin_right → foot_right
```

---

## Quick Start

### Blender
1. Open `pelican-cyclist.blend` (textures are already packed—nothing external required).
2. Press **Spacebar** to preview the `Ride` loop.
3. Open the **Nonlinear Animation (NLA)** editor to unmute/switch between `Ride`, `Idle`, `Glide`, and `Honk`.

### Three.js
```ts
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const loader = new GLTFLoader();
let mixer: THREE.AnimationMixer;

loader.load('pelican-cyclist.glb', (gltf) => {
  scene.add(gltf.scene);

  mixer = new THREE.AnimationMixer(gltf.scene);
  const ride = THREE.AnimationClip.findByName(gltf.animations, 'Ride');
  if (ride) mixer.clipAction(ride).play();
});

// In your render loop:
// mixer?.update(deltaSeconds);
```

---

## License

Dedicated to the public domain under **[CC0 1.0 Universal](LICENSE)**.
Use it freely for anything—personal, commercial, games, benchmarks, or remixes. Attribution isn't required, though a shoutout is always appreciated!
