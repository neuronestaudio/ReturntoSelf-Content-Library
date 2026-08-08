# Return to Self — Content Library (Helix)

An interactive WebGL flight through the Harrison Saito content library. 76 films
arranged along a helix in 3D space. Fly to any of them, hold position, and it
plays in place.

Static site — no build step, nothing to install. Three.js is vendored.

## Controls

| Input | Action |
| --- | --- |
| `W A S D` / arrow keys | Thrust — forward, back, strafe |
| Mouse | Free look (click to capture the pointer) |
| `R` / `F` | Lift / drop |
| `Shift` | Boost |
| `E` | Engage — autopilot flies you to the locked film |
| `Tab` | Next film |
| `H` | Return to origin |
| `Q` / `Esc` | Stop playback |

## How locking and playback work

Two ways to lock a film:

- **At range** — a narrow aim cone (~17°) out to 46 units. Look at a sheet and
  it locks.
- **Up close** — inside an 11-unit proximity sphere, a much wider cone (~54°)
  counts, so anything you fly near locks without precise aiming.

The lock is *sticky*: several sheets sit inside the proximity radius at once, so
the incumbent holds the lock unless a challenger clearly beats it. Without that
hysteresis the lock oscillates between neighbours and the dwell never completes.

Once locked **inside the proximity radius**, a 3-second dwell starts — the ring
around the reticle fills as a buffer indicator. Hold position and the film
auto-plays in place: the sheet hides and a YouTube player takes its exact
projected footprint. Drifting out of range decays the dwell rather than
resetting it, so a momentary wobble doesn't throw away progress.

Playback stops on `Q`, `Esc`, `H`, or any thrust input. Locking at range (outside
the radius) shows the info panel but will not auto-play — the panel says
`MOVE CLOSER TO PLAY`.

Nothing auto-plays until you dismiss the intro gate, and spawn sits deliberately
outside the lock radius.

## Rendering

Custom postprocessing chain, no external passes:

1. Scene → HDR (half-float) render target
2. Bright-pass extraction with a soft knee
3. Separable 9-tap gaussian blur (half res, ping-pong)
4. Composite: bloom + radial chromatic aberration (scales with speed) +
   ACES filmic tonemap + shader grain

Sheets are curved via a vertex shader (parabolic curl plus a vertical S-wave) and
resolve from flat grey to full colour as they take focus. Alpha is preserved
through the chain so the blurred colour wash behind the canvas still reads.

## Structure

```
index.html          the whole app — markup, CSS, GLSL, flight model
helix-data.json     content: one entry per film
img/film/*.jpg      thumbnails, named by video id
vendor/             three.module.js + three.core.js (both required)
```

## Updating content

Edit `helix-data.json` — not `index.html`.

```json
{
  "id": "uaABp5yRGN8",
  "slot": "HS S01",
  "title": "LIVE HSC MENTORING",
  "full": "Live HSC Mentoring | How You Do Anything Is How You Do Everything",
  "kind": "TUTORING",
  "year": 2026,
  "duration": "26:41",
  "views": "41 views",
  "form": "LONG",
  "blurb": "",
  "img": "/img/film/uaABp5yRGN8.jpg"
}
```

`title` renders in the HUD and index (keep it short — long strings truncate).
`full` renders in the side panel. `blurb` is the synopsis paragraph; it is empty
on every entry and the panel says so rather than showing invented copy. Drop a
matching image into `img/film/` and the sheet picks up its true aspect ratio, so
vertical Shorts and 16:9 long-form both render correctly.

Titles and video ids come from the Drive tracker doc names. Durations, view
counts and years come from the project's scraped YouTube list, which only covers
the long-form films.

## Running locally

Needs a static server — ES modules and the import map won't load over `file://`.

```bash
npx serve .
# or
python -m http.server 8000
```

## Deploying

Vercel: import the repo, framework preset **Other**, no build command, output
directory `.`.

## Known gaps

- **No synopses.** Every `blurb` is empty by design — real ones need to come
  from the transcripts, not be invented. The panel shows a placeholder.
- **59 of 76 films have no year or runtime.** The Drive doc names carry no
  dates, and the scraped list only covers long-form. `year: null` renders as
  `—` rather than a guessed date.
- **17 long-form films show `UNCATALOGUED`** — they have no `HS S##` slot
  because they aren't in the Drive tracker folder.
- **Doc `HS S56`** is titled "Poem - Trauma, love and beyond" but that video
  id's own thumbnail reads "Poem: Forgetting". Worth confirming.
- **7 entries excluded** — a 15-year-old "AQWMV" era of music covers present in
  the scraped list. See `EXCLUDE` in the build script; remove an id to restore.
- **Desktop only.** Flight needs a keyboard and pointer lock. No touch fallback,
  so it will not work on a phone.
