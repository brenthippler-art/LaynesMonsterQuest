# Layne's Monster Quest

A 3D, Nintendo 64-style exploration game for a 6-year-old, built to run entirely in the browser with no network access. The player walks through nine themed worlds, finds original monsters that live in the places that suit them, and fills out a Monster Book. Every found monster can be printed as a coloring page.

**Live:** https://laynesmonsterquest.vercel.app

---

## The problem

I wanted a game for my son that a six-year-old could play alone on a tablet, without the things that make most kids' games a poor fit for him: reading requirements, losing and game-over screens, ads, accounts, chat, and background network traffic. The game also had to run on a modest tablet, work offline, and give him something to take away from the screen: printable coloring pages of the monsters he found.

## My contribution

I defined the product and its rules, directed the design of the worlds, the monster system, and the 3D conversion, and reviewed and shipped the result.

## Stack

| | |
|---|---|
| Rendering | Three.js 0.186 (WebGL) |
| Language | TypeScript (strict, type-checked on every build) |
| Build | Vite |
| Audio | Generated in code (chiptune music and effects), no audio files |
| Storage | `localStorage`, versioned and migrated |
| Hosting | Vercel, with a build-time service worker for offline play |

There are no runtime dependencies other than Three.js.

---

## What the game is

- **Nine worlds**, each with 9 realms and 12 monsters per realm (972 monsters in total). Worlds include an island, a house, a forest, a burger restaurant, a department store, a school, a superstore, a theme park, and a zoo.
- **Exploration.** Tap or hold to walk, or use the arrow keys or WASD. The player can jump, and the camera turns in 45-degree steps. Lookouts (hilltops, stepping stones) hold rarer monsters.
- **Catching.** Tap when a shrinking ring is in the green zone. There is no failure state: a missed catch means the monster hops away and can be found again.
- **Monster Book.** One tab per world and one section per realm, with silhouettes for monsters not yet found.
- **Coloring pages.** Any found monster, realm, or world prints as a US Letter line-art page.
- **Grown-ups area.** Opened by holding a gear icon for three seconds: save export and import, reset, printing, and a how-to-play.

## Technical decisions

### 3D rendering

**Procedural, low-poly geometry with no imported models.** Everything in the 3D worlds is generated in code. A small set of primitive shapes (`shapes.ts`) is created once and shared, converted to non-indexed geometry so each face can carry its own color and flat shading. A mesh builder (`meshBuilder.ts`) places and tints these primitives and merges them into a single `BufferGeometry` per mesh. This gives the chunky N64 look, keeps the asset pipeline empty, and keeps draw calls low.

**Low-resolution rendering, upscaled.** The scene is drawn at about 360 pixels tall and stretched to the screen with crisp pixel edges. This is both the art direction and a performance lever.

**Adaptive resolution for slow tablets.** `FrameSpeed` watches a running average of frame time. If frames stay slower than about 40 fps for two seconds, it steps the render height down from 360 to 300 to 240 rows. It only ever steps down, so the image never flickers between sharp and blocky.

**Chunked world streaming.** Maps are cut into 16x16-tile chunks. Chunks within two of the player are built, a few per frame so walking never stalls, and chunks beyond three are disposed. Each chunk has separate meshes for ground, props, glowing things (lava, crystals), and building furniture. Even the 200x200 island stays light.

**Layered rendering so the player is never lost.** The player lives on their own layer and is drawn in passes: the world without them, then a see-through "ghost" pass (inverted depth test) for any part hidden behind scenery, then the visible parts normally.

**A deliberately gentle camera.** It floats behind and above the player and only turns on a button press, in 45-degree steps, because automatic camera spin is disorienting for a young child. It pulls back in portrait orientation so the sides stay visible.

**Procedural animation.** Characters and monsters are hierarchies of meshes animated by rotating joints (walk swings, hops, breathing). It does not use `SkinnedMesh` or `AnimationMixer`; with simple parts and no imported models, a bone rig would add cost without benefit.

