# Magic Corner: Cardmarket ids in image names

_Evidence for [mtgban/go-mtgban#1156](https://github.com/mtgban/go-mtgban/pull/1156), measured in the 2026-10-05 sweep._


Magic Corner names an Extras, Promos or basic land image after its Cardmarket
product, `.../plains-v2-689730.jpg`, and `imageProductID` reads that id back
to the one printing the datastore carries it on. The wording ("Plains (V.2)")
is the other witness.

The id is accepted only when the printing it names is the listing's own card,
compared by front face, and:

- the wording lands in the id's set, or
- the wording failed (unknown edition, aliasing).

The name check matters on the first branch too: the candidates come from a
substring search, so a Plains [Kaldheim] listing wearing a Snow-Covered Plains
image would otherwise land on Snow-Covered Plains.

A wording that landed in another set still beats the id: the store hangs one
product's image on another's listing (Snapcaster Mage wearing a Farewell
image). An id naming more than one printing under the name is refused, and so
is a wording refused as unsupported.

## Measured on the 2026-10-05 capture

Retail replay through `preprocess` and `Match`, 69,583 cards, tokens and
non-cards out of scope. Buylist is the separate "(V.N) on the name" change.

| | before | after |
|---|---|---|
| retail landed | 97.02% | 98.04% |
| retail silent (basic land) | 1,913 | 1,270 |
| retail refused | 161 | 96 |
| listings gained | | 708 |
| listings lost | | 0 |

Of the 828 image-derived landings new to this run, the datastore's Cardmarket
id for the landed printing equals the id in the image name, except four foil
twins of a printing that carries it (Warhammer 40,000 Swamp 310 and 312 star). Reused-image rejections
by the front-face guard: 0 before and after in this capture; rejections where
the wording landed elsewhere went 151 to 157, the six extra being basic lands
newly reaching the check (Judge Rewards V.2 Forest, Island, Mountain, Plains,
Swamp; Crimson Vow Promo Pack Plains), all still refused. Requiring the name
on the same-set branch as well moves no listing in this capture: 0 gained, 0
lost, 0 moved against the same code without it.

## Moved listings

Forty-eight basic-land keys moved: the wording had collapsed them onto one
number and the id names the right one. Four more keys are promos the store
lists on a second shelf under the same card id; their copy on the other shelf
did not change, and the one that was refused (aliasing) now lands, so per
listing they are gains. Counts are Foil and Non Foil keys.

| listing | before | after |
|---|---|---|
| Plains, Island, Mountain, Forest (V.1, V.2) [Innistrad: Midnight Hunt] | MID 380-384 | MID 268-277 |
| Plains, Island, Swamp, Mountain, Forest [Innistrad: Crimson Vow: Extras] | VOW 408-411, 277 | VOW 398-402 |
| Plains, Island, Swamp, Mountain, Forest (V.2) [Phyrexia: All Will Be One] | ONE 262-266 | ONE 267-271 |
| Plains, Swamp, Mountain, Forest (V.1) [Phyrexia: All Will Be One: Extras] | ONE 262, 264-266 | ONE 272, 274-276 |
| Plains, Island, Swamp, Forest (V.2) [Phyrexia: All Will Be One: Extras] | ONE 262-264, 266 | ONE 365-367, 369 |
| Wastes (V.1), (V.2) [Secret Lair Drop Series] | SLD 795 star | SLD 704, 705 |
| Selfless Spirit, Sleight of Hand, Karn Liberated, Memory Deluge (second shelf, not a move) | aliasing refusal | PRCQ 2, SLP 25, SCH 8, SLP 36 |

Not verifiable against Cardmarket's own product pages from here: they answer
automated requests with a Cloudflare challenge. The evidence is the id match
above.

## Known limit

1,270 retail keys, all basic lands, carry no Cardmarket id in their image and
a wording that numbers none of them, so they stay unpriced rather than guessed.
