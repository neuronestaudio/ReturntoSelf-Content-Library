# Return to Self — Content Library (Helix)

An interactive WebGL flight through the Harrison Saito content library. 62 films
arranged along a helix in 3D space; fly to any of them.

Static site — no build step, no dependencies to install. Three.js is vendored.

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
| `Esc` | Release pointer |

Look at any sheet to lock it: the reticle expands, the sheet resolves from grey
to full colour, and the background wash cross-fades to that film. Clicking a row
in the left-hand index flies you there. Taking the stick cancels autopilot.

## Structure

```
index.html          the whole app — markup, CSS, GLSL shaders, flight model
helix-data.json     content: title, kind, year, image path per film
img/film/*.jpg      thumbnails, one per film, named by video id
vendor/             three.module.js + three.core.js (both required)
```

## Updating content

Edit `helix-data.json` — not `index.html`. Each entry:

```json
{
  "id": "sJc3pbvZ2iI",
  "slot": "HS S01",
  "title": "WHY I DO WHAT I DO",
  "full": "Why I do what I do",
  "kind": "FILM",
  "year": 2026,
  "img": "/img/film/sJc3pbvZ2iI.jpg"
}
```

`title` is what renders in the HUD and index (keep it short — long strings are
truncated). `kind` is the category label. Drop a matching image into
`img/film/` and the sheet picks up its true aspect ratio automatically, so
vertical Shorts and 16:9 long-form both render correctly.

Titles and video ids come from the Drive tracker doc names; thumbnails are
fetched per video id.

## Running locally

Needs a static server — ES modules and the import map won't load over `file://`.

```bash
npx serve .
# or
python -m http.server 8000
```

## Deploying

Vercel: import the repo, framework preset **Other**, no build command, output
directory `.` — it deploys as-is.

## Known gaps

- `year` is 2026 for every entry; the doc names carry no dates.
- Doc `HS S56` is titled "Poem - Trauma, love and beyond" but the thumbnail for
  that video id reads "Poem: Forgetting" — worth confirming which is right.
- Desktop-oriented: flight needs a keyboard and pointer lock. No touch fallback.
