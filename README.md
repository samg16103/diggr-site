# DIGGR — Energy that digs in

Single-file 3D landing page for a fictional caffeinated soda brand. No build step, no framework.

## Stack
- **Three.js r169** (ES module + import map, loaded from jsDelivr) — procedural can: cylinder body,
  brushed-metal shoulder/lid, torque tab, env-mapped reflections via `RoomEnvironment`.
- **Canvas-generated can labels** — each flavour's artwork is drawn at runtime to a 1024×1024 canvas
  and used as the cylinder texture, so switching flavours needs no image assets.
- Vanilla JS for cursor, magnetic buttons, card tilt, scroll reveals, counters, chart draw-in.
- Google Fonts: Chakra Petch (display), Inter (body), JetBrains Mono (labels).

## Flavours
Core Cola · Neon Lime · Borehole Berry · Magma Mango — selecting one recolours the 3D can,
the page accent, ambient glow, particles and buttons.

## Deploy
Upload `index.html` anywhere static (GitHub Pages, Netlify, Vercel, S3, a folder on any web server).
Nothing else is required; all dependencies are CDN-hosted.

Local preview:
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Live: https://samg16103.github.io/diggr-site/
