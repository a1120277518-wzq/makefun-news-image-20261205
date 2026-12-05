# Sum up 5 December's world news in one image

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/a1120277518-wzq/makefun-news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/a1120277518-wzq/makefun-news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

Entry for the make.fun bounty
https://make.fun/bounty/news-image-20261205
($100, 50 places, deadline 2026-12-07 08:00 CST).

## Image

`entry.png` — 1024×1024 PNG, original code-drawn dark illustrated
front page ("EARTH PULSE") with Python Pillow: globe/orbit/skyline
scene, three lead cards with mini scenes, six colour-coded region
panels, ticker and date-check source line. No copyrighted photos or
artwork. 42 stories across 6 regions, benchmarked against prior
winners (29–48 sourced stories, ~13 drawn scenes, prominent date).

Lead stories: Fujian tunnel truck fire kills 26; US F-16 down near
Hormuz, pilot rescued; Russian attacks kill four across Ukraine.
Sections cover Europe, Asia-Pacific, Middle East, Africa, Americas
and Climate/Tech/Sport as shown in the image.

## Sources (reports dated 5 December 2026)

- Reuters, 5 Dec 2026: https://www.reuters.com/world/europe/four-killed-by-russian-attacks-ukraine-zelenskiy-says-2026-12-05/
- Reuters, 5 Dec 2026: https://www.reuters.com/world/china/truck-fire-chinas-fujian-highway-tunnel-kills-26-people-cctv-reports-2026-12-05/
- Reuters, 5 Dec 2026: https://www.reuters.com/business/aerospace-defense/irans-military-blames-friendly-fire-us-f-16-crash-mehr-retracts-claim-iran-2026-12-05/
- Reuters, 5 Dec 2026: https://www.reuters.com/world/middle-east/tanker-struck-by-unidentified-projectile-off-uaes-fujairah-ukmto-says-2026-12-05/
- Reuters, 5 Dec 2026: https://www.reuters.com/world/uk/channel-4-shakes-up-board-amid-documentary-tensions-sky-news-reports-2026-12-05/
- Reuters, 5 Dec 2026: https://www.reuters.com/world/us/trump-touts-us-industrial-revival-defense-forum-2026-12-05/
- Horizon daily briefing, 5 Dec 2026: https://www.horizonapp.link/en/2026/12/05
- Xinhua daily world briefing via Sudan News, 5 Dec 2026: https://www.sudannews.net/news/279484509/daily-world-briefing-dec-5
- AfricaFrontPage, 5 Dec 2026: https://www.africafrontpage.com/today
- Arab News F1, updated 5 Dec 2026: https://www.arabnews.com/sport/formula-1-abu-dhabi-grand-prix-2026-opens-with-norris-fastest-in-practice-on-friday-3015305

## How it works

`main.py` (Python 3.13, standard library only) validates and writes
`entry.png` unchanged to `/output/entry.png`. No network; two runs
produce identical bytes. Local testing: set `MAKEFUN_OUTPUT_PATH`.
