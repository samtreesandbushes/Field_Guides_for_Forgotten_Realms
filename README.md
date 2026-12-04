# Generative Spotter's Guide

Pick a group of living things and a place, and this page makes a spotter's guide: the species most often recorded there on [iNaturalist](https://www.inaturalist.org), each with a strip of openly licensed photos you can click through.

**Open it:** [samtreesandbushes.github.io/spotters-guide](https://samtreesandbushes.github.io/spotters-guide/). It opens on the flies of Rote Wand, Zug (Austria), from the Rote Wand residency.

**Save as PDF** prints the guide as A4 pages: three species across, with each photo's credit (choose "Save as PDF" in the print dialog). The photo showing in each strip is the one that's printed, so step through first to pick.

A guide can be shared as a link: the group and place are saved in the address, for example `#taxon=47822&place=238339`.

## How it works

One HTML file, no build step and no API key. It asks the iNaturalist API for the top 12 species in a group and place (`observations/species_counts`), then for research-grade observations of each with openly licensed photos, preferring ones from that place. Each photo shows its photographer's credit and licence as iNaturalist gives it.

## Licence and credits

Code: [MIT](LICENSE) © 2026 Sam Rees. Started as a React prototype written with ChatGPT (OpenAI); rewritten as a single page with Claude (Anthropic).

Data and photos come from iNaturalist and its observers; each photo belongs to its photographer and keeps its own licence, shown under it.
