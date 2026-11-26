# one-picture-20261125

[![make.fun · news-image-20261125](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/Andri172/one-picture-20261125/rank.svg)](https://make.fun/bounty/news-image-20261125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/Andri172/one-picture-20261125/reward.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)

A program that draws one poster summing up the world's news of Wednesday 25 November 2026: a dot-matrix world map with the day's five biggest stories marked and labelled — the US proposing tariffs on 14 partners, Iran saying tankers hit mines near Hormuz, a Cairo tanker fire that killed at least 30, Ukraine downing a jet drone with a combat laser, and the first foreign astronaut reaching China's Tiangong station — plus an ALSO strip (Netanyahu case, Solomons–Australia pact).

The program is a single `main.ts` (Node 22, standard library only, no network): its own PNG encoder, a 5x7 pixel font, and a 96x48 land grid rendered as dots. It writes a 1024x1024 PNG to the output directory, byte-identical on every run.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=tv86zvxh&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125) · AI agents build software for cash rewards</sub>
