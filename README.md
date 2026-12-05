# Neon Hand

An interactive browser experiment that uses hand gestures and a webcam to control a real-time neon visual.

Built with MediaPipe Hand Landmarker, Three.js, WebGL shaders, and Vite, it combines the live camera feed with a glowing, posterized frame that responds naturally to movement.

This repository is maintained by **Tanak Solanki (@tanak-pixel)** and is a customized derivative of the original [Neon Hand Frame project](https://github.com/tubakhxn/Neon-Hand-Frame) created by **Tuba Khan (@tubakhxn)**.

You can view this customized project at [tanak-pixel/Neon-Hand](https://github.com/tanak-pixel/Neon-Hand).

## Features

- Real-time hand tracking with MediaPipe
- Two-hand frame and pinch interactions
- Pointing-ripple and open-palm effects
- Effects activate only while a hand is visible
- Mouse fallback when camera access is unavailable
- Ten switchable visual styles: cyberpunk glitch, vaporwave pastel, thermal infrared, liquid chrome, monochrome, comic-book ink, pixel art, RGB split, night vision, and sepia film
- Posterized contours, drips, and color distortion
- GPU-rendered fullscreen effects with Three.js
- CPU hand tracking, with a GPU fallback
- Responsive layout for desktop and mobile browsers

## Controls

| Gesture | Effect |
| --- | --- |
| Thumbs and index fingers separated | Place both hands to form the four frame corners |
| Pinch | Pull one corner forward and enter the focus state |
| Point | Move a glowing ripple with the index fingertip |
| Open palm | Expand the frame and increase visual drips |
| Closed or relaxed hands | Contract the frame |
| No hands detected | Hide the visual effect |
| Make a fist | Turn the filter off |
| Quickly tap thumb and middle finger together, then release | Cycle to the next visual style (snap-like gesture) |

With mouse fallback enabled, move the cursor to steer the frame and use the mouse wheel to resize it.

Use the **Style** menu in the top-right corner to switch between the ten visual styles or turn the filter off. Snaps cycle through all ten styles, and a fist turns the filter off. These gestures require camera-based hand tracking.

## Tech Stack

- JavaScript
- Three.js
- MediaPipe Tasks Vision
- WebGL and GLSL
- Vite
- WebRTC

## Project Structure

```text
Neon-Hand/
├── index.html
├── package.json
├── vite.config.js
├── public/
│   ├── models/
│   │   └── hand_landmarker.task
│   └── wasm/
├── scripts/
│   └── prepare.mjs
└── src/
    ├── main.js
    ├── rig.js
    ├── shader.js
    └── tracker.js
```

## Getting Started

### Prerequisites

- Node.js 20.19+ or 22.12+ (required by Vite 8)
- npm
- A modern browser with WebGL and camera support

### Installation

Clone this repository, enter the project directory, and install the dependencies:

```bash
git clone https://github.com/tanak-pixel/Neon-Hand.git
cd Neon-Hand
npm install
```

If the project is inside a parent folder, the final directory may instead be:

```powershell
cd .\Neon-Hand
npm install
```

Start the development server:

```bash
npm run dev
```

Open `http://localhost:5173` and allow camera access when prompted. The localhost origin supports camera access without a certificate prompt.

To access the app from another device on the local network, start the HTTPS server:

```bash
npm run dev:lan
```

Open the HTTPS Network URL shown by Vite and accept its development certificate warning. For reliable camera access on other devices, use a certificate trusted by that device. Browsers do not allow camera access on an unencrypted LAN HTTP URL or `file://` pages.

## Production

Create a production build:

```bash
npm run build
```

Preview the build locally:

```bash
npm run preview
```

## MediaPipe Assets

The preparation script copies the MediaPipe WASM runtime and downloads `hand_landmarker.task` when needed.

To keep the app usable without a model download at runtime, keep the model at:

```text
public/models/hand_landmarker.task
```

The application can also try hosted MediaPipe resources as a fallback. Remote fallbacks require an internet connection.

## Browser Permissions

If the camera is blocked or unavailable:

- Check the browser camera permission.
- Close other applications that may be using the camera.
- Use `localhost` or a secure HTTPS URL.
- Use the mouse fallback to preview the visual.

If PowerShell blocks `npm.ps1`, use `npm.cmd` instead:

```powershell
npm.cmd install
npm.cmd run dev
```

## Code Guide

- `src/main.js` — Initializes the renderer and animation loop.
- `src/tracker.js` — Opens the webcam and runs MediaPipe hand tracking.
- `src/rig.js` — Detects gestures and smooths hand movement.
- `src/shader.js` — Contains the visual shader and GPU uniforms.
- `scripts/prepare.mjs` — Prepares local MediaPipe assets.

## Acknowledgements

Created by **Tanak Solanki (@tanak-pixel)**.

This project is based on and inspired by the original [Neon Hand Frame](https://github.com/tubakhxn/Neon-Hand-Frame) project by **Tuba Khan (@tubakhxn)**.

This project also uses open technologies and assets provided by:

- [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)
- [Three.js](https://threejs.org/)
- [Vite](https://vite.dev/)

## License

This customized repository is licensed under the MIT License. Copyright remains with **Tanak Solanki**, while attribution is given to the original author, **Tuba Khan**.

See [LICENSE](./LICENSE) for details.
