# CD Player

An interactive portable CD player built with Three.js, GSAP, Vite and Web Audio. Switch between 2D and 3D views, insert discs, control playback and adjust a ten-band equalizer with genre presets.

## Run locally

Node.js 22.12+ recommended.

```sh
npm install
npm run dev
```

Load local MP3 files or direct audio URLs (remote servers must allow CORS). No music files are distributed with this repository. The disc list is open by default.

## Free demo audio

The **LOAD FREE DEMO** button in the disc library loads a handful of free tracks so you can try the player without any files. It uses the public [Internet Archive](https://archive.org) API, which needs no API key and allows cross-origin requests.

| Step | Endpoint |
| --- | --- |
| Find tracks | `GET https://archive.org/advancedsearch.php?q=collection:netlabels AND mediatype:audio&fl[]=identifier&sort[]=downloads desc&rows=12&page=1&output=json` |
| Get track files | `GET https://archive.org/metadata/{identifier}` |
| Stream audio | `https://archive.org/download/{identifier}/{file}.mp3` |

Local files and direct audio URLs work exactly as before.
