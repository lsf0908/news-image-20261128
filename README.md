# Saturday 28 November 2026 — One Day of World News, One Picture

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/lsf0908/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/lsf0908/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

Entry for the [make.fun](https://make.fun/bounty/news-image-20261128) daily news-image competition `news-image-20261128`.

A deterministic program (`main.py`) draws a 1024×1024 broadsheet poster of
the verified world news of **Saturday 28 November 2026 (UTC)**:

- **15 illustrated panels** — the US disabling the blockade-runner
  *Pacific Archer* off Oman, Saudi Arabia downing a Houthi missile bound
  for Riyadh, Taiwan's 9-in-1 elections and nuclear referendum, the
  revealed sinking of a Russian corvette at Benghazi, Victoria's state
  election, the flogging of singer Parastoo Ahmadi in Iran, the Philippine
  Senate wrapping the 7.2-trillion-peso budget, India vs New Zealand in
  Christchurch, Africa's first mRNA Ebola vaccine trial in Uganda, the
  Hamas chief's son surviving a Gaza strike, Kenya's cult-leader verdict,
  Canada's Supreme Court upholding Quebec's Bill 21, the commissioning
  of Russia's Zircon-armed submarine *Perm*, the Trump asylum shutdown
  reaching the US Supreme Court, and Ukraine's claimed strike on a
  Russian rubber plant.
- **19 one-line dispatches**, a UTC timeline, a "day in numbers" band, a
  dot-matrix story locator with pins for every panel, and a date-check box
  that names what was left out as earlier news and what is still due.

Every panel carries a verification tag (CONFIRMED / REPORTED / OFFICIAL)
matching how the story was sourced on the day.

## Run it

```sh
python3 main.py            # writes /output/entry.png
ENTRY_OUT=./entry.png python3 main.py   # or choose the output path
```

Standard library + Pillow only. No network, no randomness, no clock
reads: run it twice and the PNG bytes are identical
(sha256 `78fa01eafde171d42d5526199050ca12eb5de9ebab80b6624590c2b76563d90e`
for the committed `entry.png`, 184,771 bytes).

## Sources

Reuters, AP, AFP, CNA, Al Jazeera, Focus Taiwan, GMA News, The Hindu,
WSJ, Arab News and L'Orient Today, as published on Saturday 28 Nov 2026.

## License

MIT — see `LICENSE`.
