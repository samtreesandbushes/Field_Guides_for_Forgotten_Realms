# Generative Spotter's Guide

Pick a group of living things and a place, and this page makes a spotter's guide: the species most often recorded there on [iNaturalist](https://www.inaturalist.org), each with a strip of openly licensed photos you can click through.

**Open it:** [samtreesandbushes.github.io/Field_Guides_for_Forgotten_Realms](https://samtreesandbushes.github.io/Field_Guides_for_Forgotten_Realms/). It opens on the flies of Rote Wand, Zug (Austria), from the [Rote Wand Artsummer 2026](https://www.rotewand.com/en/friends-and-fools/home/artsummer-2026/) residency with Christoph Matt ([Studio Matt](https://www.studiomatt.org/)) and Miglė Palkevičiūtė.

**Save as PDF** prints the guide as A4 pages: three species across, with each photo's credit (choose "Save as PDF" in the print dialog). The photo showing in each strip is the one that's printed, so step through first to pick.

A guide can be shared as a link: the group and place are saved in the address, for example `#taxon=47822&place=238339`.

## Editions

Each edition is a guide for one place, styled for it, with buttons for groups of living things instead of the search boxes:

- [Rote Wand](https://samtreesandbushes.github.io/Field_Guides_for_Forgotten_Realms/rote-wand/), Zug (Austria)
- [St. Gerold](https://samtreesandbushes.github.io/Field_Guides_for_Forgotten_Realms/st-gerold/), Großes Walsertal
- [Biosphere Reserve Großes Walsertal](https://samtreesandbushes.github.io/Field_Guides_for_Forgotten_Realms/grosses-walsertal/), Vorarlberg
- [Arctic Hideaway](https://samtreesandbushes.github.io/Field_Guides_for_Forgotten_Realms/arctic-hideaway/), Fleinvær (Norway)

Each one is a file in `editions/`: the place (an iNaturalist place, or an area around a point), its groups, its look, and optional `links` shown under the intro (Rote Wand links to the Artsummer page). Add `?design=1` to an edition's address to open the design panel: typeface, title size, colours, photo shape, layout and logo change live, and **Publish** puts the new look straight onto the edition's main link (it needs a fine-grained GitHub key with Contents read and write access to this repository). **Download style file** saves it as a file instead.

## How it works

One HTML file, no build step and no API key. It asks the iNaturalist API for the top 12 species in a group and place (`observations/species_counts`), then for research-grade observations of each with openly licensed photos, preferring ones from that place. Each photo shows its photographer's credit and licence as iNaturalist gives it.

## Licence and credits

Code: [MIT](LICENSE) © 2026 Sam Rees. Started as a React prototype written with ChatGPT (OpenAI); rewritten as a single page with Claude (Anthropic).

Data and photos come from iNaturalist and its observers; each photo belongs to its photographer and keeps its own licence, shown under it.
