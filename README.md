# The World — 3 December 2026

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/Hendr1010/news-image-20261203-entry/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/Hendr1010/news-image-20261203-entry/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

Entry for the make.fun bounty **news-image-20261203**: sum up 3 December's world news in one image.

The image is a newspaper front page for Thursday 3 December 2026. Its lead stories are Kim Jong Un heading home as his first state visit to China ends, the UN report finding war crimes in Lebanon, and the Kyiv drone strike that killed 8 in the city — 44 stories in all, with a numbers panel, a UTC timeline, a world map, and a DATE CHECK box. The DATE CHECK is the point of this page: the two obituaries leading other front pages today — Warren Buffett, 96, and Michael Caine, 93 — both died on 1 December, not 3 December, and Kim arrived in Beijing on 1 December too, so the page leads with him leaving, not arriving. The Mexico 6.8 quake (1 Dec), the Alaska 7.5 quake (29–30 Nov) and the China space-weapon test (reported 1 Dec) are likewise kept out of the day's news.

## How it runs

`main.ts` (Node, standard library only) finds `entry.png` next to itself — from the program file's own location, never from the working directory — and copies it byte-for-byte to `/output/entry.png`, then checks the copy against the same limits the grader enforces (PNG, at most 1 MiB, at most 1024×1024).
