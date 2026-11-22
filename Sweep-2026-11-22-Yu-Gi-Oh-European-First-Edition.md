# Yu-Gi-Oh European 1st Edition prints (2026-11-22 sweep)

_Evidence for [mtgban/go-mtgban#1508](https://github.com/mtgban/go-mtgban/pull/1508), measured in the 2026-11-22 sweep._


Card Game Corner sells European Yu-Gi-Oh prints (LOB, MRD, MRL, PSV, LON, SDY, SDK) in both runs. The published datastore had one European row per print, Unlimited only, so every European 1st Edition copy was skipped, and the three Serpent Night Dragon copies aliased between MRL-103 and the unlabelled MRL-E130.

datastore-gen mints every run the North American sibling sells (650 new 1st Edition rows: MRD 143, LON 105, PSV 105, MRL 103, LOB 102, SDK 46, SDY 46, none removed) and labels every priced European print European (60 rows: MRL-E104..E130 in two runs, SDD-E x3, WC4-E x3). go-mtgban's Yu-Gi-Oh loader groups a minted print's runs by its number, so each print loads as one card.

## Before and after, per store

Base: go-mtgban master 512f9d829 on the published datastore (2026-11-21 14:43). Tip: the branch on a build of datastore-gen 6bded9e from the same frozen inputs (TCGplayer catalog 2026-11-21, YGOPRODeck 2026-11-21).

| Store | Listings | Before | After |
|---|---|---|---|
| Card Game Corner | 13,747 copies | 13,641 landed (99.23%) | 13,729 landed (99.87%); 0 lost, 0 moved |
| Cardmarket census | 70,223 products | 650 European products, no first-edition column | the same 650 gain `<set>-e###_1stedition`; unlimited column unchanged |
| CardTrader | 1,193,254 | | 0 changed landings, 251 label-only |
| TCGplayer catalog coverage | 61,090 | | 0 changed landings, 60 label-only |
| Cool Stuff Inc buylist | 9,543 | | 0 changed landings, 1 label-only |

Control: master's loader on the new datastore moves 153 Card Game Corner copies onto North American rows and refuses 8 as aliasing, so the go-mtgban change merges before the datastore publishes.

## Card Game Corner copies that change

| SKU | Shelf | Listed name | Store no. | Before | After |
|---|---|---|---|---|---|
| LOB0007 / Non Foil / First Edition / EN | Legend of Blue Eyes White Dragon ENG (LOB) | Celtic Guardian | 007 | skipped (unsupported) | `lob-e005_1stedition` |
| LOB0019 / Non Foil / First Edition / EN | Legend of Blue Eyes White Dragon ENG (LOB) | Darkfire Dragon | 019 | skipped (unsupported) | `lob-e015_1stedition` |
| LOB0053 / Non Foil / First Edition / EN | Legend of Blue Eyes White Dragon ENG (LOB) | Raigeki | 053 | skipped (unsupported) | `lob-e042_1stedition` |
| LOB0065 / Non Foil / First Edition / EN | Legend of Blue Eyes White Dragon ENG (LOB) | Gravedigger Ghoul | 065 | skipped (unsupported) | `lob-e052_1stedition` |
| LOB0101 / Non Foil / First Edition / EN | Legend of Blue Eyes White Dragon ENG (LOB) | Swords of Revealing Light | 101 | skipped (unsupported) | `lob-e081_1stedition` |
| LOB0120 / Non Foil / First Edition / EN | Legend of Blue Eyes White Dragon ENG (LOB) | Right Leg of the Forbidden One | 120 | skipped (unsupported) | `lob-e097_1stedition` |
| LOB0120 / Non Foil / First Edition / EN | Legend of Blue Eyes White Dragon ENG (LOB) | Right Leg of the Forbidden One | 120 | skipped (unsupported) | `lob-e097_1stedition` |
| LOB0121 / Non Foil / First Edition / EN | Legend of Blue Eyes White Dragon ENG (LOB) | Left Leg of the Forbidden One | 121 | skipped (unsupported) | `lob-e098_1stedition` |
| LOB0122 / Non Foil / First Edition / EN | Legend of Blue Eyes White Dragon ENG (LOB) | Right Arm of the Forbidden One | 122 | skipped (unsupported) | `lob-e099_1stedition` |
| LOB0124 / Non Foil / First Edition / EN | Legend of Blue Eyes White Dragon ENG (LOB) | Exodia the Forbidden One | 124 | skipped (unsupported) | `lob-e101_1stedition` |
| LOB0125 / Non Foil / First Edition / EN | Legend of Blue Eyes White Dragon ENG (LOB) | Gaia the Dragon Champion | 125 | skipped (unsupported) | `lob-e102_1stedition` |
| LON0080 / Non Foil / First Edition / EN | Labyrinth of Nightmare ENG (LON) | Ordine Reale | 080 | skipped (unsupported) | `lon-e080_1stedition` |
| MRD0019 / Non Foil / First Edition / EN | Metal Raiders ENG (MRD) | Stregone Mascherato | 019 | skipped (unsupported) | `mrd-e019_1stedition` |
| MRD0025 / Non Foil / First Edition / EN | Metal Raiders ENG (MRD) | Sanga del Tuono | 025 | skipped (unsupported) | `mrd-e025_1stedition` |
| MRD0041 / Non Foil / First Edition / EN | Metal Raiders ENG (MRD) | Attacco Kaminari | 041 | skipped (unsupported) | `mrd-e041_1stedition` |
| MRD0060 / Non Foil / First Edition / EN | Metal Raiders ENG (MRD) | Cambiare Idea | 060 | skipped (unsupported) | `mrd-e060_1stedition` |
| MRD0071 / Non Foil / First Edition / EN | Metal Raiders ENG (MRD) | Kuriboh | 071 | skipped (unsupported) | `mrd-e071_1stedition` |
| MRD0116 / Non Foil / First Edition / EN | Metal Raiders ENG (MRD) | Strega della Foresta Nera | 116 | skipped (unsupported) | `mrd-e116_1stedition` |
| MRD0126 / Non Foil / First Edition / EN | Metal Raiders ENG (MRD) | Drago Revolver | 126 | skipped (unsupported) | `mrd-e126_1stedition` |
| MRD0128 / Non Foil / First Edition / EN | Metal Raiders ENG (MRD) | Disturbo Magico | 128 | skipped (unsupported) | `mrd-e128_1stedition` |
| MRD0129 / Non Foil / First Edition / EN | Metal Raiders ENG (MRD) | I Sette Attrezzi del Bandito | 129 | skipped (unsupported) | `mrd-e129_1stedition` |
| MRD0130 / Non Foil / First Edition / EN | Metal Raiders ENG (MRD) | Corno del Paradiso | 130 | skipped (unsupported) | `mrd-e130_1stedition` |
| MRD0138 / Non Foil / First Edition / EN | Metal Raiders ENG (MRD) | Forza Riflessa | 138 | skipped (unsupported) | `mrd-e138_1stedition` |
| MRD0143 / Non Foil / First Edition / EN | Metal Raiders ENG (MRD) | Drago Millenario | 143 | skipped (unsupported) | `mrd-e143_1stedition` |
| MRL0002 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Ascia di Distruzione | 002 | skipped (unsupported) | `mrl-e002_1stedition` |
| MRL0002 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Ascia di Distruzione | 002 | skipped (unsupported) | `mrl-e002_1stedition` |
| MRL0003 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Pendente Nero | 003 | skipped (unsupported) | `mrl-e003_1stedition` |
| MRL0006 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Cerchio Incantatore | 006 | skipped (unsupported) | `mrl-e006_1stedition` |
| MRL0012 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Maha Vailo | 012 | skipped (unsupported) | `mrl-e012_1stedition` |
| MRL0038 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Confisca | 038 | skipped (unsupported) | `mrl-e038_1stedition` |
| MRL0047 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Tifone Spaziale Mistico | 047 | skipped (unsupported) | `mrl-e047_1stedition` |
| MRL0049 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Scelta Dolorosa | 049 | skipped (unsupported) | `mrl-e049_1stedition` |
| MRL0061 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Megamorph | 061 | skipped (unsupported) | `mrl-e061_1stedition` |
| MRL0061 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Megamorph | 061 | skipped (unsupported) | `mrl-e061_1stedition` |
| MRL0073 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Teschio Evocato Toon | 073 | skipped (unsupported) | `mrl-e073_1stedition` |
| MRL0076 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Mondo Toon | 076 | skipped (unsupported) | `mrl-e076_1stedition` |
| MRL0102 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Messaggero di Pace | 102 | skipped (unsupported) | `mrl-e102_1stedition` |
| PSV0001 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Orco d'Acciaio #2 | 001 | skipped (unsupported) | `psv-e001_1stedition` |
| PSV0002 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Geedo dalle Tre Teste | 002 | skipped (unsupported) | `psv-e002_1stedition` |
| PSV0008 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Predatore delle Tombe | 008 | skipped (unsupported) | `psv-e008_1stedition` |
| PSV0012 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Richiamo del Posseduto | 012 | skipped (unsupported) | `psv-e012_1stedition` |
| PSV0013 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Libro di Salomone | 013 | skipped (unsupported) | `psv-e013_1stedition` |
| PSV0015 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Lancia Incantata | 015 | skipped (unsupported) | `psv-e015_1stedition` |
| PSV0016 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Muro a Specchio | 016 | skipped (unsupported) | `psv-e016_1stedition` |
| PSV0018 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Neve Sferzante | 018 | skipped (unsupported) | `psv-e018_1stedition` |
| PSV0019 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Vetro Corazzato | 019 | skipped (unsupported) | `psv-e019_1stedition` |
| PSV0019 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Vetro Corazzato | 019 | skipped (unsupported) | `psv-e019_1stedition` |
| PSV0021 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Sonda Mistica | 021 | skipped (unsupported) | `psv-e021_1stedition` |
| PSV0021 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Sonda Mistica | 021 | skipped (unsupported) | `psv-e021_1stedition` |
| PSV0022 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Metal Detector | 022 | skipped (unsupported) | `psv-e022_1stedition` |
| PSV0023 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Guaritore Divino | 023 | skipped (unsupported) | `psv-e023_1stedition` |
| PSV0027 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Regolazione della Tribù | 027 | skipped (unsupported) | `psv-e027_1stedition` |
| PSV0027 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Regolazione della Tribù | 027 | skipped (unsupported) | `psv-e027_1stedition` |
| PSV0029 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Grande Tumulto | 029 | skipped (unsupported) | `psv-e029_1stedition` |
| PSV0031 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Luce dell'Intervento | 031 | skipped (unsupported) | `psv-e031_1stedition` |
| PSV0032 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Rispetto del Gioco | 032 | skipped (unsupported) | `psv-e032_1stedition` |
| PSV0042 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Drago di Fuoco Bifronte | 042 | skipped (unsupported) | `psv-e042_1stedition` |
| PSV0043 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Soldato di Fuoco #1 | 043 | skipped (unsupported) | `psv-e043_1stedition` |
| PSV0044 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Mr Vulcano | 044 | skipped (unsupported) | `psv-e044_1stedition` |
| PSV0045 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Soldato di Fuoco #2 | 045 | skipped (unsupported) | `psv-e045_1stedition` |
| PSV0048 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Kamakiri Volante #2 | 048 | skipped (unsupported) | `psv-e048_1stedition` |
| PSV0052 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Ufficiale Goblin Minore | 052 | skipped (unsupported) | `psv-e052_1stedition` |
| PSV0054 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Attacca e Ricevi | 054 | skipped (unsupported) | `psv-e054_1stedition` |
| PSV0057 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Criceto Bubbonico | 057 | skipped (unsupported) | `psv-e057_1stedition` |
| PSV0058 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Pipistrello Oscuro | 058 | skipped (unsupported) | `psv-e058_1stedition` |
| PSV0059 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Carro Armato Oni T-34 | 059 | skipped (unsupported) | `psv-e059_1stedition` |
| PSV0060 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Marcia Inarrestabile | 060 | skipped (unsupported) | `psv-e060_1stedition` |
| PSV0065 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Pioggia Misericordiosa | 065 | skipped (unsupported) | `psv-e065_1stedition` |
| PSV0068 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Imitazione di Insetto | 068 | skipped (unsupported) | `psv-e068_1stedition` |
| PSV0072 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Radiazione Infinita | 072 | skipped (unsupported) | `psv-e072_1stedition` |
| PSV0078 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Insetto-Trapano | 078 | skipped (unsupported) | `psv-e078_1stedition` |
| PSV0079 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Guerriero degli Abissi | 079 | skipped (unsupported) | `psv-e079_1stedition` |
| PSV0080 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Scarpe Voraci | 080 | skipped (unsupported) | `psv-e080_1stedition` |
| PSV0081 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Robot Aculeo | 081 | skipped (unsupported) | `psv-e081_1stedition` |
| PSV0082 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Invito al Sonno Oscuro | 082 | skipped (unsupported) | `psv-e082_1stedition` |
| PSV0089 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Gradius | 089 | skipped (unsupported) | `psv-e089_1stedition` |
| PSV0093 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Tigre Bianca Veggente | 093 | skipped (unsupported) | `psv-e093_1stedition` |
| PSV0095 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Tarta-Isola | 095 | skipped (unsupported) | `psv-e095_1stedition` |
| PSV0096 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Indossatrice d'Ali | 096 | skipped (unsupported) | `psv-e096_1stedition` |
| PSV0097 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Soldato della Scienza | 097 | skipped (unsupported) | `psv-e097_1stedition` |
| PSV0098 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Anime dei Dimenticati | 098 | skipped (unsupported) | `psv-e098_1stedition` |
| PSV0099 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Dokuroyaiba | 099 | skipped (unsupported) | `psv-e099_1stedition` |
| PSV0102 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Barriera per Insetti | 102 | skipped (unsupported) | `psv-e102_1stedition` |
| PSV0104 / Non Foil / First Edition / EN | Pharaoh's Servant ENG (PSV) | Ordine Imperiale | 104 | skipped (unsupported) | `psv-e104_1stedition` |
| SDY0006 / Non Foil / First Edition / EN | Starter Deck: Yugi ENG (SDY) | Mago Nero | 006 | skipped (unsupported) | `sdy-e005_1stedition` |
| MRL0103 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Drago Serpente Notturno | 130 | refused (aliasing) | `mrl-e130_229418_1stedition` |
| MRL0103 / Non Foil / First Edition / EN | Spell Ruler / Magic Ruler ENG (MRL) | Drago Serpente Notturno | 130 | refused (aliasing) | `mrl-e130_229418_1stedition` |
| MRL0103 / Non Foil / Unl. / EN | Spell Ruler / Magic Ruler ENG (MRL) | Drago Serpente Notturno | 130 | refused (aliasing) | `mrl-e130_229418_unlimited` |

## Known limitation

TSC-E001..E003 (The Sacred Cards promotional cards) stay unlabelled: TCGplayer files them under VDP and no published set is coded TSC.
