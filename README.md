# Dystopia: Layers of Truth, The Game

An interactive narrative adventure based on the novel **Dystopia: Layers of Truth** by Matthew Culwell.

**Play:** [matpcul-tech.github.io/Layersoftruth](https://matpcul-tech.github.io/Layersoftruth/)

You are Marcus. Three days ago you stepped out of the simulation into the real world. The sun is rising in the wrong sky.

## What's inside

- **Five episodes:** *Surface Tension*, *The Weight of Watchers*, *Breadcrumbs*, *The Freedom Paradox*, and *The Last Layer*, told in short dialogue beats with an interaction every few seconds and consequences that land mid-story.
- **Choices with visible stakes:** people live or disappear because of what you choose, and a visible **SYSTEM ATTENTION** meter rises with defiance.
- **Timed dialogue choices:** the bar drains, and if you don't speak, Marcus stays silent. Silence is tracked and it matters.
- **"Vera will remember that."** Characters log your choices.
- **Quick-time events and explore scenes:** mash rescues, chases, and hold-still scans, plus walkable scenes with examine hotspots.
- **Four endings:** The Apparatus, Comfortable Delusion, The Null State, and Authentic Darkness. Hidden stats and your bonds with Sarah and Vera shape the epilogue.

## Presentation

- **Real-time 3D** with Three.js: 3D environments, cinematic camera shots, letterbox bars during story scenes, and typewriter dialogue with speaker plates.
- **Characters:** rigged, animated 3D avatars from the Microsoft Rocketbox Avatar Library (MIT), with props and environment lighting from Poly Haven (CC0). Credits are in [`assets/CREDITS.md`](assets/CREDITS.md).
- **Sound:** ambient loops for each location and UI sounds in `assets/audio/`.

## Controls

| Input | Action |
|---|---|
| Click / tap / `Space` / `Enter` | Advance text |
| Click a choice or press `1` to `4` | Choose |
| Do nothing on a timed choice | Stay silent (this is a choice) |
| Any key / tap rapidly | Quick-time events |

Progress autosaves to your browser (`localStorage`).

## Structure

The repository holds the built game that GitHub Pages serves:

- `index.html` and the bundled files in `assets/` (JavaScript, CSS, fonts, character and prop GLB models, textures, HDRIs, and audio)
- `.nojekyll` so GitHub Pages serves the `assets` folder as-is

## Run locally

```bash
git clone https://github.com/matpcul-tech/Layersoftruth.git
cd Layersoftruth
python3 -m http.server 8000
```

Open http://localhost:8000.

## More from the Dystopia series

- [Dystopia: The Waking](https://matpcul-tech.github.io/Dystopia/)
- [LATM: Hive Infiltration](https://matpcul-tech.github.io/Dystopiabook1/)
- [Matthew Culwell author page](https://matthew-culwell-author-page.vercel.app)
