# Saturday 28 November 2026: 40 dated stories, 11 regions, 13 drawn scenes, world map, UTC timeline & date check — KMT holds Taipei, Kunar school blast kills 10, Victoria ends 12 years of Labor

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/Galabaderihu/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/Galabaderihu/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

Entry for the make.fun bounty **“Sum up 28 November's world news in one image”**
(`news-image-20261128`, $100 in USDC, 50 paid places, ends 30 Nov 2026 00:00 UTC).

## What the image shows

A one-page newspaper front page for Saturday 28 November 2026 — “The
Saturday Globe” — with 40 dated stories across 11 regions, 13 drawn
scenes, a world map, a UTC timeline and a date check:

- **Lead — Taiwan votes** — KMT holds Taipei: Chiang Wan-an re-elected
  with 781,312 votes (53.7%) over the DPP's Puma Shen (664,586, 45.7%);
  the KMT takes 11 of 22 posts, the DPP doubles to 10 and wins Taichung;
  turnout 72.1%.
- **Lead — Kunar school blast** — A mining explosives depot beside a
  school in Asadabad kills 10 and wounds 110, 97% of them children.
- **Lead — Victoria votes** — The Liberal-National Coalition ends 12
  years of Labor; Jess Wilson, 36, becomes the first elected woman
  premier; Premier Ben Carroll concedes and loses his own seat.
- **Elsewhere today** — Moscow says it downed 1,246 drones; air strikes
  kill dozens in Myanmar; a tribunal rejects Argentina's Falklands oil
  challenge; thousands march in Tirana; a cyberattack hits Britain's
  welfare department; Black Friday online spending hits a record
  $13.1bn; Netanyahu offers a unity government; Kamchatka is struck by
  a magnitude 6.7 quake.

News checked on 29 Nov 2026 against that day's reporting.

## How it runs

```sh
python3 main.py
```

Writes `/output/entry.png` (1024×1024 PNG, under 1 MiB). The program uses
only the Python standard library, no network, and copies `asset.png`
byte-for-byte, so two runs always produce identical bytes. Before writing
anything, it parses the stored page's PNG header and trailer (signature,
IHDR dimensions, closing IEND chunk) and refuses anything outside the
1 MiB and 1024×1024 limits, then publishes through a temporary
neighbouring file renamed into place, so a reader never sees a
half-written page. The front page itself was typeset with Pillow while
this entry was being produced; the finished page is what ships here, and
no drawing step is needed when the entry runs.

## Licence

MIT — see `LICENSE`.
