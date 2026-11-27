# Snow Mirror Interaction

A full-screen, single-page browser experience: raise one index finger and move it to wipe away a layered, wind-shaped snow surface and reveal the live camera. Move the fingertip up or down beside the right-hand brush rail to change brush size. Mouse and touch dragging are available as fallbacks. Use the on-screen full-screen control or press `F` for an immersive view; press `R` to cover the canvas with fresh snow.

## Stack

- HTML + JavaScript, no framework or build step.
- MediaPipe Hand Landmarker (`@mediapipe/tasks-vision` 1.2.3), with GPU and CPU fallback.
- Canvas 2D for powder grains, wind-packed drifts, subtle crystalline highlights, and a feathered erase edge.
- GitHub for source control; Vercel for static hosting.

## Run locally

From the repository root, run:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` and allow camera access. The page downloads the MediaPipe runtime and model on first use. Hand inference and camera processing run locally in the browser; the camera feed is not uploaded by the page. An internet connection is required for the CDN-hosted MediaPipe assets.

## Deploy

Import this GitHub repository in Vercel. Use the `Other` preset and leave the build command empty; `index.html` is at the repository root, so no framework or output directory is needed.
