<div align="center">

<img src="public/favicon.svg" width="64" alt="The Starlit Love Capsule icon" />

<h1>The Starlit Love Capsule</h1>

<p>
  Interactive 20th birthday and 1st anniversary digital time capsule built with React 18, Vite 6, Tailwind CSS v4, Framer Motion, and the Web Audio API.
</p>

<p>
  <a href="package.json"><img src="https://img.shields.io/badge/Version-1.0.0-090A10?style=flat-square" alt="Version 1.0.0" /></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 18.3" /></a>
  <a href="https://vite.dev/"><img src="https://img.shields.io/badge/Vite-6.0-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 6.0" /></a>
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-4.0-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4.0" /></a>
  <a href="https://www.framer.com/motion/"><img src="https://img.shields.io/badge/Framer_Motion-11.11-FF0055?style=flat-square&logo=framer&logoColor=white" alt="Framer Motion 11.11" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-15803D?style=flat-square" alt="License MIT" /></a>
</p>

<p>
  <a href="#interactive-acts">Interactive Acts</a> &middot;
  <a href="#privacy-and-media-loading">Privacy &amp; Media</a> &middot;
  <a href="#tech-stack">Tech Stack</a> &middot;
  <a href="#quickstart">Quickstart</a> &middot;
  <a href="#project-structure">Project Structure</a> &middot;
  <a href="#documentation">Documentation</a> &middot;
  <a href="#license">License</a>
</p>

</div>

The Starlit Love Capsule is a five-act single-page web gift designed around a midnight starlight and champagne-rose palette. It combines 2D character illustrations, an interactive starfield canvas, Web Audio synthesis, microphone candle detection, and a privacy-first photo loader that never commits personal photographs to Git.

## Interactive Acts

| Act | Component | Interactive Behavior |
| :--- | :--- | :--- |
| Act 1: Our Little Love Capsule | `HeroSealedLetter.jsx` | Heart-sealed origami envelope with 2D character hop choreography (`2d1.png`, `2d2.png`) over the 60 FPS parallax `StarlightCanvas` |
| Act 2: Our Memory Mixtape | `RetroCassettePlayer.jsx` | Analog cassette deck with spinning reels synced to playback, Web Audio music-box melodies (`soundEngine.js`), lyric notes, and local MP3 loading |
| Act 3: Our Polaroid Memories | `ConstellationGallery.jsx` | 3D pointer-tilt polaroid grid with a native `<dialog closedby="any">` lightbox and automatic SVG constellation fallbacks |
| Act 4: Celebrating Your Twentieth | `BirthdayCandleSection.jsx` | Interactive cake celebrating November 4 with microphone blow detection (`getUserMedia` + Web Audio frequency analysis) or one-tap blow-out, smoke particles, confetti, and birthday letter |
| Act 5: Our Very First Year | `AnniversarySection.jsx` | Live counter locked to November 4, 2024 (`Days`, `Hours`, `Minutes`, `Seconds` in `tabular-nums`), crossfade portrait frame, and anniversary letter |
| Ambient Controls | `AmbientCompanion.jsx` | Floating 2D corner companion providing quick playback controls across all sections |

## Privacy and Media Loading

Personal photographs are excluded from version control through [`.gitignore`](.gitignore):

- `public/memories/` (ignored)
- `src/assets/memories/` (ignored)
- `.env` and `.env.local` (ignored)

Photos resolve in three steps:

1. For local development, place up to 12 images named `memory-01.jpg` through `memory-12.jpg` inside `public/memories/`.
2. For private production hosting, set `VITE_PRIVATE_MEDIA_BASE_URL` in `.env.local` or your deployment environment variables (see [`.env.example`](.env.example)) pointing to your private storage base URL without a trailing slash.
3. When neither local files nor a private URL are available, each polaroid falls back to a Starlight Constellation SVG defined in `src/data/memoriesData.js`.

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Framework & Build | React `18.3.1`, Vite `6.0.1` (`@vitejs/plugin-react` `4.3.4`) |
| Styling & Icons | Tailwind CSS `4.0.0` (`@tailwindcss/vite`), `lucide-react` `0.460.0` |
| Motion & Effects | Framer Motion `11.11.17`, `canvas-confetti` `1.9.3`, HTML5 Canvas |
| Audio & Sensors | Native Web Audio API (`src/utils/soundEngine.js`), MediaStream Microphone API (`getUserMedia`) |
| Typography | `Cormorant Garamond` (display), `Plus Jakarta Sans` (body/UI), `Caveat` (handwritten notes) |
| Hosting Config | Vercel (`vercel.json` with `nosniff`, `DENY`, and `strict-origin-when-cross-origin` headers) |

## Quickstart

```bash
# 1. Clone and install dependencies
git clone https://github.com/4jeeh/starlit-love-capsule.git
cd starlit-love-capsule
npm install

# 2. Optional: add local private photos (git-ignored)
# Place memory-01.jpg through memory-12.jpg inside public/memories/

# 3. Start the dev server (http://localhost:5173)
npm run dev

# 4. Build and preview for production
npm run build
npm run preview
```

## Project Structure

```text
starlit-love-capsule/
├── public/
│   ├── favicon.svg                    # Heart-and-frame vector favicon
│   └── memories/                      # Git-ignored local photos (memory-01..12.jpg)
├── src/
│   ├── assets/
│   │   └── characters/                # 2D character illustrations (2d1.png, 2d2.png)
│   ├── components/
│   │   ├── AmbientCompanion.jsx       # Floating 2D corner companion and audio controls
│   │   ├── AnniversarySection.jsx     # Live Nov 4, 2024 counter, portrait frame, letter
│   │   ├── BirthdayCandleSection.jsx  # Birthday cake, mic blow sensor, confetti, letter
│   │   ├── ConstellationGallery.jsx   # 3D tilt polaroid grid and native <dialog> lightbox
│   │   ├── HeroSealedLetter.jsx       # Origami envelope and character animation
│   │   ├── RetroCassettePlayer.jsx    # Analog cassette player and synchronized lyrics
│   │   └── StarlightCanvas.jsx        # 60 FPS interactive starlight canvas
│   ├── data/
│   │   └── memoriesData.js            # Stories, notes, and SVG constellation fallbacks
│   ├── utils/
│   │   └── soundEngine.js             # Web Audio synthesizer and custom MP3 playback
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .env.example                       # Optional VITE_PRIVATE_MEDIA_BASE_URL template
├── vercel.json                        # Vite build and security header config
├── DESIGN.md                          # Visual system and typography notes
├── PRODUCT.md                         # Product brief and five-act specification
├── package.json
├── vite.config.js
├── LICENSE                            # MIT License
└── README.md
```

## Documentation

- [`PRODUCT.md`](PRODUCT.md): occasion scope, five-act narrative structure, and feature requirements
- [`DESIGN.md`](DESIGN.md): color palette, typography scale, and motion direction

## License

Released under the [MIT License](LICENSE).
