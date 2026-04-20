# ScrollZoom — Interactive Parallax Experience

An interactive scrolling website featuring a natural background scroll combined with enhanced parallax foreground layers. As you scroll, transparent PNG elements move at different speeds and dynamically zoom based on their proximity to the viewport center.

## Features
- **Enhanced Parallax**: Multilayered foreground elements move with varying depth ratios for a strong 3D effect.
- **Dynamic Proximity Zoom**: Elements automatically scale up when they pass through the center of the screen, creating a focused "lens" effect.
- **Randomized Layout**: Each page load generates a unique arrangement of positions, rotations, and initial scales for the interactive layers.
- **Performance Optimized**: Uses `requestAnimationFrame` for smooth 60FPS animations and `will-change` for GPU acceleration.
- **Accessibility**: Respects `prefers-reduced-motion` settings to ensure a comfortable experience for all users.

## Quick Start

### Option 1: Live Server
Open `index.html` using the **Live Server** extension in VS Code.

### Option 2: Node.js
If you have Node.js installed, you can use the included `server.js` to avoid potential local file restrictions:
```bash
node server.js
```
Then visit `http://localhost:8080` in your browser.

## Deployment to GitHub Pages
1. Upload the contents of this folder to a GitHub repository.
2. Go to **Settings -> Pages**.
3. Set the Source branch to `main`.
4. Your project will be live at the provided URL shortly.

## Tech Stack
- HTML5 / CSS3 (CSS Variables)
- Vanilla JavaScript

## License
[MIT License](LICENSE)
