# Magic Corner image resolution, 2026-10-14

_Evidence for [mtgban/go-mtgban#1253](https://github.com/mtgban/go-mtgban/pull/1253), measured in the 2026-10-14 sweep._


Per-listing replay of the 2026-10-14 Magic Corner capture through the scraper's own `processEntry`, against the 2026-10-14 Magic datastore (MTGJSON 5.3.0+20261013). Base is master 8a2069de1; each row below is one more commit on the branch. Card rows only; 76,599 deduplicated listing keys.

## Totals (card rows)

| | base | head |
|---|---|---|
| landed | 98,800 | 99,939 |
| refused | 95 | 43 |
| silent (basics) | 1,615 | 498 |

Against the base: 0 lost, 1,101 moved to a different printing of the same card, 987 card listings gained, 44 token listings gained (not a target).

## Per commit

| Commit | Moved | Gained | Lost |
|---|---|---|---|
| skip the Art Series editions | 0 | 0 | 0 |
| read the incoming tag on the WAR Japanese shelf | 9 | 0 | 0 |
| resolve the Scryfall id in image names | 1,037 | 372 (+44 tokens) | 0 |
| accept an image in the wording set's promo set | 55 | 0 | 0 |
| retry a failing basic land by its image number | 0 | 614 | 0 |
| read Battlebond numbers off its images | 0 | 1 | 0 |

The Art Series skip loses nothing: the loader drops `*Art Series` sets, and the one Art Series shelf holding cards in the capture is already skipped at preprocess.

## Samples of moved listings (base number to the number the image names)

| Edition | Card | Base | Head |
|---|---|---|---|
| Edge of Eternities | Rust Harvester | EOE 159 | EOE 310 (borderless) |
| Marvel Super Heroes | Heroic Feast | MSH 172 | MSH 414 (extended art) |
| Marvel Super Heroes | Captain America's Shield | MSH 244 | MSH 317 |
| Marvel's Spider-Man | The Spot, Living Portal | SPM 153 | SPM 231 |
| The Hobbit | Stone-Giant of High Pass | HOB 113 | HOB 304 |
| Secrets of Strixhaven | Pox Plague | SOS 94 | SOS 328 (extended art) |
| Avatar: The Last Airbender Eternal | Avatar Roku, Firebender | TLE 112 | TLE 191 |
| Reality Fracture | Rockfall Vale | FRA 186 | FRA 400 (borderless) |
| Final Fantasy Commander | Terra, Herald of Hope | FIC 4 | FIC 204 |
| AFR Promos | Dancing Sword (V.3) | AFR 8 | PAFR 8a (embossed, in-store) |

Every move keeps the card name and language. All 1,037 Scryfall-id moves go from a base number to a treatment number; the 14 promo-pack moves are real, since the store carries two products with different image ids (Kavaron Harrier `_1da2a740` and `_57264a8e`) that both collapsed onto EOE 139.

## Given up

- The symmetric promo relaxation (accept the image's set when it is the wording's promo child, or the reverse) moved 2 more listings: Elder Brain (PCLB 125s to CLB 936, which was a correct fix) and Harbinger of the Tides (PORI 58s to ORI 58, wrong: one base image reused on a prerelease product). Only the promo-child direction is kept.
- An LTR Holiday Release alias to Tales of Middle-earth Commander gained 5 and lost 1 (Minas Tirith Garrison LTR 825), so it was dropped.
- 351 basic lands carry no art information and stay silent.
