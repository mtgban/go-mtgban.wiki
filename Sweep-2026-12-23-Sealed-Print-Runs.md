# Sweep 2026-12-23: Yu-Gi-Oh sealed print runs, moved listings and products

_Evidence for [mtgban/go-mtgban#1921](https://github.com/mtgban/go-mtgban/pull/1921), measured in the 2026-12-23 sweep._


CardTrader and Cardmarket list a Yu-Gi-Oh sealed product once where the
catalog files it once per print run. The matcher pairs the two runs so a
1st Edition copy and an unlimited copy each land on their own product. It
read the run only as a closing `[1st Edition]` or `[Unlimited Edition]`
bracket; the catalog also writes "- 1st Edition", "- Unlimited Edition
Booster Pack", `[Unlimited]` and `[Unlimited Edition North American English]`.

Measured on the Yu-Gi-Oh datastore of 2026-12-23 (1,225 sealed products),
master against the fix, through each scraper's production path.

| | before | after |
|---|---|---|
| Print-run pairs in the datastore | 135 | 158 (the 135 unchanged) |
| CardTrader blueprints routed to both runs | 128 | 139 |
| Cardmarket products routed to both runs | 128 | 139 |
| CardTrader priced listings | 1,698 | 1,698 (3 moved, 0 gained, 0 lost) |
| Pokemon pairs (3,004 sealed products) | 18 | 18 |

## CardTrader listings moved

Each moves to the run its own `first_edition` flag states.

| Listing | Blueprint | Price (USD) | first_edition | Before | After |
|---|---|---|---|---|---|
| 479930613 | 103410 | 194.35 | yes | 164640 Zombie Madness Structure Deck - Unlimited Edition | 162470 Zombie Madness Structure Deck - 1st Edition |
| 357398734 | 104308 | 49.02 | no | 158175 Legendary Collection Kaiba Box Set [1st Edition] | 212639 Legendary Collection Kaiba Box Set [Unlimited] |
| 331945717 | 104311 | 55.49 | yes | 212640 Legendary Collection Kaiba Mega Pack [Unlimited] | 158177 Legendary Collection Kaiba Mega Pack [1st Edition] |

## Products now routed to both runs

The last two columns are TCGplayer product ids.

| CardTrader blueprint | Cardmarket id | Store name | Unlimited | 1st Edition |
|---|---|---|---|---|
| 102400 | 230040 | Magic Ruler Booster | 131076 Magic Ruler Booster Pack [Unlimited Edition North American English] | 131075 Magic Ruler Booster Pack [1st Edition North American English] |
| 102402 | 254471 | Magic Ruler Booster Box | 57173 Magic Ruler Booster Box [Unlimited Edition North American English] | 57165 Magic Ruler Booster Box [1st Edition North American English] |
| 103410 | 254257 | Structure Deck: Zombie Madness | 164640 Zombie Madness Structure Deck - Unlimited Edition | 162470 Zombie Madness Structure Deck - 1st Edition |
| 103412 | 254256 | Structure Deck: Dragon's Roar | 164642 Dragon's Roar Structure Deck - Unlimited Edition | 164641 Dragon's Roar Structure Deck - 1st Edition |
| 103461 | 254280 | GX Starter Deck 2006 | 164605 Starter Deck 2006 - Unlimited Edition | 164585 Starter Deck 2006 - 1st Edition |
| 103465 | 254262 | Structure Deck: Invincible Fortress | 164669 Invincible Fortress Structure Deck - Unlimited Edition | 164668 Invincible Fortress Structure Deck - 1st Edition |
| 103570 | 230031 | The Duelist Genesis Booster | 131692 The Duelist Genesis - Unlimited Edition Booster Pack | 131691 The Duelist Genesis - 1st Edition Booster Pack |
| 103633 | 230061 | Duelist Pack: Yugi Booster | 213409 Duelist Pack: Yugi Booster Pack [Unlimited] | 148265 Duelist Pack: Yugi Booster Pack [1st Edition] |
| 103731 | 254273 | Structure Deck: Dragunity Legion | 164653 Dragunity Legion Structure Deck - Unlimited Edition | 164652 Dragunity Legion Structure Deck - 1st Edition |
| 104308 | 315137 | Legendary Collection Kaiba | 212639 Legendary Collection Kaiba Box Set [Unlimited] | 158175 Legendary Collection Kaiba Box Set [1st Edition] |
| 104311 | 315136 | Legendary Collection Kaiba Mega Pack Booster | 212640 Legendary Collection Kaiba Mega Pack [Unlimited] | 158177 Legendary Collection Kaiba Mega Pack [1st Edition] |

Cardmarket's listings need credentials, so only its product map was compared.

## Left unpaired

- 12 of the 23 new pairs hold no store id today, so they route nothing yet.
- "Worldwide English" products with no 1st Edition twin: the region stays in
  the compared name, so a North American run never pairs with a Worldwide one.
- "Labyrinth of Nightmare - 3x9 Booster Pack" and "5D's Starter Deck 2009
  Display Box - 1st Edition", which have no twin.
- The two "(2020 Date Reprint)" Kaiba products, filed in another set.
