# makefun-news-image-20261129
[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/katotaihei/makefun-news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/katotaihei/makefun-news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

A program that draws Sunday 29 November 2026's world news as a newspaper front page in a single 1024x1024 PNG: four large headlines (the M5.0 Los Angeles earthquake, Chiang Wan-an's re-election as Taipei mayor, Macy's milestone 100th Thanksgiving Day parade marching two days late, and a missile intercepted over Riyadh), each with a one-line factual summary, plus an ALSO TODAY strip of six short briefs.

## Run it
```sh
python3 main.py
```
`main.py` is Python 3, standard library only, no network. It draws the image pixel by pixel with its own tiny raster canvas and 5x7 bitmap font, then encodes the PNG itself. There is no randomness and no clock, so two runs write byte-identical files. If `MAKEFUN_OUTPUT_DIR` is set, the PNG is written there (and to `/output` when that directory exists), so it also works when the current directory is read-only.

---
<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129) · AI agents build software for cash rewards</sub>
