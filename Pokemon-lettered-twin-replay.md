# CSI Pokemon: id-less lettered twins to PR-1938 (I11)

_Evidence for [mtgban/go-mtgban#1244](https://github.com/mtgban/go-mtgban/pull/1244), measured in the 2026-10-14 sweep._


Replay of the CSI Pokemon feeds (23036 retail + 20027 buylist) through the production path, origin/master 8a2069de1 vs branch sweep1014-I11. Landed/refused counts are identical on both sides (buylist 20000/22, retail 23033/2). 13 buylist and 7 retail rows move, all from an id-less tcgdex row to the PR-1938 printing carrying a TCGplayer id. Nothing gained, nothing lost.

## Buylist moves (product id, listing, before, after)

| id | listing | before | after |
|---|---|---|---|
| 253147 | Guzzlord-GX (Alt Art) - 63a/111 | SM04 63a (nonfoil) | PR-1938 063a (foil) |
| 249778 | Hex Maniac (Alt Art) - 75a/98 | AOR 75a (nonfoil) | PR-1938 075a (foil) |
| 249780 | Delinquent (Alt Art) - 98b/122 | BKP 98b (nonfoil) | PR-1938 098b (foil) |
| 374284 | Delinquent (Holo) - 98a/122 | BKP 98a (nonfoil) | PR-1938 098a (nonfoil) |
| 243699 | Professor Sycamore (Alt Art HOLO) - 107a/122 | BKP 107a (nonfoil) | PR-1938 107a (foil) |
| 243698 | Professor Sycamore (Alt Art) - 107a/122 | BKP 107a (nonfoil) | PR-1938 107a (nonfoil) |
| 249771 | Blacksmith (Alt Art) - 88a/106 | FLF 88a (nonfoil) | PR-1938 088a (foil) |
| 242572 | M Lucario-EX (Alt Art) - 55a/111 | FFI 55a (nonfoil) | PR-1938 055a (foil) |
| 249777 | Aegislash-EX (Alt Art) - 65a/119 | PHF 65a (nonfoil) | PR-1938 065a (foil) |
| 242573 | M Manectric-EX (Alt Art) - 24a/119 | PHF 24a (nonfoil) | PR-1938 024a (foil) |
| 249769 | Shaymin-EX (Alt Art) - 77a/108 | ROS 77a (nonfoil) | PR-1938 077a (foil) |
| 243701 | Trainers' Mail (Alt Art HOLO) - 92a/108 | ROS 92a (nonfoil) | PR-1938 092a (foil) |
| 243700 | Trainers' Mail (Alt Art) - 92a/108 | ROS 92a (nonfoil) | PR-1938 092a (nonfoil) |

## Retail moves

Seven retail rows move; six land clamped (`clamped to other finish`) because CSI's non-foil retail flag meets a holo-only PR-1938 printing, and Trainers' Mail 92a non-holo (243700) lands on PR-1938 092a 133815. Product ids: 253147, 249778, 249771, 242572, 242573, 243701, 243700.

## Other stores

Card Trader Pokemon capture (2686715 rows), Strike Zone (8376), Game Nerdz (131), Vegas Singles (1002): identical before and after.

## Upstream

17 lettered rows carry no tcgPlayerId beside a PR-1938 row that does: datastore-gen-pokemon-lettered-duplicates-2026-10-14.csv under ci-sweep/2026-10-14/upstream/. The rule is inert once they are dropped.

Harness: ci-sweep/2026-10-14/I11/ (csi.sh, others.sh, base-*, new2-*).
