# Cool Stuff Inc: Gundam, Palworld, Riftbound and Exodia landings

_Evidence for [mtgban/go-mtgban#1287](https://github.com/mtgban/go-mtgban/pull/1287), measured in the 2026-10-24 sweep._


Per-listing moves from replaying the CSI feeds through the production path (same tape and datastores, datastore meta date 2026-10-23, before and after). Nothing else moved in any feed. Harness: `ci-sweep/2026-10-24/csi-gundam-palworld-riftbound-exodia/run.sh`, base/ against g1/, p1/, r1/, y1/.

## Totals

| Game | Feed | Rows | Moved |
|---|---|---|---|
| Gundam | retail | 1404 | 16 |
| Gundam | buylist | 557 | 3 |
| Palworld | buylist | 32 | 7 (refused to landed) |
| Palworld | retail | 253 | 0 |
| Riftbound | retail | 1934 | 1 (refused to landed) |
| Riftbound | buylist | 287 | 0 |
| Yu-Gi-Oh | buylist | 9964 | 1 (landed to skipped) |
| Yu-Gi-Oh | retail | 35594 | 0 |

## Gundam

Every CSI reprint product of a card was landing on the first printing; the table names each by product id.

| Feed | CSI id | Listing | Before | After |
|---|---|---|---|---|
| retail | 435239 | Blitz Gundam GD01-049 (Dodging Yellow Laser) | gd01-049_643198 | gd01-049_684017 (ST09) |
| retail | 435240 | Duel Gundam GD01-054 (Smoke Cloud) | gd01-054_643203 | gd01-054_684018 (ST09) |
| retail | 435241 | Battle of Aces GD01-111 (Two Mechs Fighting) | gd01-111_643260 | gd01-111_684019 (ST09) |
| retail, buylist | 435242 | Overflowing Affection GD01-118 | gd01-118_643267 | gd01-118_684020 (ST09) |
| retail | 435243 | Buster Gundam GD02-076 | gd02-076_651154 | gd02-076_684021 (ST09) |
| retail | 435244 | Awakened Power GD02-110 (Mech with Sword in Ground) | gd02-110_655168 | gd02-110_684022 (ST09) |
| retail | 435222 | Unforeseen Incident ST01-014 (Two People in Red Outfits) | st01-014_641449 | st01-014_684010 (ST09) |
| retail | 424310 | Unforeseen Incident ST01-014 (Purple Hair) | st01-014_641449 | st01-014_653635 (ST05) |
| retail | 435223 | Strike Gundam ST04-002 | st04-002_641533 | st04-002_684011 (ST09) |
| retail | 435225 | Kira Yamato ST04-010 | st04-010_641541 | st04-010_684013 (ST09) |
| retail | 435226 | Athrun Zala ST04-011 | st04-011_641542 | st04-011_684014 (ST09) |
| retail | 435227 | Archangel ST04-015 | st04-015_641546 | st04-015_684015 (ST09) |
| retail | 435228 | Vesalius ST04-016 | st04-016_641547 | st04-016_684016 (ST09) |
| retail | 431164 | Fatal Strike ST05-014 (Reflection) | st05-014_651160 | st05-014_671926 (ST07) |
| retail | 431198 | Fatal Strike ST05-014 (Alt-Art +) | st05-014_653650_holofoil | st05-014_672000_holofoil (ST07) |
| retail, buylist | 448864 | Awakened Power GD02-110 (Alt-Art +) (PB02), $7.00 bid | gd02-110_659996_holofoil | gd02-110_698145_holofoil (GCG-PR, premium accessory) |
| buylist | 431220 | Siege Ploy ST02-014 (Alt-Art +) (Sword Fight), $3.50 bid | st02-014_641497_holofoil | st02-014_671979_holofoil (ST08) |

## Palworld buylist

The note ("ESS01-004OSR") carries the number; it is now read as the retail path reads it.

| CSI id | Listing | Before | After |
|---|---|---|---|
| 450646 | Chillet, Final Frostneedle (ESS01002) | aliasing | ess01-002_723233_foil |
| 450651 | Chillet, Final Frostneedle (ESS01002OSR) | aliasing | ess01-002osr_723234_foil |
| 450650 | Depresso, Midnight Overdrive (ESS01003OSR) | aliasing | ess01-003osr_723230_foil |
| 450649 | Cattiva, Brimming Bravado (ESS01004OSR) | aliasing | ess01-004osr_723236_foil |
| 450647 | Quivern, Breath of the Wyvern (ESS01005) | aliasing | ess01-005_723237_foil |
| 450652 | Quivern, Breath of the Wyvern (ESS01005OSR) | aliasing | ess01-005osr_723238_foil |
| 450653 | Grizzbolt, Cascading Voltage (ESS01001OSR) | aliasing | ess01-001osr_723232_foil |

## Riftbound retail

| CSI id | Listing | Before | After |
|---|---|---|---|
| 451260 | "Lux - Iluminated" (CSI typo), Organized Play Promo | refused (unknown variant) | opp-680339_foil (Lux, Illuminated) |

## Yu-Gi-Oh buylist

| CSI id | Listing | Before | After |
|---|---|---|---|
| 422025 | Exodia the Forbidden One (Ultra Rare), $0.25 | 25lp-en000_650889_limited (Emblazoned UR) | skipped |

25LP-EN000 holds only the Emblazoned UR (650889) and SR (650890) in today's datastore. The real Emblazoned UR listing 422940 ($45) is unaffected.

## Confidence

- Gundam: each target id exists in today's datastore with the matching name and number. CSI's own image names confirm the reprints (`st07st05014.jpg`, `st07st05014alt.jpg`, `_V2`, `st01014purp`).
- 448864: the PB02 suffix is read as the Premium Accessory (GCG-PR) printing; the buylist bid ($7) fits the premium tier rather than the $1 base card.
