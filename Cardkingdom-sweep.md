# Card Kingdom sweep, 2026-10-05

_Evidence for [mtgban/go-mtgban#1133](https://github.com/mtgban/go-mtgban/pull/1133), measured in the 2026-10-05 sweep._


Measured on origin/master 4a59b4b42 and the Magic datastore built
2026-10-05 19:29 (672136534 bytes), replaying CK's pricelist captured
2026-10-05 through `Preprocess` and `Match`, and the graded listing pages
captured the same day through `preprocessGraded` and `matchGraded`.

## Promo packs of a set with no stamped P-set

CK files a promo pack under the sku of its own set (`FRA-0176P`), with edition
"Promo Pack". The datastore holds no PFRA yet, so the edition alone reached
the only promo pack printings that exist, Midnight Hunt's (PMID): Deserted
Beach landed on PMID 260p at CK's $2.79 where the MID copy sells for
$9.49-13.99.

While the P-set is absent and the sku's own set exists, Preprocess now asks
for the sku's own set and number with a "Promo Pack" variation. The matcher
skips it for the missing promo tag, and the rule stops applying the day PFRA
is published. Promo-pack cards that live in the set itself (FRA 432-436)
are untouched.

Per-listing diff over 152177 products, 12 rows move and nothing else:

| CK id | sku | name | before -> after |
|---|---|---|---|
| 333964 | FRA-0116P | Tarmogoyf | refused unknown edition -> skipped |
| 333983 | FRA-0176P | Deserted Beach | landed PMID 260p -> skipped |
| 333985 | FRA-0180P | Haunted Ridge | landed PMID 263p -> skipped |
| 333986 | FRA-0185P | Overgrown Farmland | landed PMID 265p -> skipped |
| 333987 | FRA-0186P | Rockfall Vale | landed PMID 266p -> skipped |
| 333989 | FRA-0189P | Shipwreck Marsh | landed PMID 267p -> skipped |
| 334075 | FFRA-0116P | Tarmogoyf | silent unknown edition -> skipped |
| 334138 | FFRA-0176P | Deserted Beach | landed PMID 260p -> skipped |
| 334139 | FFRA-0180P | Haunted Ridge | landed PMID 263p -> skipped |
| 334140 | FFRA-0185P | Overgrown Farmland | landed PMID 265p -> skipped |
| 334141 | FFRA-0186P | Rockfall Vale | landed PMID 266p -> skipped |
| 334142 | FFRA-0189P | Shipwreck Marsh | landed PMID 267p -> skipped |

All ten landings were misprices; the two Tarmogoyf rows named no printing.
Four BIG promo packs (BIG-0003P, 0004P, 0016P, 0028P) still log an unknown
edition because the datastore carries neither BIG nor PBIG for them; that is
the same new-set gap and clears when upstream publishes it.

## Graded slabs tied between a plain printing and a Japan or headliner twin

`japanshowcase` and `headliner` are claim-only promo types: a title that does
not spell them keeps both the plain printing and the twin, and the matcher
refuses the tie. CK's graded titles always spell the Japan printing (every
slab on the page that is one says "Japan Showcase" or "JP"), and its own
pricelist names the TMT headliners "Borderless Signature Foil". The five
slabs below are priced $24.99-79.99, which a four-figure headliner cannot be.

`matchGraded` now sets aside, on an aliasing tie, the candidates whose
claim-only type the title does not spell, and answers the lone survivor. A
title that does spell it keeps the twin, so it is never taken for the plain
printing. The rule lives in this scraper because Hareruya sells the TMT 301
headliner as plain "Borderless" (550,000 JPY), where the same rule would be
wrong.

Per-listing diff over the 1004 slab listings on the captured pages (no row
lost, none moved between printings): refused 30 -> 25 (28 -> 23 in stock),
landed 963 -> 968.

