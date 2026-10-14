# Cardmarket Pokemon promo links walk diff

_Evidence for [mtgban/go-mtgban#1240](https://github.com/mtgban/go-mtgban/pull/1240), measured in the 2026-10-14 sweep._


Catalog walk of the Pokemon Cardmarket Index resolution on origin/master 8a2069de1 and on the branch, same 2026-10-14 datastores: 28505 card products, landed 27531 -> 27690 (96.583% -> 97.141%), refused 36 -> 18, twin 938 -> 797, lost 0. Columns: kind, Cardmarket product id, shelf, name, number, verdict before, uuid before, verdict after, uuid after.

## Moved (8)

The seven McDonald's holo products move from the plain row to its holofoil finish; 882202 (Gabite Staff row) moves to its Countdown Calendar printing.

```
moved	539013	McDonald's Collection 25th Anniversary	Sobble 	24	landed	024-025_232338	landed	024-025_232338_holofoil
moved	882202	Mysterious Treasures	Gabite Lv.32 	48	landed	48-123_164205	landed	048-123_153092
moved	539023	McDonald's Collection 25th Anniversary	Pikachu 	25	landed	025-025_232339	landed	025-025_232339_holofoil
moved	538973	McDonald's Collection 25th Anniversary	Piplup 	20	landed	020-025_232334	landed	020-025_232334_holofoil
moved	538953	McDonald's Collection 25th Anniversary	Totodile 	18	landed	018-025_232332	landed	018-025_232332_holofoil
moved	538963	McDonald's Collection 25th Anniversary	Mudkip 	19	landed	019-025_232333	landed	019-025_232333_holofoil
moved	538983	McDonald's Collection 25th Anniversary	Oshawott 	21	landed	021-025_232335	landed	021-025_232335_holofoil
moved	539003	McDonald's Collection 25th Anniversary	Popplio 	23	landed	023-025_232337	landed	023-025_232337_holofoil
```

## Gained (159)

```
gained	882903	Mysterious Treasures	Gabite Lv.32 	48	twin		landed	48-123_164205
gained	835797	Play! Pokémon Prize Pack Series Two	Houndoom 	BST 096	twin		landed	096-163_476051_holofoil
gained	835812	Play! Pokémon Prize Pack Series Two	Switch	SSH 183	twin		landed	183-202_476124_holofoil
gained	916463	Southeast Asia Promos	Lillie's Determination	MEG 119	refused		landed	119-132_714846
gained	538978	McDonald's Collection 25th Anniversary	Oshawott 	21	twin		landed	021-025_232335
gained	855691	Southeast Asia Promos	Wally's Compassion	MEG 132	refused		landed	132-132_702301_holofoil
gained	835802	Play! Pokémon Prize Pack Series Two	Manaphy 	BRS 041	twin		landed	041-172_489322_holofoil
gained	894245	Play! Pokémon Prize Pack Series Nine	Basic Fighting Energy	MEE 006	twin		landed	006_703869_holofoil
gained	835703	Play! Pokémon Prize Pack Series Three	Magma Basin	BRS 144	twin		landed	144-172_489354_holofoil
gained	835813	Play! Pokémon Prize Pack Series Two	Single Strike Energy	BST 141	twin		landed	141-163_476135_holofoil
gained	835712	Play! Pokémon Prize Pack Series Three	Tatsugiri 	SVI 062	twin		landed	062-198_515458_holofoil
gained	835847	Play! Pokémon Prize Pack Series One	Switch	SSH 183	twin		landed	183-202_476124_holofoil
gained	835840	Play! Pokémon Prize Pack Series One	Raihan	EVS 152	twin		landed	152-203_476110_holofoil
gained	835803	Play! Pokémon Prize Pack Series Two	Meloetta 	FST 124	twin		landed	124-264_489323_holofoil
gained	882200	Mysterious Treasures	Abomasnow Lv.40 	19	twin		landed	019-123_153083
gained	835790	Play! Pokémon Prize Pack Series Two	Crushing Hammer	SSH 159	twin		landed	159-202_476106_holofoil
gained	835810	Play! Pokémon Prize Pack Series Two	Rare Candy	SSH 180	twin		landed	180-202_476115_holofoil
gained	882224	Majestic Dawn	Piplup Lv.8 	72	twin		landed	072-100_153102
gained	782317	Play! Pokémon Prize Pack Series Five	Basic Water Energy	SVE 003	twin		landed	003_515644_holofoil
gained	894241	Play! Pokémon Prize Pack Series Nine	Basic Lightning Energy	MEE 004	twin		landed	004_703867_holofoil
gained	835800	Play! Pokémon Prize Pack Series Two	Magma Basin	BRS 144	twin		landed	144-172_489354_holofoil
gained	782327	Play! Pokémon Prize Pack Series Five	Basic Metal Energy	SVE 008	twin		landed	008_515642_holofoil
gained	833950	Battle Academy 2020	Flareon 	C44	refused		landed	sm186_219067
gained	835825	Play! Pokémon Prize Pack Series One	Drizzile 	SSH 056	twin		landed	056-202_476001_holofoil
gained	835828	Play! Pokémon Prize Pack Series One	Fog Crystal	CRE 140	twin		landed	140-198_476117_holofoil
gained	835829	Play! Pokémon Prize Pack Series One	Inteleon 	CRE 043	twin		landed	043-198_476003_holofoil
gained	782321	Play! Pokémon Prize Pack Series Five	Basic Psychic Energy	SVE 005	twin		landed	005_515643_holofoil
gained	882218	Great Encounters	Floatzel Lv.32 	37	twin		landed	037-106_153091
gained	894250	Play! Pokémon Prize Pack Series Nine	Basic Metal Energy	MEE 008	twin		landed	008_703871_holofoil
gained	916454	Southeast Asia Promos	Air Balloon	BLK 079	refused		landed	079-086_714875
gained	882220	Majestic Dawn	Glaceon Lv.46 	20	twin		landed	020-100_153093
gained	835792	Play! Pokémon Prize Pack Series Two	Elesa's Sparkle	FST 233	twin		landed	233-264_489347_holofoil
gained	538833	McDonald's Collection 25th Anniversary	Chespin 	6	twin		landed	006-025_232321_holofoil
gained	835826	Play! Pokémon Prize Pack Series One	Escape Rope	BST 125	twin		landed	125-163_476113_holofoil
gained	835806	Play! Pokémon Prize Pack Series Two	Power Tablet	FST 236	twin		landed	236-264_489336_holofoil
gained	835818	Play! Pokémon Prize Pack Series One	Aurora Energy	SSH 186	twin		landed	186-202_476131_holofoil
gained	835698	Play! Pokémon Prize Pack Series Three	Gutsy Pickaxe	ASR 145	twin		landed	145-189_515474_holofoil
gained	835787	Play! Pokémon Prize Pack Series Two	Cheryl	BST 123	twin		landed	123-163_476104_holofoil
gained	835830	Play! Pokémon Prize Pack Series One	Inteleon 	SSH 058	twin		landed	058-202_476002_holofoil
gained	539018	McDonald's Collection 25th Anniversary	Pikachu 	25	twin		landed	025-025_232339
gained	882207	Mysterious Treasures	Bronzor Lv.8 	74	twin		landed	074-123_153085
gained	894193	Play! Pokémon Prize Pack Series Nine	Zekrom ex 	BLK 034	refused		landed	034-086_704471_holofoil
gained	538843	McDonald's Collection 25th Anniversary	Rowlet 	7	twin		landed	007-025_232322_holofoil
gained	835699	Play! Pokémon Prize Pack Series Three	Hisuian Heavy Ball	ASR 146	twin		landed	146-189_515476_holofoil
gained	835788	Play! Pokémon Prize Pack Series Two	Choice Belt	BRS 135	twin		landed	135-172_489334_holofoil
gained	835707	Play! Pokémon Prize Pack Series Three	Professor's Research - Professor Sada	SVI 189	twin		landed	189-198_515582_holofoil
gained	882217	Secret Wonders	Burmy Plant Cloak Lv.10 	78	twin		landed	078-132_153087
gained	882196	Diamond & Pearl	Riolu Lv.7 	61	twin		landed	061-130_153104
gained	835693	Play! Pokémon Prize Pack Series Three	Damage Pump	LOR 156	twin		landed	156-196_515464_holofoil
gained	835805	Play! Pokémon Prize Pack Series Two	Path to the Peak	CRE 148	twin		landed	148-198_476100_holofoil
gained	835846	Play! Pokémon Prize Pack Series One	Stormy Mountains	EVS 161	twin		landed	161-203_476123_holofoil
gained	882216	Secret Wonders	Weavile Lv.30 	40	twin		landed	040-132_153110
gained	882214	Mysterious Treasures	Shinx Lv.9 	98	twin		landed	098-123_153105
gained	882215	Mysterious Treasures	Snover Lv.20 	101	twin		landed	101-123_153107
gained	833969	Battle Academy 2020	Switch	C58	refused		landed	132-149_219099
gained	835834	Play! Pokémon Prize Pack Series One	Metal Saucer	SSH 170	twin		landed	170-202_476091_holofoil
gained	835845	Play! Pokémon Prize Pack Series One	Snorlax 	VIV 131	twin		landed	131-185_476076_holofoil
gained	835821	Play! Pokémon Prize Pack Series One	Cinccino 	SSH 147	twin		landed	147-202_476082_holofoil
gained	855028	Southeast Asia Promos	Air Balloon	BLK 079	refused		landed	079-086_696170_holofoil
gained	882225	Majestic Dawn	Turtwig Lv.9 	78	twin		landed	078-100_153109
gained	359292	SM Trainer Kit: Alolan Sandslash & Alolan Ninetales	Great Ball	SUM 119	refused		landed	119-149_168220
gained	882219	Great Encounters	Buizel Lv.14 	61	twin		landed	061-106_153086
gained	882221	Majestic Dawn	Chimchar Lv.7 	57	twin		landed	057-100_153088
gained	835827	Play! Pokémon Prize Pack Series One	Flaaffy 	EVS 055	twin		landed	055-203_476011_holofoil
gained	782325	Play! Pokémon Prize Pack Series Five	Basic Darkness Energy	SVE 007	twin		landed	007_515635_holofoil
gained	894248	Play! Pokémon Prize Pack Series Nine	Basic Darkness Energy	MEE 007	twin		landed	007_703870_holofoil
gained	835798	Play! Pokémon Prize Pack Series Two	Inteleon 	CRE 043	twin		landed	043-198_476003_holofoil
gained	894243	Play! Pokémon Prize Pack Series Nine	Basic Psychic Energy	MEE 005	twin		landed	005_703868_holofoil
gained	835822	Play! Pokémon Prize Pack Series One	Cheryl	BST 123	twin		landed	123-163_476104_holofoil
gained	835783	Play! Pokémon Prize Pack Series Two	Battle VIP Pass	FST 225	twin		landed	225-264_489333_holofoil
gained	835809	Play! Pokémon Prize Pack Series Two	Rapid Strike Energy	BST 140	twin		landed	140-163_476134_holofoil
gained	835817	Play! Pokémon Prize Pack Series One	Air Balloon	SSH 156	twin		landed	156-202_476086_holofoil
gained	882205	Mysterious Treasures	Bidoof Lv.11 	73	twin		landed	073-123_153084
gained	835804	Play! Pokémon Prize Pack Series Two	Octillery 	BST 037	twin		landed	037-163_475994_holofoil
gained	538863	McDonald's Collection 25th Anniversary	Charmander 	9	twin		landed	009-025_232324_holofoil
gained	835837	Play! Pokémon Prize Pack Series One	Path to the Peak	CRE 148	twin		landed	148-198_476100_holofoil
gained	539008	McDonald's Collection 25th Anniversary	Sobble 	24	twin		landed	024-025_232338
gained	835793	Play! Pokémon Prize Pack Series Two	Flaaffy 	EVS 055	twin		landed	055-203_476011_holofoil
gained	835831	Play! Pokémon Prize Pack Series One	Level Ball	BST 129	twin		landed	129-163_476079_holofoil
gained	835807	Play! Pokémon Prize Pack Series Two	Professor's Research - Professor Rowan	BRS 147	twin		landed	147-172_489350_holofoil
gained	835816	Play! Pokémon Prize Pack Series Two	Torterra 	BRS 008	twin		landed	008-172_489328_holofoil
gained	538958	McDonald's Collection 25th Anniversary	Mudkip 	19	twin		landed	019-025_232333
gained	835811	Play! Pokémon Prize Pack Series Two	Stormy Mountains	EVS 161	twin		landed	161-203_476123_holofoil
gained	834011	Battle Academy 2020	Switch	P52	refused		landed	132-149_219165
gained	835694	Play! Pokémon Prize Pack Series Three	Dondozo 	SVI 061	twin		landed	061-198_515349_holofoil
gained	538803	McDonald's Collection 25th Anniversary	Treecko 	3	twin		landed	003-025_232318_holofoil
gained	538943	McDonald's Collection 25th Anniversary	Squirtle 	17	twin		landed	017-025_232331_holofoil
gained	538948	McDonald's Collection 25th Anniversary	Totodile 	18	twin		landed	018-025_232332
gained	835791	Play! Pokémon Prize Pack Series Two	Double Turbo Energy	BRS 151	twin		landed	151-172_489355_holofoil
gained	835784	Play! Pokémon Prize Pack Series Two	Bibarel 	BRS 121	twin		landed	121-172_489332_holofoil
gained	538853	McDonald's Collection 25th Anniversary	Grookey 	8	twin		landed	008-025_232323_holofoil
gained	835848	Play! Pokémon Prize Pack Series One	Twin Energy	RCL 174	twin		landed	174-192_476137_holofoil
gained	538923	McDonald's Collection 25th Anniversary	Litten 	15	twin		landed	015-025_232341_holofoil
gained	835710	Play! Pokémon Prize Pack Series Three	Sableye 	LOR 070	twin		landed	070-196_515452_holofoil
gained	835794	Play! Pokémon Prize Pack Series Two	Fog Crystal	CRE 140	twin		landed	140-198_476117_holofoil
gained	359322	SM Trainer Kit: Alolan Sandslash & Alolan Ninetales	Great Ball	SUM 119	refused		landed	119-149_168221
gained	835708	Play! Pokémon Prize Pack Series Three	Professor's Research - Professor Turo	SVI 190	twin		landed	190-198_515583_holofoil
gained	835815	Play! Pokémon Prize Pack Series Two	Passimian 	CRE 088	twin		landed	088-198_476038_holofoil
gained	882199	Diamond & Pearl	Stunky Lv.17 	102	twin		landed	102-130_153108
gained	359295	SM Trainer Kit: Alolan Sandslash & Alolan Ninetales	Great Ball	SUM 119	refused		landed	119-149_168220
gained	538893	McDonald's Collection 25th Anniversary	Chimchar 	12	twin		landed	012-025_232327_holofoil
gained	835836	Play! Pokémon Prize Pack Series One	Ordinary Rod	SSH 171	twin		landed	171-202_476098_holofoil
gained	538993	McDonald's Collection 25th Anniversary	Froakie 	22	twin		landed	022-025_232336_holofoil
gained	833952	Battle Academy 2020	Eevee 	C36	refused		landed	049-068_219065
gained	835820	Play! Pokémon Prize Pack Series One	Capture Energy	RCL 171	twin		landed	171-192_476132_holofoil
gained	538793	McDonald's Collection 25th Anniversary	Chikorita 	2	twin		landed	002-025_232317_holofoil
gained	835844	Play! Pokémon Prize Pack Series One	Single Strike Energy	BST 141	twin		landed	141-163_476135_holofoil
gained	882223	Majestic Dawn	Munchlax Lv.7 	68	twin		landed	068-100_153097
gained	538783	McDonald's Collection 25th Anniversary	Bulbasaur 	1	twin		landed	001-025_232316_holofoil
gained	835704	Play! Pokémon Prize Pack Series Three	Manaphy 	BRS 041	twin		landed	041-172_489322_holofoil
gained	835814	Play! Pokémon Prize Pack Series Two	Ultra Ball	BRS 150	twin		landed	150-172_489337_holofoil
gained	882201	Mysterious Treasures	Chingling Lv.6 	42	twin		landed	042-123_153089
gained	538998	McDonald's Collection 25th Anniversary	Popplio 	23	twin		landed	023-025_232337
gained	835843	Play! Pokémon Prize Pack Series One	Scoop Up Net	RCL 165	twin		landed	165-192_476122_holofoil
gained	835690	Play! Pokémon Prize Pack Series Three	Bibarel 	BRS 121	twin		landed	121-172_489332_holofoil
gained	835839	Play! Pokémon Prize Pack Series One	Quick Ball	SSH 179	twin		landed	179-202_476107_holofoil
gained	835691	Play! Pokémon Prize Pack Series Three	Boss's Orders - Cyrus	BRS 132	twin		landed	132-172_515539_holofoil
gained	538823	McDonald's Collection 25th Anniversary	Snivy 	5	twin		landed	005-025_232320_holofoil
gained	835833	Play! Pokémon Prize Pack Series One	Marnie	SSH 169	twin		landed	169-202_476085_holofoil
gained	835819	Play! Pokémon Prize Pack Series One	Boss's Orders - Lysandre	SHF 058	twin		landed	058-072_476095_holofoil
gained	916469	Southeast Asia Promos	Wally's Compassion	MEG 132	refused		landed	132-132_714870
gained	835705	Play! Pokémon Prize Pack Series Three	Mirage Gate	LOR 163	twin		landed	163-196_515480_holofoil
gained	538933	McDonald's Collection 25th Anniversary	Scorbunny 	16	twin		landed	016-025_232330_holofoil
gained	835838	Play! Pokémon Prize Pack Series One	Professor's Research - Professor Juniper	SHF 060	twin		landed	060-072_476103_holofoil
gained	882198	Diamond & Pearl	Skorupi Lv.9 	99	twin		landed	099-130_153106
gained	782315	Play! Pokémon Prize Pack Series Five	Basic Fire Energy	SVE 002	twin		landed	002_515639_holofoil
gained	882203	Mysterious Treasures	Happiny Lv.8 	52	twin		landed	052-123_153095
gained	894237	Play! Pokémon Prize Pack Series Nine	Basic Fire Energy	MEE 002	twin		landed	002_703865_holofoil
gained	835841	Play! Pokémon Prize Pack Series One	Rapid Strike Energy	BST 140	twin		landed	140-163_476134_holofoil
gained	882197	Diamond & Pearl	Glameow Lv.12 	83	twin		landed	083-130_153094
gained	359325	SM Trainer Kit: Alolan Sandslash & Alolan Ninetales	Great Ball	SUM 119	refused		landed	119-149_168221
gained	538903	McDonald's Collection 25th Anniversary	Tepig 	13	twin		landed	013-025_232328_holofoil
gained	835796	Play! Pokémon Prize Pack Series Two	Gloria	BRS 141	twin		landed	141-172_489348_holofoil
gained	835692	Play! Pokémon Prize Pack Series Three	Canceling Cologne	ASR 136	twin		landed	136-189_515463_holofoil
gained	835789	Play! Pokémon Prize Pack Series Two	Cram-o-matic	FST 229	twin		landed	229-264_489335_holofoil
gained	835808	Play! Pokémon Prize Pack Series Two	Raihan	EVS 152	twin		landed	152-203_476110_holofoil
gained	764550	Professor Program	Professor Turo's Scenario	PAR 171	refused		landed	177-182_658742_holofoil
gained	868432	Southeast Asia Promos	Lillie's Determination	MEG 119	refused		landed	119-132_681248_holofoil
gained	835799	Play! Pokémon Prize Pack Series Two	Level Ball	BST 129	twin		landed	129-163_476079_holofoil
gained	835801	Play! Pokémon Prize Pack Series Two	Malamar 	CRE 070	twin		landed	070-198_476025_holofoil
gained	538883	McDonald's Collection 25th Anniversary	Torchic 	11	twin		landed	011-025_232326_holofoil
gained	550116	Battle Academy 2020	Flareon 	C27	refused		landed	sm186_219066
gained	835824	Play! Pokémon Prize Pack Series One	Crushing Hammer	SSH 159	twin		landed	159-202_476106_holofoil
gained	550326	Battle Academy 2020	Potion	MWT	refused		landed	127-149_219188
gained	835795	Play! Pokémon Prize Pack Series Two	Fusion Strike Energy	FST 244	twin		landed	244-264_489356_holofoil
gained	835835	Play! Pokémon Prize Pack Series One	Passimian 	CRE 088	twin		landed	088-198_476038_holofoil
gained	882222	Majestic Dawn	Combee Lv.6 	59	twin		landed	059-100_153090
gained	538968	McDonald's Collection 25th Anniversary	Piplup 	20	twin		landed	020-025_232334
gained	782319	Play! Pokémon Prize Pack Series Five	Basic Lightning Energy	SVE 004	twin		landed	004_515641_holofoil
gained	782313	Play! Pokémon Prize Pack Series Five	Basic Grass Energy	SVE 001	twin		landed	001_515640_holofoil
gained	894239	Play! Pokémon Prize Pack Series Nine	Basic Water Energy	MEE 003	twin		landed	003_703866_holofoil
gained	882210	Mysterious Treasures	Kricketot Lv.9 	86	twin		landed	086-123_153096
gained	782323	Play! Pokémon Prize Pack Series Five	Basic Fighting Energy	SVE 006	twin		landed	006_515638_holofoil
gained	538813	McDonald's Collection 25th Anniversary	Turtwig 	4	twin		landed	004-025_232319_holofoil
gained	538913	McDonald's Collection 25th Anniversary	Fennekin 	14	twin		landed	014-025_232329_holofoil
gained	835832	Play! Pokémon Prize Pack Series One	Malamar 	CRE 070	twin		landed	070-198_476025_holofoil
gained	835697	Play! Pokémon Prize Pack Series Three	Feather Ball	ASR 141	twin		landed	141-189_515470_holofoil
gained	835842	Play! Pokémon Prize Pack Series One	Rare Candy	SSH 180	twin		landed	180-202_476115_holofoil
gained	538873	McDonald's Collection 25th Anniversary	Cyndaquil 	10	twin		landed	010-025_232325_holofoil
```

## Known limitation

882903 (Gabite Lv.32 V.3) lands by name on the Prerelease Staff row 164205 only because the datastore files that row as 48/124 against 48/123 for its sibling; reported in the number-typo CSV. Whether it is Staff or Prerelease is unproven.
