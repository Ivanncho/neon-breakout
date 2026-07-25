# Neon Breakout

A retro arcade-style Breakout clone with a CRT aesthetic — neon glow, scanlines, screen shake, and chiptune-style beeps. Built entirely in a single HTML file with no dependencies, no build step, and no backend.

**[Play it live](#)** ← replace with your hosted link once it's up

## Features

- Classic brick-breaking gameplay with escalating difficulty across levels
- Color-coded brick rows with different point values, and tougher two-hit bricks on later levels
- Neon glow visuals, CRT scanline overlay, and vignette for an arcade-cabinet feel
- Screen shake and particle bursts on every hit
- Retro square-wave sound effects via the Web Audio API
- Keyboard or mouse controls
- Score, lives, and level tracking

## Controls

| Action | Input |
|---|---|
| Move paddle | `←` `→` arrow keys, or move your mouse |
| Launch ball / Pause | `Space`, or click |

## Running it locally

No build tools or installation required.

1. Download `retro-breakout.html`
2. Open it directly in any modern browser (double-click it, or drag it into a browser window)

That's it — it's a static file.

## Hosting it yourself

Since it's a single self-contained HTML file, you can deploy it anywhere that serves static files:

- **GitHub Pages**: rename the file to `index.html`, push it to a repo, then enable Pages in Settings → Pages
- **Netlify Drop**: drag the file onto [app.netlify.com/drop](https://app.netlify.com/drop) for an instant link
- **Vercel**: connect the repo or drag-and-drop for a `*.vercel.app` URL
- **itch.io**: upload as an HTML5 project if you want it listed alongside other browser games

## Tech

Vanilla HTML, CSS, and JavaScript. Rendering is done on an HTML5 `<canvas>`; sound effects are generated on the fly with the Web Audio API. Font is [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) via Google Fonts.

## License

MIT — do whatever you'd like with it.
