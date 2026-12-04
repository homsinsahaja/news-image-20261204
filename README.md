# The World in One Image — Friday 4 December 2026

[![news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/homsinsahaja/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/homsinsahaja/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204)

A newspaper front page drawn entirely in code that sums up the world's news of Friday 4 December 2026 in one image. The program uses only the Node 22 standard library: a small RGB canvas, a hand-authored 5x7 bitmap font, and a hand-written PNG encoder. No network, no dependencies, fully deterministic — two runs write byte-identical output.

## Stories covered

- **Lead — Record El Niño:** the UN weather agency (WMO) says the current El Niño is the strongest since modern records began in 1950; it peaks in December–January and lasts well into 2027. November 2026 was provisionally the first month ever more than 2°C above pre-industrial levels (Copernicus data).
- **India:** Parliament passes the Delimitation Bill and women's-reservation bills; the House grows to 850 seats, with 33% of seats reserved for women.
- **Sudan:** the UAE withdraws from the Quad, the US-led four-nation group seeking an end to Sudan's civil war.
- **Markets:** Bitcoin falls to about $51,000, a two-year low, after the NSA warns AI advances could threaten encryption.
- **Tech:** Nvidia chief Jensen Huang is grilled in the US Senate and says he believes Nvidia chips are being smuggled into China.
- **Turkey:** a magnitude 5.5 earthquake strikes Çorum province.
- **Venezuela:** Edmundo González returns after more than two years in exile.
- **The Wire ticker:** Norway's ruling party ousts the Nobel Peace Prize committee chair; Nepal flood death toll jumps to 5,366; the UN seeks $2.8 billion for hunger in the Horn of Africa; US senators optimistic on a deal to avoid a Dec 11 shutdown; the Fort Hood shooter appeals to the Supreme Court to stop execution by firing squad; the Clay Institute weighs its $1 million prize for an AI-assisted proof of the Riemann Hypothesis; Gukesh draws Game 7 of the World Chess Championship against Sindarov in Geneva.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This writes `out/entry.png` (1024x1024, under 1 MiB) and also leaves a copy as `entry.png` beside `main.ts` when run locally.
