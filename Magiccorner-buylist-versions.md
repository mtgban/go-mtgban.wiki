# Magic Corner: a version written on the buylist name

_Evidence for [mtgban/go-mtgban#1156](https://github.com/mtgban/go-mtgban/pull/1156), measured in the 2026-10-05 sweep._


The buylist writes a version on the card name, `Elder Gargaroth (V.2)`, where
`preprocessBL` only read one off the edition. `preprocessBL` now splits it off
the name too, so the per-shelf mapping of V.1 and V.2 to the Prerelease and
Promo Pack printings runs for these listings.

## Measured on the 2026-10-05 capture

Buylist replay through `preprocessBL` and `Match`, 5,153 cards.

| | before | after |
|---|---|---|
| landed | 95.54% | 99.71% |
| refused | 230 | 15 |
| listings gained | | 215 |
| listings lost | | 0 |
| listings moved | | 14 |

## Moved listings

Fourteen V.2 listings on the Core 2021 and Foundations promo shelves were
priced on the plain main-set card, with no version to say otherwise. Each now
lands on the promo pack printing its shelf sells.

| listing | before | after |
|---|---|---|
| Ugin, the Spirit Dragon (V.2) [Core 2021: Promos] | M21 1 | PM21 1p |
| Discontinuity (V.2) [Core 2021: Promos] | M21 48 | PM21 48p |
| Sublime Epiphany (V.2) [Core 2021: Promos] | M21 74 | PM21 74p |
| Massacre Wurm (V.2) [Core 2021: Promos] | M21 114 | PM21 114p |
| Necromentia (V.2) [Core 2021: Promos] | M21 116 | PM21 116p |
| Vito, Thorn of the Dusk Rose (V.2) [Core 2021: Promos] | M21 127 | PM21 127p |
| Fiery Emancipation (V.2) [Core 2021: Promos] | M21 143 | PM21 143p |
| Azusa, Lost but Seeking (V.2) [Core 2021: Promos] | M21 173 | PM21 173p |
| Elder Gargaroth (V.2) [Core 2021: Promos] | M21 179 | PM21 179p |
| Heroic Intervention (V.2) [Core 2021: Promos] | M21 188 | PM21 188p |
| Chromatic Orrery (V.2) [Core 2021: Promos] | M21 228 | PM21 228p |
| High Fae Trickster (V.2) [Foundations: Promos] | FDN 40 | PFDN 40p |
| Twinflame Tyrant (V.2) [Foundations: Promos] | FDN 97 | PFDN 97p |
| Banner of Kinship (V.2) [Foundations: Promos] | FDN 127 | PFDN 127p |

The 15 listings still refused are outside this change: Secret Lair
Secretversary, Extra Life and Raining Cats and Dogs names, an Italian BRO
name, a PPKHM number, DCI basic lands, Unfinity versions and Glasspool Mimic.
