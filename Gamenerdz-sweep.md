# Game Nerdz sweep, 2026-10-05

_Evidence for [mtgban/go-mtgban#1153](https://github.com/mtgban/go-mtgban/pull/1153), measured in the 2026-10-05 sweep._


Each rule was measured by replaying a buylist capture through `resolveProduct`
before and after, per listing. A landing was graded against the retail
`tcgplayer_productId` wherever the capture held one.

| Game | Shape | Where | Effect |
|---|---|---|---|
| Pokemon | basic energies filed with an empty number, `(74a)` lettered numbers | `pokemonUnnumbered` | 42 listings land |
| Pokemon | SM Base Set energies numbered 164-172 by the vendor | `retryPokemon`, number dropped | 15 land |
| Pokemon | energy type words, Blend/Unit, Team Flare gear, Greek letters | `pokemonRespellings`, `pokemonCatalogName` | 44 land |
| Pokemon | GameStop/Store/Cosmo/Pokemon Day labels, `[Winner]` | `pokemonLabels` | 5 land, 6 move to the winner stamp |
| Pokemon | dashed listing carrying its origin set's size | `retryPokemon`, numerator | 4 land |
| One Piece | OP09 `(Parallel)` is the manga printing; PRB-02 Shanks is the SP | `onePieceRelabels` | 4 move, $1.2k-$1.8k buy offers corrected |
| One Piece | promo leaders with no card code, kept where they land on a `LEADER` printing | `preprocessOnePieceLeader`, `landedOnLeader` | 5 land |
| Lorcana | two vendor name slips | `lorcanaRespellings` | 2 land |
| Magic | three misspellings, List origin tag with no slash, FNM colon note | tables, `magicNumber`, `magicTailSet` | 7 land |
| Magic | Salvat shelves | `preprocessMagic` | 6 refusals and 1 wrong landing skipped |

Measured on the 35,199 buylist listings of the capture, Pokemon goes from 35,028
to 35,138 landed (99.51% to 99.83%), with nothing lost.
