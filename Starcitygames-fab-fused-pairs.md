# Star City Games Flesh and Blood double-sided listings

_Evidence for [mtgban/go-mtgban#1121](https://github.com/mtgban/go-mtgban/pull/1121), measured in the 2026-10-05 sweep._


SCG sells a double-sided card as one listing named "Front // Back", with a
sku that carries both collector numbers (`SGL-FAB-OMN-048_047-ENN`). The
datastore, like TCGplayer, files each face as its own printing and holds no
row for the pair, and one front shows up on several SCG products, each with a
different back. No single printing is the listing's, and neither face's price
is, so `resolveProductID` skips the listing (`fabFacesOnly`) rather than
logging a refusal for it.

A listing is skipped only when all of these hold: the name has two faces, the
sku names more than one number, the datastore has no printing of the full
"Front // Back" name, and it has one for each face by itself. The datastore
does file some fused names (`Beckoning Mistblade // Spectral Shield` at
MST003//MST158, `Embodiment of Lightning // Embodiment of Earth` at
BRI002//BRI003); those keep landing through `fabMatch`.

The 19 listings skipped on the 2026-10-05 catalog, each with the printings
its faces resolve to by name:

| sku | front | back |
|---|---|---|
| OUT-237_091 | Ponder (AZS031, DYN244, ...) | Riptide, Lurker of the Deep (OUT091, HER078) |
| MST-003_026 | Beckoning Mistblade (NUU002, ...) | Enigma (ENG001, SEN001) |
| MST-158c_047 | Spectral Shield (APR028, ...) | Zen (ZEN001) |
| MST-158c_159 | Spectral Shield (APR028, ...) | Tiger Taming Khakkara (ZEN002, ...) |
| ROS-026_162 | Embodiment of Lightning (AUR027, ...) | Runechant (1HP300, ARA028) |
| ROS-237_027 | Ponder (AZS031, ...) | Sanctuary of Aria (ARA029, ...) |
| OMN-003_095 | Aphrodias (OMN003, ...) | Oscilio, Scion of the Third Age (OMN095, HER166) |
| OMN-048_047 | Aurora, Emissary of Lightning (OMN048, HER165) | Aurora, Legacy of Tempest (OMN047, HER162) |
| OMN-048_096 | Aurora, Emissary of Lightning (OMN048, HER165) | Volzar, Meteor Storm (OMN096, GEM144) |
| OMN-202_203 | Embodiment of Lightning (AUR027, ...) | Lightning Flow (OMN203, FAB470) |
| OMN-203_227 | Lightning Flow (OMN203, FAB470) | Omens of Arcana (OMN227) |
| OMN-203_225 | Lightning Flow (OMN203, FAB470) | Ponder (AZS031, ...) |
| OMN-094_095 | Oscilio, Forked Continuum (OMN094, HER163) | Oscilio, Scion of the Third Age (OMN095, HER166) |
| OMN-049_002 | Scorpio, Comet Tail (OMN049, ...) | Zyggy (OMN002, HER164) |
| OMN-002_001 | Zyggy (OMN002, HER164) | Zyggy Starlight (OMN001, AZS001) |
| MPW-002_006 | Dawnblade, Resplendent (MPW002, ...) | Olympia (MPW006, OLA001) |
| MPW-002_005 | Dorinthea, Quicksilver Prodigy (MPW001, ...) | Zenith Blade (MPW005, AHA002) |
| MPW-007_004 | Golden Grail (MPW007, AOL002) | Hala (MPW004, HER169) |
| MPW-004_003 | Hala (MPW004, HER169) | Hala, Bladesaint of the Vow (MPW003, AHA001) |

Two double-sided listings stay refused: `MPG-H01` (Defense Counter // Seismic
Surge), whose sku names a single number, and `MPW-134_135_154_154` (Blade
Dance / Flurry // Gold / Gold), whose faces are themselves pairs.
