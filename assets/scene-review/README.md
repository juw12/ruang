# Sora · Pleated floor lamp

![Three.js preview](preview.jpg)

Original Blender source and a self-contained glTF 2.0 binary for review. Floor-lamp dimensions follow the existing room object. Its multi-part finishes use the same material and lighting hooks.

- [Sora.blend](Sora.blend) — editable in Blender 5.3.1. Z up.
- [Sora.glb](Sora.glb) — Three.js, Y up, 1,580 triangles. No sidecar textures.
- Host reference: `js/models.js` on 0c1aac76.

Floor centre, 0.35 m maximum diameter and 1.60 m height. Keep room and pricing data separate.

Verified by reopening the source and loading the export with Three.js GLTFLoader r160 offline.
The image is from that loader, not an app screenshot. No deployment or in-app performance claim.

The adjacent JavaScript is the offline runtime copy of this static mesh, with float positions, indexed triangles and compact normalized normals. Rebuild that copy after changing the source.
