# CSI Pokemon: Nidoran(M) and Shining Fates 060 Professor's Research

_Evidence for [mtgban/go-mtgban#1359](https://github.com/mtgban/go-mtgban/pull/1359), measured in the 2026-11-01 sweep._


Replay of the 20,755-row Cool Stuff Inc Pokemon buylist through the production
path (pokemonBuylistCard), origin/master 9fcde9b56 against the fix, same harness,
same rows, 2026-10-31 datastores. Exactly three listings move.

| CSI id | Listing | Before | After |
|---|---|---|---|
| 445138 | Nidoran(M) - 55/102 [1st Edition Base Set] | refused, unknown card name | Nidoran M BSS 055 1stedition |
| 319027 | Professor's Research (Holo) - 060/072 [SWSH Shining Fates] | SHF 060 reverseholofoil | PR-1840 060 holofoil lineholo (id 239642) |
| 340325 | Professor's Research (Cosmo Holo) - 060/072 [SWSH Shining Fates] | SHF 060 reverseholofoil | PR-1840 060 holofoil cosmosholo |

Refusals on the buylist go from 14 to 13. Greavard 398541 changes route (it now
takes the cosmos step) and lands on the same PR-1840 100 cosmosholo.

## Why

- The catalog spells the card Nidoran M / Nidoran F, with no bracketed form.
  BS 055 is TCGplayer 42399 and BSS 055 is 107052 (1stedition, unlimited).
- PR-1840 060 holds two holofoils: 239642 (line holo, TCGplayer catalog
  "Professor's Research [Professor Juniper] - 060/072 (Line Holo)") and 276703
  (cosmos holo). SHF 060 (232545) has only nonfoil and reverseholofoil, so CSI's
  "Shining Fates" holo listings landed on a reverse holo that does not match.
- Nothing is wrong upstream: both are scraper-layer table rows.

## Retail risk set

Computed from the retail census (21,928 rows): PR-1840 holds 14 cosmos holos and
only Professor's Research 060 has both a line holo and a cosmos holo. The only
retail listing with a cosmos bracket that the new Deck Exclusives shelf moves is
340325, the intended correction. The two refused Nidoran(M) retail rows (155984,
445138) now land (BS 055 nonfoil, BSS 055 1stedition).
