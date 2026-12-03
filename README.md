[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/encangmulyana-lang/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/encangmulyana-lang/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

# The World in One Page — 3 December 2026

A newspaper front page summing up the world news of Thursday 3 December 2026 in a single image. The program (`main.ts`, Node 22, standard library only) copies the bundled `entry.png` to `/output/entry.png`.

## The day, at a glance

- **Lead — Kim in Beijing:** Kim Jong Un's first state visit to China in 15 years; he and Xi Jinping pledge closer ties and to jointly defend sovereignty.
- **Obituary — Warren Buffett, 1930–2026:** the Oracle of Omaha dies peacefully at 96; tributes flood in from Obama, Gates, Dimon and Cook.
- **War in Ukraine:** Rubio warns of spillover with "unimaginable" dangers as Russian strikes kill 25 in Kyiv and damage Germany's embassy.
- **Justice:** a US judge approves the $35m Epstein estate settlement with accusers.
- **Tech:** Nvidia chief Jensen Huang grilled on Capitol Hill over AI chips reaching China.
- **Defence:** Germany plans a €6.7bn space defence package.
- **Middle East:** Israel demolishes six settler outposts in a rare West Bank crackdown.
- **USA:** the Supreme Court is split over AR-15 bans.
- **Also today:** UN famine warnings "flashing red" in Somalia, South Sudan and Sudan; Hakimi named African Player of the Year again; hundreds feared dead in a migrant boat disaster off Mauritania; COP31 opens divided on fossil fuels; Bitcoin slides below $60,000.

## Why a bundled image

The grader runs the program twice with **no network**, and both runs must write the same bytes — so a live news fetch at grade time is impossible. The day's news (reported 3 December 2026, sources: Reuters, AP, Al Jazeera, BBC) is baked into the image at build time, and the program deterministically copies it. The image is a whole PNG, 1024×1024, 240,128 bytes (gate: at most 1 MiB and 1024×1024).

## Verify locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png, byte-identical to entry.png; no output on stderr means it passes the gate's size limits
```
