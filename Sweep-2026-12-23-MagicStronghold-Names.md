# Magic Stronghold names, 2026-12-23

_Evidence for [mtgban/go-mtgban#1928](https://github.com/mtgban/go-mtgban/pull/1928), measured in the 2026-12-23 sweep._


Magic Stronghold's 2026-12-23 feed replayed through the scraper's own
`match(readListing())` for all six games, on master `332398477` and on the
branch. 12 listings changed: 11 gained, 1 moved from refused to skipped, none
lost and none moved to another printing.

| Game | Landed | Refused | Skipped |
|---|---|---|---|
| Riftbound | 1708 -> 1715 | 7 -> 0 | 0 |
| Magic | 86303 -> 86307 | 52 -> 48 | 84 -> 84 |
| Pokemon | 16954 -> 16954 | 2 -> 1 | 0 -> 1 |
| Lorcana | 2961 | 2 | 1 |
| One Piece | 3505 | 0 | 0 |
| Flesh and Blood | 2401 | 1 | 0 |

## Riftbound: a legend named by champion and epithet

The seven Radiance signature legends carry no picture id and no number. The
matcher took the champion before the comma and found several cards (or, for
Evelynn, a card of that whole name in another set). Each now lands on the
printing whose TCGplayer product has the listing's exact name.

| Listing | Before | After | TCGplayer id |
|---|---|---|---|
| Ekko, Boy Who Shattered Time (Signature) - Foil | aliasing | RAD 168* | 724638 |
| Mordekaiser, Iron Revenant (Signature) - Foil | aliasing | RAD 170* | 724651 |
| K'Sante, Pride of Nazumah (Signature) - Foil | aliasing | RAD 172* | 724650 |
| Riven, The Exile (Signature) - Foil | aliasing | RAD 173* | 724654 |
| Seraphine, Starry-Eyed Songstress (Signature) - Foil | aliasing | RAD 174* | 724655 |
| Evelynn, Agony's Embrace (Signature) - Foil | unknown variant | RAD 175* | 724642 |
| Jarvan IV, Exemplar of Demacia (Signature) - Foil | aliasing | RAD 176* | 724641 |

The epithet is taken only when it names a card in the listing's own set, so
"Ahri, Nine-Tailed Fox - Foil" in Play Promos stays on OPP 255, and the other
numberless comma-named listings (five Heartsteel signature units, the Play
Promos legends, Diana on VEN 183) land where they did. With the picture id
stripped from every pictured Riftbound listing, 147 more agree by name with
their id landing and none get worse.

## Magic: a card titled by its printed name

Two Secret Lair cards are titled by the name printed on them, which is
neither the card's name nor its flavor name. The picture's Scryfall id found
the right printing, and the name check then refused it.

| Listing | After |
|---|---|
| Doric, Nature's Warden // Doric, Owlbear Avenger (and Foil) | SLD 1241, Casal, Lurkwood Pathfinder // Casal, Pathbreaker Owlbear |
| Hawkins National Laboratory // The Upside Down (and Foil) | SLD 609, Havengul Laboratory // Havengul Mystery |

Only these two cards have an English printed name that differs from both the
name and the flavor name.

## Pokemon: a Japanese card

"Charizard EX (JP Pokemon Card Game Art Collection, #276/XY-P) - Holofoil"
is skipped quietly. Its picture's TCGplayer product, 237531, is in neither
the datastore nor the English catalog, and no Charizard EX is numbered 276.
Of the 41,242 Pokemon products in the feed it is the only one whose note
opens with "JP"; the feed's language field is blank for all of them. The
number suffix is not the key: "Charizard (Grand Prix, #143/S-P)" and
"Pikachu (Yu Nagaba, #208/S-P)" land on English rows.

## Left as it is

- Magic, 48 refusals, among them two "Secret Lair Promos" rows with no
  picture (Living End, Shoot the Sheriff): another cause.
- Pokemon, "Pokemon World Championship 2024 SEALED ... Promo Pack": a sealed
  pack on the singles shelf, still logged.
- The Riftbound cause sits in `matcher/riftbound`, which takes the champion
  of a numberless "Champion, Epithet" name before trying the epithet. Only
  this store's seven listings show it today, so the guard is in the scraper.
