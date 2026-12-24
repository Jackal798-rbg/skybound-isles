# Skybound Isles

*Six islands adrift above the clouds. Five beacons gone dark. One small keeper of the flame.*

**Skybound Isles** is a top-down open-world exploration game that runs entirely in your browser. You are the keeper of the flame, crossing rope bridges between six floating islands — a meadow village, a blossom garden, a whispering pine forest, a shattered crystal court, a snow-capped spire, and a sun-baked desert mesa — to relight the five ancient beacons before the sky goes dark for good. Talk to the islanders, gather fallen star shards, and watch the world turn from golden morning to a firefly-lit night as you travel.

## Features

- **A hand-built open world** — six distinct floating islands with tapered rocky undersides, strata cliffs, animated waterfalls pouring into a parallax sea of clouds, and sagging rope bridges between them
- **Quest to relight five beacons** — each lit beacon fires a beam of light into the sky; the quest tracker points you to the nearest dark beacon with direction and distance
- **36 collectible star shards** scattered across the isles, plus a completion rank when the last beacon catches fire
- **Six islanders to meet** — villagers, a garden keeper, a ferryman and more, each with their own dialogue
- **Full day–night cycle** — dawn, noon, sunset tint, then stars, a moon, lit windows and lamps, glowing crystals, and fireflies
- **Living ambience** — drifting clouds above and below, birds, falling petals, leaves, snow and desert dust, chimney smoke, swaying trees, and a fountain in the village square
- **Minimap and full map** — see every island, bridge, and beacon at a glance
- **Zero dependencies** — one self-contained HTML file, every sprite drawn with canvas paths, no external assets, works fully offline
- **Touch support** — on-screen joystick and buttons on phones and tablets

## Controls

| Input | Action |
| --- | --- |
| **W A S D** / **Arrow keys** | Move |
| **Shift** | Sprint |
| **E** | Talk to islanders / relight a beacon |
| **M** or **Tab** | Open / close the map |
| **Enter** or **Click** | Start the game |

On touch devices, use the on-screen joystick to move and the **E** and **MAP** buttons to interact.

## How to run

Open `index.html` in any modern browser — double-click the file, or serve the folder with any static server:

```sh
python3 -m http.server
# then visit http://localhost:8000
```

No build step, no install, no network connection required.

## Screenshots

![Title screen](screenshots/title.png)
![Daytime exploration in Emberfall Village](screenshots/day.png)
![Night on the Shattered Court](screenshots/night.png)
![Quest dialogue in the Blossom Garden](screenshots/quest.png)

## License

MIT — see [LICENSE](LICENSE).
