# Luxury Villa — 3D Interactive Upload Handoff

## Upload these files
Place `index.html` and `villa_exhibition_premium.glb` together in one public website directory. The HTML loads the GLB from the relative URL `./villa_exhibition_premium.glb`; do not rename either file or put them in separate directories.

## What this is
This is the Three.js real-time 3D viewer, not the Cycles frame sequence. Visitors can look around by dragging, walk using trackpad scrolling, and pinch to zoom on touchscreens. The GLB is about 5.4 MB and contains its 36 JPEG texture images internally; there is no separate texture folder.

## External dependency
The viewer imports Three.js 0.160.1 and its add-ons from jsDelivr CDN. The deployed page therefore needs internet access in the visitor's browser. Static hosting is sufficient; no Python or Blender server is needed. Serve `.glb` as `model/gltf-binary` (or `application/octet-stream`, which GLTFLoader can also consume).

## Important version note
This upload copy uses the existing tested web model `simulation/villa_exhibition_premium.glb` (modified 30 Nov 2026). The newest Blender source is `walkthrough-granite/villa_granite_loop.blend` (modified 1 Dec 2026), and this GLB has not been re-exported from that later scene. Do not claim that this package exactly matches the newest Blender scene without comparing/exporting it first. The web viewer applies its own procedural granite floor material at runtime.

## Instructions for the uploading AI
1. Inspect the hosting method already available. If it is unknown, ask the user which hosting service/site and destination folder to use; do not guess credentials.
2. Upload both files to the same folder, preserving filenames.
3. Open the public `index.html` URL and confirm the GLB request succeeds and the 3D model appears. Check drag, trackpad movement, and touch pinch if possible.
4. Return the public URL and report any browser/CDN or hosting MIME issue. Do not publish the render-only `walkthrough-granite-upload` package as the 3D viewer; that separate package is an image sequence.

## Suggested handoff prompt
"Please upload the contents of this folder to my existing website as a real-time 3D viewer. Keep `index.html` and `villa_exhibition_premium.glb` together with their filenames unchanged. Verify the public page loads the GLB and that the camera controls work, then give me the live URL. This package uses the existing simulation model, which may not match the latest Blender scene dated 1 Dec 2026; do not silently replace or claim it matches that scene. If you need the newest-scene export instead, stop and explain before substituting it. Ask me which hosting destination to use if it is not already available."
