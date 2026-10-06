# Unknown Event playtest cards (set UNK)

_Evidence for [mtgban/go-mtgban#1155](https://github.com/mtgban/go-mtgban/pull/1155), measured in the 2026-10-05 sweep._


MTGJSON's `UNK` holds the 528 cards of the Un-Known Event playtest
(2023). The loader skipped the set until TCGplayer began to sell it:
group 23025 "Un-Known Event Playtest Cards" now carries 434 products, and
MTGJSON files a `tcgplayerProductId` on 423 of the cards. Both
datastore-driven TCGplayer scrapers and Mana Pool resolve by id, so a card
the backend does not hold is dropped without a log line.

The set loads like any other. Four things in it needed care.

## Names that read as a real card

`Normalize` drops the punctuation that is all some puns have over the real
card, and the matcher keeps one canonical spelling per normalized name, so
an UNK card shadows the real one it puns on. Measured by matching every
printing of the datastore as name, name + edition, and name + edition +
number, before and after loading the set, these moved onto UNK cards:

| UNK card | answers for |
|---|---|
| Rampant, Growth | Rampant Growth |
| Lava, Axe | Lava Axe |
| Clear, the Mind | Clear the Mind |
| Gather, the Townsfolk | Gather the Townsfolk |
| Ransack, the Lab | Ransack the Lab (MH1), even with edition and number |
| Math is for Blockers | Math is for Blockers (Plane) (PSSC), whose suffix the prefilter strips |
| Monster Mash-Up | Monster Mashup (TMC) |
| ______ | _____ (UNH) |

They are filed as `<name> Playtest`, the way MB2's clashing cards already
are, so each stays reachable by its TCGplayer product and none answers for
the real card.

## Fast // Furious

MTGJSON gives the UNK `Fast // Furious` (CR15a) the `tcgplayerProductId`
of the Modern Horizons 2 card (240150), and TCGplayer lists no playtest
version. With both loaded, which card owned the product would depend on the
order the sets were read, so the loader drops that id from the UNK card and
Mana Pool still reaches it by its Scryfall id. The id belongs off the UNK
row, in MTGJSON.

## The same card in MB2, MBC and PUNK

Eight UNK cards are a playtest card another set already holds (Mox Poison,
Halving Season, Joven and Chandler, Artist Alley and four more). They load,
but `FilterPrintings` leaves UNK out of the candidates unless the listing
names the event. Without that, a listing wording its edition "Mystery
Booster Playtest Cards" (Hareruya) found two printings where it had found
one, and the mystery-list rule dropped both. The cards stay reachable by
product id, and by name with the edition "Unknown Event".

## Products MTGJSON has no id for

11 products of the group stay unmapped, since no UNK card carries their id
(Enole, Perfect Clone; Second City; Chic (Split Card); and so on).
Each has a candidate card by name; the ids belong in MTGJSON.

## Not changed

`isUnsupported` still refuses the edition wording "Un-Known Event
Playtest": a vendor naming the set in words is skipped, and only id-driven
scrapers see these cards.

## Measured

See the pull request for the per-listing replays.