| CK id | title | before -> after |
|---|---|---|
| 330363 | April O'Neil, Hacktivist (TMNT Foil (Showcase) CGC 10) | refused -> TMT 227 |
| 330369 | Donatello, Mutant Mechanic (TMNT Foil (Borderless) CGC Pristine 10) | refused -> TMT 216 |
| 330374 | Leonardo, Sewer Samurai (TMNT Foil (Borderless) CGC 10) | refused -> TMT 215 |
| 330375 | Michelangelo, Improviser (TMNT Foil (Borderless) CGC 10) | refused -> TMT 219 |
| 326713 | Meek Attack (Lorwyn Eclipsed Showcase Foil CGC 10) | refused -> ECL 319 |

## Graded slabs that name no printing

A slab title carries no collector number: the `#N` is the slab's own index, and
the product page holds only scans. The 23 in-stock slabs still refused after
the tie-break are all aliasing, each with two or more candidate printings, and
none has a digit in its title other than a set name ("2010 Core Set", "Modern
Horizons 3"). Nothing is left to try, so `scrapePage` returns on an
`AliasingError` without logging; every other refusal still logs. Kaalia of the
Vast is the clearest case: CK itself names MH3 343 and 375 both "Borderless".

| CK id | title | candidates |
|---|---|---|
| 326239 | Counterspell (Secret Lair Foil PSA 9) #9402 | 3 in SLD |
| 327025 | Dark Ritual (Secret Lair Foil PSA 10) #5692 | 2 in SLD |
| 321128 | Eldrazi Temple (Edge of Eternities Stellar Sights Borderless Foil CGC 9) #6025 | 2 in EOS |
| 314659 | Forest (2010 Core Set Foil CGC 9) #6039 | 4 in M10 |
| 318592 | Forest (Zendikar Foil CGC 8.5) #8017 | 8 in ZEN |
| 321786 | Glen Elendra Archmage (Secret Lair Foil CGC Pristine 10) #2128 | 2 in SLD |
| 323559 | Island (Universes Beyond: Fallout Foil CGC 9.5) #4285 | 2 in PIP |
| 316001 | Kaalia of the Vast (Modern Horizons 3 Borderless Foil CGC 10) #7062 | 2 in MH3 |
| 330063 | Lathliss, Dragon Queen (Secret Lair CGC 9) #7281 | 2 in SLD |
| 326989 | Lathliss, Dragon Queen (Secret Lair Foil CGC 9) #7286 | 2 in SLD |
| 331402 | Lotus Petal (Secret Lair Foil Chaos Emerald PSA 8) #3560 | 7 in SLD |
| 325111 | Mountain (Invasion Foil CGC 8.5) #6242 | 4 in INV |
| 331275 | Mountain (Odyssey Foil CGC 9) #2096 | 4 in ODY |
| 323183 | Mountain (Secret Lair Foil CGC 9.5) #5042 | 16 in SLD |
| 312820 | Mountain (Streets of New Capenna Foil CGC 9) #9012 | 4 in SNC |
| 315996 | Mountain (The Brothers' War Foil CGC 9) #6257 | 4 in BRO |
| 317660 | Plains (Collectors Ed CGC 9.5) #3183 | 3 in CED |
| 321125 | Raging Ravine (Edge of Eternities Stellar Sights Borderless Foil CGC 10) #6050 | 2 in EOS |
| 321922 | Shadowborn Apostle (Secret Lair Foil CGC 9) #7144 | 9 in SLD |
| 324425 | Sliver Legion (Secret Lair CGC Pristine 10) #7168 | 2 in SLD |
| 323411 | Spectacular Spider-Man (Spider-Man Borderless Textured Foil BGS 9.5) #5210 | 7 in SPM |
| 315977 | Swamp (March of the Machine Foil CGC 10) #9199 | 3 in MOM |
| 324725 | Swan Song (Secret Lair Foil CGC 10) #8170 | 2 in SLD |