**Building worlds from ASCII.** Indoor and place-based worlds (a house, a store, a school, a zoo) are drawn as ASCII templates and converted into tile maps. Their floors use pixel-art textures (`CanvasTexture` with nearest-neighbor filtering), and furniture is drawn as camera-facing "standees" that are rebuilt a few per frame as the camera turns.

**Resource lifetime.** Leaving a world frees its maps, wandering monsters, geometry, materials, and textures. Caches that outlive a world are either bounded or emptied when the world is left, so moving between worlds does not grow memory. A single renderer is kept for the whole visit rather than created per world.

### The monster system

All 972 monsters are generated from parts: body, top, arms, feet, tail, eyes, mouth, pattern, head count, and elemental type. One data description feeds three renderers: 16-bit pixel art for menus and the Monster Book, 3D models for the worlds, and line art for coloring pages. A monster is therefore defined once and looks consistent everywhere.

Data rules are enforced by code rather than by hand: nine realms of twelve monsters per world, a fixed rarity mix, unique ids and names across all worlds, no more than four round bodies per realm, and no near-duplicate color-and-body combinations. Names are also checked so that no two differ by only one letter across worlds.

### Safety and privacy by construction

The game makes no network requests of any kind. This is enforced in layers:

- A strict Content-Security-Policy (`connect-src 'none'`, same-origin scripts, styles, and images) is set in `index.html` and again in the Vercel headers, along with `Referrer-Policy: no-referrer` and a restrictive `Permissions-Policy`.
- A build check (`npm run check:build`) reads the built files and fails if the CSP has changed, if the code contains any network-capable API (`fetch`, `XMLHttpRequest`, `WebSocket`, `sendBeacon`, `window.open`, dynamic `import()`, workers, and similar), or if the HTML or manifest point at another site.
- There are no accounts, chat, ads, analytics, share buttons, or external links.

### Offline play

A service worker is generated at build time and precaches every built file. Because all worlds are in one bundle, every world works offline after the first visit. The build check verifies that every file in `dist/` is in the cache list, so a new file can never silently miss offline support.

### Saving

Progress is stored in one `localStorage` key. The save has an explicit version and a chain of migrations (currently v5), so changes to the data shape do not lose progress. If a save is damaged or comes from a version the game doesn't understand, the game never crashes: it copies the bad data to a backup key and starts fresh. Saves can be exported and imported from the grown-ups area. Saved ids (worlds, maps, monsters) are never changed once shipped.

### Bundle size

The whole game is one JavaScript file of about 1.3 MB (about 300 kB gzipped), roughly half of it Three.js. Building a world's maps takes 5 to 75 ms on a laptop. Splitting worlds into separate files was considered and rejected as not worth the added complexity at this size.

---

## Accessibility and testing

**Designed for a non-reader.** Every important action works through icons, pictures, and large buttons. The how-to-play is wordless. Touch targets are at least 64 px. Controls work by touch, mouse, and keyboard (arrow keys or WASD, Space to jump, Q and E to turn the camera). There is no losing, no timer, and no punishment, and the art avoids anything scary.

**Checks that run in the project:**

| Check | What it covers |
|---|---|
| `npm run typecheck` | Strict TypeScript across the project |
| `/gallery` (dev only) | Every monster of every world in color and as a coloring page, with data checks for counts, rarity, uniqueness, naming, and body and color variety |
| `/gallery#saves` (dev only) | Save checks against a pretend store: old versions, damaged saves, unknown worlds, export and import |
| Reachability check | Every walkable square in a building world must be reachable from the start |
| `npm run check:build` | Safety and offline checks on the built output, and a per-file size report |
| `/devices` (dev only) | The game at iPad and phone sizes, portrait and landscape, side by side |

**Known limitation:** on iPad and iPhone, printing may not work from a Home Screen app because of an iOS restriction. Printing from Safari works, and the grown-ups area shows a tip on iOS.

---

## Setup

Requires Node.js 20.19 or newer.

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and build into dist/
npm run check:build
npm run preview    # serve the production build locally
```

`npm run dev -- --host` serves the game on the local network for testing on a tablet.

## Live link

https://laynesmonsterquest.vercel.app