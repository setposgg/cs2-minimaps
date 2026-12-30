# CS2 minimaps

All eight maps we use on [setpos.gg](https://setpos.gg), redrawn from zero, plus Overpass,
Train, Office, Italy and Vertigo. Nuke, Train and Vertigo get both floors.
Dark and light, SVG and PNG, free for whatever you want: demo viewer, stats site, overlay, guide.

<!-- generated:preview -->
![All 13 CS2 minimaps in the dark version](preview.png)
<!-- /generated:preview -->

[Download](#maps-and-downloads) · [Put a player on the map](#place-a-world-position-on-the-map) · [Credit](#credit)

## Made from scratch

These aren't traced. Not from the in-game radar, not from anybody else's map. We read the
collision out of the map files, walked a player through it, laid real matches on top, and drew
what came out. We did look at other maps to compare, there are great ones out there, but no line
in here comes from them.

Mirage in four stages, left to right: what's solid in the game, where a player fits and how high
it is there, where people actually ran, and the finished map.

![Mirage cut into four slices: collision geometry, reachable floor coloured by height, player tracks, finished minimap](making/layers.png)

### 1. Start with what's solid

Every map is a pile of triangles that stop you, 6.6 million of them over the eight maps. Some you
see, some you don't. Here's Ancient with the roofs cut off. Green is where you can walk, the red
film is invisible walls, the kind you only notice when you get stuck on one.

![3D view of Ancient's collision, walkable floor in green, invisible walls in red](making/solid-3d.png)

### 2. Walk a player through it

A player is a box, 32 units wide. We start that box at the spawns and let it walk, step, jump and
drop everywhere it can. Where it stops is the wall. So the walls on these maps are where you
actually stop, not where a texture ends.

That also gives us the height of every floor. This is A on Mirage, numbers are game units over the
lowest spot, 140 is the top of the stairs. On the finished map lighter means higher, and it's the same
scale on every map.

![Mirage A site: measured floor heights next to the finished drawing](making/heights.png)

### 3. Check it against real matches

Then we put 9.8 million player positions from recorded matches on top. This is A on Dust II. The
gap between the tracks and the walls is half a player, because a position is the middle of the body.

![Dust II A site, the drawing alone and with real player tracks over it](making/players.png)

If a track runs through a wall, the map is wrong and gets fixed. Right now about 99.98% of the
positions are fine to within one pixel. The rest is mostly people standing on the roof at Cache mid.
Overpass, Train, Office, Italy and Vertigo got the same check with public matches from the
[CS2CD dataset](https://huggingface.co/datasets/CS2CD/CS2CD.Counter-Strike_2_Cheat_Detection) (CC BY 4.0),
more than 99.8% fine there.

### 4. Measure the boxes

Every box gets its real outline, angle and height. The shade tells you what you can do with it. On
the dark maps the darkest ones you just jump on, the middle ones need a boost or another box, the lightest ones
nobody gets on.

![Boxes on Mirage A with measured heights, next to the finished drawing](making/boxes.png)

### 5. Draw it, then lay it back on the game

Raw geometry is ugly, so there's a cleanup pass, spot by spot: straight walls, real stairs, no
crumbs. After that the lines go back onto the 3D geometry to see if they still sit where they
should. Inferno B: yellow is walls, blue is boxes, orange is stairs.

![Inferno B site in 3D with the minimap's lines laid on the geometry](making/lines-3d.png)

## How to read them

- Thick line: wall. Its inner edge is the exact spot where you stop.
- Lighter floor: higher. Warm grey is outside, cool grey is under a roof.
- Thin line with a shadow on one side: a ledge you have to jump.
- Thin line with little ticks (Vertigo): no wall there, you fall off the map.
- Striped area: two routes on top of each other.
- Red is a bomb site, blue is CT spawn, yellow is T spawn, teal is water.
- Office and Italy: green is the rescue zone, the small green person is where a hostage can be.
- Tiny arrows on Nuke, Train and Vertigo: the way goes on on the other floor.

Tiny stuff is left out on purpose: kerbs, decoration, dents nobody fits in.

## What we use them for

They're on every page of [setpos.gg](https://setpos.gg): lineups, spawns, cheat sheets. Because
walls and boxes are where they are in the game, other things can sit on top, like the
[bomb damage map](https://setpos.gg/dust2/bomb-damage), which shows where you survive the bomb.

![Bomb damage on Dust II, drawn on the plain version of the map](making/bomb-damage.png)

## Maps and downloads

SVG if you want to scale it, PNG if you just need a picture. The background is transparent, so use
dark on dark and light on light. The plain SVG has one floor colour and no zones, good if you want to
paint your own stuff on it.

<!-- generated:maps -->
| Map | Preview | Dark files | Light files |
| --- | --- | --- | --- |
| [Mirage](https://setpos.gg/mirage) | <img src="maps/mirage/mirage-preview.png" width="224" alt="Mirage minimap in dark and light colours"> | [SVG](maps/mirage/mirage.svg) · [plain SVG](maps/mirage/mirage-plain.svg) · [1024 PNG](maps/mirage/mirage-1024.png) · [2048 PNG](maps/mirage/mirage-2048.png) | [SVG](maps/mirage/mirage-light.svg) · [plain SVG](maps/mirage/mirage-plain-light.svg) · [1024 PNG](maps/mirage/mirage-light-1024.png) · [2048 PNG](maps/mirage/mirage-light-2048.png) |
| [Dust II](https://setpos.gg/dust2) | <img src="maps/dust2/dust2-preview.png" width="224" alt="Dust II minimap in dark and light colours"> | [SVG](maps/dust2/dust2.svg) · [plain SVG](maps/dust2/dust2-plain.svg) · [1024 PNG](maps/dust2/dust2-1024.png) · [2048 PNG](maps/dust2/dust2-2048.png) | [SVG](maps/dust2/dust2-light.svg) · [plain SVG](maps/dust2/dust2-plain-light.svg) · [1024 PNG](maps/dust2/dust2-light-1024.png) · [2048 PNG](maps/dust2/dust2-light-2048.png) |
| [Anubis](https://setpos.gg/anubis) | <img src="maps/anubis/anubis-preview.png" width="224" alt="Anubis minimap in dark and light colours"> | [SVG](maps/anubis/anubis.svg) · [plain SVG](maps/anubis/anubis-plain.svg) · [1024 PNG](maps/anubis/anubis-1024.png) · [2048 PNG](maps/anubis/anubis-2048.png) | [SVG](maps/anubis/anubis-light.svg) · [plain SVG](maps/anubis/anubis-plain-light.svg) · [1024 PNG](maps/anubis/anubis-light-1024.png) · [2048 PNG](maps/anubis/anubis-light-2048.png) |
| [Inferno](https://setpos.gg/inferno) | <img src="maps/inferno/inferno-preview.png" width="224" alt="Inferno minimap in dark and light colours"> | [SVG](maps/inferno/inferno.svg) · [plain SVG](maps/inferno/inferno-plain.svg) · [1024 PNG](maps/inferno/inferno-1024.png) · [2048 PNG](maps/inferno/inferno-2048.png) | [SVG](maps/inferno/inferno-light.svg) · [plain SVG](maps/inferno/inferno-plain-light.svg) · [1024 PNG](maps/inferno/inferno-light-1024.png) · [2048 PNG](maps/inferno/inferno-light-2048.png) |
| [Ancient](https://setpos.gg/ancient) | <img src="maps/ancient/ancient-preview.png" width="224" alt="Ancient minimap in dark and light colours"> | [SVG](maps/ancient/ancient.svg) · [plain SVG](maps/ancient/ancient-plain.svg) · [1024 PNG](maps/ancient/ancient-1024.png) · [2048 PNG](maps/ancient/ancient-2048.png) | [SVG](maps/ancient/ancient-light.svg) · [plain SVG](maps/ancient/ancient-plain-light.svg) · [1024 PNG](maps/ancient/ancient-light-1024.png) · [2048 PNG](maps/ancient/ancient-light-2048.png) |
| [Nuke (upper)](https://setpos.gg/nuke) | <img src="maps/nuke/nuke-preview.png" width="224" alt="Nuke (upper) minimap in dark and light colours"> | [SVG](maps/nuke/nuke.svg) · [plain SVG](maps/nuke/nuke-plain.svg) · [1024 PNG](maps/nuke/nuke-1024.png) · [2048 PNG](maps/nuke/nuke-2048.png) | [SVG](maps/nuke/nuke-light.svg) · [plain SVG](maps/nuke/nuke-plain-light.svg) · [1024 PNG](maps/nuke/nuke-light-1024.png) · [2048 PNG](maps/nuke/nuke-light-2048.png) |
| [Nuke (lower)](https://setpos.gg/nuke) | <img src="maps/nuke/nuke-lower-preview.png" width="224" alt="Nuke (lower) minimap in dark and light colours"> | [SVG](maps/nuke/nuke-lower.svg) · [plain SVG](maps/nuke/nuke-lower-plain.svg) · [1024 PNG](maps/nuke/nuke-lower-1024.png) · [2048 PNG](maps/nuke/nuke-lower-2048.png) | [SVG](maps/nuke/nuke-lower-light.svg) · [plain SVG](maps/nuke/nuke-lower-plain-light.svg) · [1024 PNG](maps/nuke/nuke-lower-light-1024.png) · [2048 PNG](maps/nuke/nuke-lower-light-2048.png) |
| [Cache](https://setpos.gg/cache) | <img src="maps/cache/cache-preview.png" width="224" alt="Cache minimap in dark and light colours"> | [SVG](maps/cache/cache.svg) · [plain SVG](maps/cache/cache-plain.svg) · [1024 PNG](maps/cache/cache-1024.png) · [2048 PNG](maps/cache/cache-2048.png) | [SVG](maps/cache/cache-light.svg) · [plain SVG](maps/cache/cache-plain-light.svg) · [1024 PNG](maps/cache/cache-light-1024.png) · [2048 PNG](maps/cache/cache-light-2048.png) |
| [Cobblestone](https://setpos.gg/cobblestone/spawns) | <img src="maps/cobblestone/cobblestone-preview.png" width="224" alt="Cobblestone minimap in dark and light colours"> | [SVG](maps/cobblestone/cobblestone.svg) · [plain SVG](maps/cobblestone/cobblestone-plain.svg) · [1024 PNG](maps/cobblestone/cobblestone-1024.png) · [2048 PNG](maps/cobblestone/cobblestone-2048.png) | [SVG](maps/cobblestone/cobblestone-light.svg) · [plain SVG](maps/cobblestone/cobblestone-plain-light.svg) · [1024 PNG](maps/cobblestone/cobblestone-light-1024.png) · [2048 PNG](maps/cobblestone/cobblestone-light-2048.png) |
| Overpass | <img src="maps/overpass/overpass-preview.png" width="224" alt="Overpass minimap in dark and light colours"> | [SVG](maps/overpass/overpass.svg) · [plain SVG](maps/overpass/overpass-plain.svg) · [1024 PNG](maps/overpass/overpass-1024.png) · [2048 PNG](maps/overpass/overpass-2048.png) | [SVG](maps/overpass/overpass-light.svg) · [plain SVG](maps/overpass/overpass-plain-light.svg) · [1024 PNG](maps/overpass/overpass-light-1024.png) · [2048 PNG](maps/overpass/overpass-light-2048.png) |
| Train (upper) | <img src="maps/train/train-preview.png" width="224" alt="Train (upper) minimap in dark and light colours"> | [SVG](maps/train/train.svg) · [plain SVG](maps/train/train-plain.svg) · [1024 PNG](maps/train/train-1024.png) · [2048 PNG](maps/train/train-2048.png) | [SVG](maps/train/train-light.svg) · [plain SVG](maps/train/train-plain-light.svg) · [1024 PNG](maps/train/train-light-1024.png) · [2048 PNG](maps/train/train-light-2048.png) |
| Train (lower) | <img src="maps/train/train-lower-preview.png" width="224" alt="Train (lower) minimap in dark and light colours"> | [SVG](maps/train/train-lower.svg) · [plain SVG](maps/train/train-lower-plain.svg) · [1024 PNG](maps/train/train-lower-1024.png) · [2048 PNG](maps/train/train-lower-2048.png) | [SVG](maps/train/train-lower-light.svg) · [plain SVG](maps/train/train-lower-plain-light.svg) · [1024 PNG](maps/train/train-lower-light-1024.png) · [2048 PNG](maps/train/train-lower-light-2048.png) |
| Office | <img src="maps/office/office-preview.png" width="224" alt="Office minimap in dark and light colours"> | [SVG](maps/office/office.svg) · [plain SVG](maps/office/office-plain.svg) · [1024 PNG](maps/office/office-1024.png) · [2048 PNG](maps/office/office-2048.png) | [SVG](maps/office/office-light.svg) · [plain SVG](maps/office/office-plain-light.svg) · [1024 PNG](maps/office/office-light-1024.png) · [2048 PNG](maps/office/office-light-2048.png) |
| Italy | <img src="maps/italy/italy-preview.png" width="224" alt="Italy minimap in dark and light colours"> | [SVG](maps/italy/italy.svg) · [plain SVG](maps/italy/italy-plain.svg) · [1024 PNG](maps/italy/italy-1024.png) · [2048 PNG](maps/italy/italy-2048.png) | [SVG](maps/italy/italy-light.svg) · [plain SVG](maps/italy/italy-plain-light.svg) · [1024 PNG](maps/italy/italy-light-1024.png) · [2048 PNG](maps/italy/italy-light-2048.png) |
| Vertigo (upper) | <img src="maps/vertigo/vertigo-preview.png" width="224" alt="Vertigo (upper) minimap in dark and light colours"> | [SVG](maps/vertigo/vertigo.svg) · [plain SVG](maps/vertigo/vertigo-plain.svg) · [1024 PNG](maps/vertigo/vertigo-1024.png) · [2048 PNG](maps/vertigo/vertigo-2048.png) | [SVG](maps/vertigo/vertigo-light.svg) · [plain SVG](maps/vertigo/vertigo-plain-light.svg) · [1024 PNG](maps/vertigo/vertigo-light-1024.png) · [2048 PNG](maps/vertigo/vertigo-light-2048.png) |
| Vertigo (lower) | <img src="maps/vertigo/vertigo-lower-preview.png" width="224" alt="Vertigo (lower) minimap in dark and light colours"> | [SVG](maps/vertigo/vertigo-lower.svg) · [plain SVG](maps/vertigo/vertigo-lower-plain.svg) · [1024 PNG](maps/vertigo/vertigo-lower-1024.png) · [2048 PNG](maps/vertigo/vertigo-lower-2048.png) | [SVG](maps/vertigo/vertigo-lower-light.svg) · [plain SVG](maps/vertigo/vertigo-lower-plain-light.svg) · [1024 PNG](maps/vertigo/vertigo-lower-light-1024.png) · [2048 PNG](maps/vertigo/vertigo-lower-light-2048.png) |
<!-- /generated:maps -->

[maps.json](maps.json) has each map's display name, calibration and relative file paths.
Its keys are the map slugs, such as `mirage` and `dust2`. The lower floors are under `nuke.lower`, `train.lower` and `vertigo.lower`.

## Place a world position on the map

Every SVG has a `0 0 1024 1024` viewBox. Calibration uses the game's world coordinates:
`posX` / `posY` are the top-left origin, and `scale` is world units per radar pixel.
The image's Y axis points down, so subtract world Y from `posY`:

```text
u = (worldX - posX) / scale
v = (posY - worldY) / scale
```

For an image displayed at `width × height`, place the point at
`(u * width / radarSize, v * height / radarSize)`, relative to the image's top-left
corner. Keep the full square image when placing markers; cropping adds another offset.
The same formula works for the 2048 px PNGs by setting width and height to 2048.
Z only matters on Nuke, Train and Vertigo: when a player's feet are below z -495 on Nuke
(`nuke.lower.belowZ`), z -50 on Train (`train.lower.belowZ`) or z 11700 on Vertigo
(`vertigo.lower.belowZ`), use the lower drawing.
Both floors share the same calibration.

JavaScript (after loading `maps.json`):

```js
function worldToImage(x, y, calibration, width = 1024, height = width) {
  const { posX, posY, scale, radarSize } = calibration;
  return {
    x: ((x - posX) / scale) * (width / radarSize),
    y: ((posY - y) / scale) * (height / radarSize)
  };
}

const maps = await (await fetch('./maps.json')).json();
const point = worldToImage(0, 0, maps.mirage.calibration);
// { x: 646, y: 342.6 }
```

Python:

```python
import json


def world_to_image(x, y, calibration, width=1024, height=None):
    if height is None:
        height = width
    return (
        (x - calibration["posX"]) / calibration["scale"]
        * width / calibration["radarSize"],
        (calibration["posY"] - y) / calibration["scale"]
        * height / calibration["radarSize"],
    )


with open("maps.json", encoding="utf-8") as source:
    maps = json.load(source)
point = world_to_image(0, 0, maps["mirage"]["calibration"])
# (646.0, 342.6)
```

## Credit

Use them for anything, including commercial work, and change them however you like.
All we ask is a credit:

```markdown
Minimaps by [setpos.gg](https://setpos.gg)
```

That's it: no licence link or change notes needed. The files are [CC BY 4.0](LICENSE), and as
the licensor we waive everything in it beyond that one credit line.

Found a mistake? Open an issue with the map name and a screenshot of the spot. These are the same
drawings setpos.gg uses, so a fix lands in both. After a big map update we can be a bit behind.

Counter-Strike 2 is a trademark of Valve Corporation. Not affiliated with Valve.
