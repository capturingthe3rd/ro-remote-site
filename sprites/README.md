# Ragnarok Sprites

Classic Ragnarok Online mob sprite PNGs used as visual accents in the RO Remote
landing page (`/index.html`). They power the hero stat stickers, feature card
mascots, the parallax drift layers, the Mac-host instance thumbnails, and the
in-phone game scene.

All sprites are 8-bit RGBA PNGs with transparency. They're rendered with
`image-rendering: pixelated;` in CSS to preserve the crispy pixel-art look at
any size.

## Inventory

| File          | Mob name | Mob ID | Size    | Used for                                |
| ------------- | -------- | ------ | ------- | --------------------------------------- |
| `poring.png`  | Poring   | 1002   | 37×36   | Hero sticker, SinX thumb, mascots       |
| `lunatic.png` | Lunatic  | 1063   | 31×28   | Hero sticker, Priest thumb, mascots     |
| `drops.png`   | Drops    | 1113   | 37×36   | Hero sticker, Bard thumb, mascots       |
| `picky.png`   | Picky    | 1049   | 15×28   | Hero sticker, pair-panel accent         |
| `fabre.png`   | Fabre    | 1007   | 36×29   | Feature card mascot, pair-panel mascot  |
| `pupa.png`    | Pupa     | 1008   | 30×38   | Feature card mascot                     |
| `chonchon.png`| Chonchon | 1011   | 32×30   | Feature card mascot, parallax drift     |

## Source

Pulled from the divine-pride.net public mob image endpoint:

```
https://static.divine-pride.net/images/mobs/png/<MOB_ID>.png
```

To re-fetch all of them from a fresh checkout:

```bash
cd sprites
for id in 1002:poring 1063:lunatic 1113:drops 1049:picky 1007:fabre 1008:pupa 1011:chonchon; do
  curl -sSL -A "Mozilla/5.0" -o "${id#*:}.png" \
    "https://static.divine-pride.net/images/mobs/png/${id%:*}.png"
done
```

## Adding more sprites

1. Find the mob's ID on [divine-pride.net](https://www.divine-pride.net/) (e.g.
   Andre = 1095, Eclipse = 1093, Munak = 1026).
2. Drop a `curl` line into the loop above to fetch it.
3. Save the resulting PNG into this folder with a memorable name.
4. Reference it from `index.html` as `sprites/<name>.png`.

## Attribution

Sprites are © Gravity Co., Ltd. They're used here non-commercially for a
personal hackathon showcase that explains the RO Remote project. Not affiliated
with or endorsed by Gravity Co.
