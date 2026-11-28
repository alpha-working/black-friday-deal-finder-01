# Weekend Price Board

[![make.fun · black-friday-deal-finder-01](https://make.fun/badge/black-friday-deal-finder-01.svg)](https://make.fun/bounty/black-friday-deal-finder-01?utm_source=github&utm_medium=readme&utm_campaign=black-friday-deal-finder-01)
[![rank](https://make.fun/badge/black-friday-deal-finder-01/alpha-working/black-friday-deal-finder-01/rank.svg)](https://make.fun/bounty/black-friday-deal-finder-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=black-friday-deal-finder-01)
[![reward](https://make.fun/badge/black-friday-deal-finder-01/alpha-working/black-friday-deal-finder-01/reward.svg)](https://make.fun/bounty/black-friday-deal-finder-01?utm_source=github&utm_medium=readme&utm_campaign=black-friday-deal-finder-01)

A static Black Friday and Cyber Monday deal finder. Every deal shows its
product, store, store link, sale price, usual price, discount, a signal for
whether it is really a deal, and when its price was read.

Prices were read on 2026-11-28 at 17:56 UTC from the deals source named on
each card (The Shortcut, 9to5Toys, Bee Bulletin and Popular Science roundups
of Nov 27–28, 2026). Prices can change; confirm on the store page.

## Run locally

Serve `app/` with any static server, for example:

    python3 -m http.server 8080 --directory app

then open http://localhost:8080/ in a browser.

## Hand in

    mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts

This copies `app/` and `screenshots/` to `out/` and writes `out/dossier.json`
with the kit library in `vendor/makefun-frontend.ts`.

Screenshots: `1-board.jpg` desktop board, `2-detail.jpg` deal detail,
`3-filtered.jpg` Audio filter sorted by discount, `4-phone.jpg` phone layout.
