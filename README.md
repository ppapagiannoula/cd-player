# CD Player

An interactive portable CD player built with Three.js, GSAP, Vite and Web Audio. Switch between 2D and 3D views, insert discs, control playback and adjust a ten-band equalizer with genre presets.

## Run locally

Node.js 22.12+ recommended.

```sh
npm install
npm run dev
```

Load local MP3 files or direct audio URLs (remote servers must allow CORS). No music files are distributed with this repository. The disc list is open by default.

## Deploy

Push to main and select GitHub Actions under Settings > Pages. The included workflow builds and deploys dist. Vite uses a relative base path.
