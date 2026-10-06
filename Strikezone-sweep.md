# Strike Zone sweep, 2026-10-05

_Evidence for [mtgban/go-mtgban#1141](https://github.com/mtgban/go-mtgban/pull/1141), measured in the 2026-10-05 sweep._


## Measured (production path, per listing)

Capture of every category page, replayed through `processRow` before and after,
keys being product, finish and shelf:

| game | landed before | landed after | lost | moved |
|---|---|---|---|---|
| magic | 35,862 | 35,982 | 0 | 26 |
| lorcana | 371 | 373 | 0 | 0 |
| pokemon | 4,759 | 4,764 | 0 | 0 |

The 26 moved keys are all `cardTable` corrections, 15 products across both
sides and finishes. Buylist keys landing on one uuid under two different
products fall from 25 to 10, retail from 1 to 0.

- Boseiju, Who Shelters All (2657) (Neon Yellow): SLD 2657 to 426
- Chromatic Lantern, Distant Melody, Explore, Serum Visions, Sol Ring, Sphere
  of Safety (number) (Confetti Foil): the SLD 23xx number to the confetti
  printing, 2329, 2326, 2327, 2338, 2330, 2331
- Dust Bowl (0057) (Borderless) (Galaxy Foil): EOS 57 to 147
- Kiora, Behemoth Beckoner (Rainbow Foil): SLD 532 to 1700; Mindcrank
  (Rainbow Foil): SLD 2456 to 2186
- Narset, Parter of Veils (Borderless): SLD 2397 to 1141
- The Arkenstone (Borderless): HOB 234 to 247
- The Capitoline Triad (Showcase): ACR 1 to 117
- The Mindskinner (Showcase): DSK 66 to 357; Marvin, Murderous Mimic
  (Showcase): DSK 253 to 367
