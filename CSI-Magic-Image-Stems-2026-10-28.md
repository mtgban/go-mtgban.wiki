# Cool Stuff Inc Magic image stems, per-listing moves

_Evidence for [mtgban/go-mtgban#1329](https://github.com/mtgban/go-mtgban/pull/1329), measured in the 2026-10-28 sweep._


Replay of the production path over the Magic crawl tape, origin/master 66779a0a5 against the fix, with the 2026-10-28 datastore. Retail: 109453 distinct listings, 108778 landed before, 108780 after, 379 refused both, 296 silent before, 294 after. Buylist identical (48479 landed, 76 refused, 460 silent).

Exactly 10 retail keys move, nothing lost.

| Product | Card | Finish | Before | After |
|---|---|---|---|---|
| 407442 | Scrying Sheets | nonfoil | PLST CSP-149 | SLD 1606 |
| 407434 | Youthful Valkyrie | nonfoil | PLST KHM-382 | SLD 1588 |
| 407434 | Youthful Valkyrie | foil | clamped to other finish | SLD 1588 star foil |
| 348656 | Thoughtseize | nonfoil | SLD 2705 retro frame | SLD 1117 borderless |
| 348760 | Thoughtseize Foil-Etched | etched | SLD 2705 foil | SLD 1117 etched |
| 434003 | Donatello's Technique | nonfoil and foil | TMT 39 | TMT 228 showcase |
| 389387 | Copy Land | nonfoil | M3C 47 extended art | M3C 99 |
| 294955 | Island | nonfoil | skipped | DDF 78 |
| 294956 | Island | nonfoil | skipped | DDF 79 |

Causes: the Miku Winter and Junji Ito stems are not collector numbers, `TMT0228_02` and `Island_NN_EvT` carry suffixes the stem reader does not know, and CSI's two Copy Land images are swapped (M3C0047 is on the plain product, M3C0099 on the Variants one).
