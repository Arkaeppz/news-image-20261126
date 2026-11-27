[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/Arkaeppz/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/Arkaeppz/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

# The World in One Picture — Thursday 26 November 2026

An entry for the make.fun bounty
[Sum up 26 November's world news in one image](https://make.fun/bounty/news-image-20261126).

`main.ts` copies `entry.png` to the output directory, byte for byte.
`entry.png` (1024×1024) is a one-page broadsheet of that day's world news:
30 numbered stories across 10 regions and 12 fields — 13 illustrated
cards, each with its key figure as a banner inside the scene, plus 17
briefs that each name their source and carry a certainty letter — with a
giant day-in-numbers strip under the masthead whose every figure is backed
by a card, a UTC timeline of six verified clock times, a pinned world map
and a date-check box naming six earlier-day stories deliberately left out.
Drawn by `build_image_v8.py` from the day data in `day_ni26.py`,
cross-checked across Reuters, AP, CNN, BBC and the day's reporting:

- Drones kill two Italian technicians at a Kuwait air-defence station;
  Italy and Kuwait blame Iran, Tehran denies it and offers a joint inquiry.
- A Houthi projectile hits Aramco's Jazan refinery, killing a Nepali
  worker and halting some operations at the 400,000-bpd plant.
- Eurozone leaders pick Pablo Hernández de Cos as the next ECB president,
  the first Spaniard in the job; Lagarde steps down on 7 February.
- Thanksgiving storms cut power to about 900,000 US customers and delay
  more than 1,000 flights.
- Ebola in DR Congo passes 12,000 confirmed cases, 5,904 deaths.
- Overnight strikes in Gaza kill 9, including a Hamas deputy minister.
- EU leaders fail to agree the 2028–2034 budget after 12+ hours.
- UK net migration falls to 77,000, the lowest since 1997 outside the
  pandemic.
- A blast at Bangkok's Bangchak refinery hurts 9 and halts production.
- Kim Jong Un vows more nuclear weapons after snubbing Trump's overture.
- Gérard Depardieu is ordered to stand trial over a 2018 rape allegation.
- Exiled Venezuelan opposition leader Edmundo González will return on
  5 December; the Assembly will repeal the Simón Bolívar law.
- A wildfire burns more than 10% of Flinders Island, razing homes.

License: MIT (see `LICENSE`).

## How the image was made

The broadsheet was painted with Pillow from a table of the day's
verified stories: a masthead, a giant day-in-numbers strip, a UTC
timeline, thirteen illustrated cards, seventeen briefs, a dotted world
map with numbered pins and a date-check box. Every scene is drawn
shape by shape — radar dish, drones, refinery, storm clouds — never a
photograph or a pasted image. The layout math for every text element
was replayed by a checker script that fails if anything would wrap
past its room or clip. Two renders of the same data produce identical
bytes; the entry image here is that verified render.
