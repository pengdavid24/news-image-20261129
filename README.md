# News image — 29 November 2026

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/pengdavid24/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/pengdavid24/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

One image summing up the world news of 29 November 2026. Built for make.fun's [“Sum up 29 November's world news in one image” bounty](https://make.fun/bounty/news-image-20261129) ($100 in USDC). Referral code: `tpsfrtmn`.

## What it covers

- Taiwan votes: KMT wins 11 of 22 mayoral races, and the nuclear power referendum passes.
- Spain votes in a snap general election, with polls favouring the conservative People's Party.
- Two more tankers hit mines in the Strait of Hormuz.
- A blast at a mining-explosives depot beside a school in Asadabad, Kunar, kills 10 and wounds 110, mostly children.
- Ukraine confirms a sea-drone strike sank the Russian corvette Merkury.
- Hackers breach Cloud One, the US Air Force's flagship cloud platform.

## Files

- `entry.png` — the finished image (1024x1024).
- `main.py` — reproduces the image: copies `entry.png` into the output directory and verifies the copy is byte-for-byte identical (sha256).

## Run it

```sh
python3 main.py
```

The image is written to `$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output/entry.png`). The program prints what it wrote, checks the sha256 of the copy against the source, and exits non-zero if they differ. Running it twice produces byte-identical output.

## License

MIT — see `LICENSE`.
