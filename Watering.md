# Watering

**Water types** water growing crops, which keeps their farmland wet. Sometimes they fertilize the
crop too, as bone meal would.

Each crop can be watered once a minute (by default). Watering comes last: a worker that has
anything else to do does that first.

Pokémon never trample farmland, so a flier landing on your farm leaves it as it was.

## Levels

A higher level fertilizes more often:

| Level | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Crops it fertilizes | 10% | 20% | 30% | 40% | 50% |

Servers can change the 10% a level (`fertilize_chance_per_level`, see
[Configuration](Configuration)).

## Who can do Watering

Water types. Its level comes from its base stats (see [Work Skills](Work-Skills#work-levels)).

| # | Pokémon | Types | Base stats | Level | Why |
|---|---|---|---|---|---|
| 7 | Squirtle | Water | 314 | 1 | Water type |
| 8 | Wartortle | Water | 405 | 2 | Water type |
| 9 | Blastoise | Water | 530 | 3 | Water type |
| 54 | Psyduck | Water | 320 | 1 | Water type |
| 55 | Golduck | Water | 500 | 3 | Water type |
| 60 | Poliwag | Water | 300 | 1 | Water type |
| 61 | Poliwhirl | Water | 385 | 2 | Water type |
| 62 | Poliwrath | Water/Fighting | 510 | 3 | Water type |
| 72 | Tentacool | Water/Poison | 335 | 1 | Water type |
| 73 | Tentacruel | Water/Poison | 515 | 3 | Water type |
| 79 | Slowpoke | Water/Psychic | 315 | 1 | Water type |
| 80 | Slowbro | Water/Psychic | 490 | 3 | Water type |
| 86 | Seel | Water | 325 | 1 | Water type |
| 87 | Dewgong | Water/Ice | 475 | 3 | Water type |
| 90 | Shellder | Water | 305 | 1 | Water type |
| 91 | Cloyster | Water/Ice | 525 | 3 | Water type |
| 98 | Krabby | Water | 325 | 1 | Water type |
| 99 | Kingler | Water | 475 | 3 | Water type |
| 116 | Horsea | Water | 295 | 1 | Water type |
| 117 | Seadra | Water | 440 | 2 | Water type |
| 118 | Goldeen | Water | 320 | 1 | Water type |
| 119 | Seaking | Water | 450 | 3 | Water type |
| 120 | Staryu | Water | 340 | 1 | Water type |
| 121 | Starmie | Water/Psychic | 520 | 3 | Water type |
| 128 | Tauros (Paldea-Aqua) | Fighting/Water | 490 | 3 | Water type |
| 129 | Magikarp | Water | 200 | 1 | Water type |
| 130 | Gyarados | Water/Flying | 540 | 3 | Water type |
| 131 | Lapras | Water/Ice | 535 | 3 | Water type |
| 134 | Vaporeon | Water | 525 | 2 | Water type |
| 138 | Omanyte | Rock/Water | 355 | 2 | Water type |
| 139 | Omastar | Rock/Water | 495 | 3 | Water type |
| 140 | Kabuto | Rock/Water | 355 | 2 | Water type |
| 141 | Kabutops | Rock/Water | 495 | 3 | Water type |
| 158 | Totodile | Water | 314 | 1 | Water type |
| 159 | Croconaw | Water | 405 | 2 | Water type |
| 160 | Feraligatr | Water | 530 | 3 | Water type |
| 170 | Chinchou | Water/Electric | 330 | 1 | Water type |
| 171 | Lanturn | Water/Electric | 460 | 3 | Water type |
| 183 | Marill | Water/Fairy | 250 | 1 | Water type |
| 184 | Azumarill | Water/Fairy | 420 | 1 | Water type |
| 186 | Politoed | Water | 500 | 3 | Water type |
| 194 | Wooper | Water/Ground | 210 | 1 | Water type |
| 195 | Quagsire | Water/Ground | 430 | 2 | Water type |
| 199 | Slowking | Water/Psychic | 490 | 3 | Water type |
| 211 | Qwilfish | Water/Poison | 440 | 2 | Water type |
| 222 | Corsola | Water/Rock | 410 | 2 | Water type |
| 223 | Remoraid | Water | 300 | 1 | Water type |
| 224 | Octillery | Water | 480 | 3 | Water type |
| 226 | Mantine | Water/Flying | 485 | 3 | Water type |
| 230 | Kingdra | Water/Dragon | 540 | 3 | Water type |
| 258 | Mudkip | Water | 310 | 1 | Water type |
| 259 | Marshtomp | Water/Ground | 405 | 2 | Water type |
| 260 | Swampert | Water/Ground | 535 | 3 | Water type |
| 270 | Lotad | Water/Grass | 220 | 1 | Water type |
| 271 | Lombre | Water/Grass | 340 | 1 | Water type |
| 272 | Ludicolo | Water/Grass | 480 | 3 | Water type |
| 278 | Wingull | Water/Flying | 270 | 1 | Water type |
| 279 | Pelipper | Water/Flying | 440 | 2 | Water type |
| 283 | Surskit | Bug/Water | 269 | 1 | Water type |
| 318 | Carvanha | Water/Dark | 305 | 1 | Water type |
| 319 | Sharpedo | Water/Dark | 460 | 3 | Water type |
| 320 | Wailmer | Water | 400 | 2 | Water type |
| 321 | Wailord | Water | 500 | 3 | Water type |
| 339 | Barboach | Water/Ground | 288 | 1 | Water type |
| 340 | Whiscash | Water/Ground | 468 | 3 | Water type |
| 341 | Corphish | Water | 308 | 1 | Water type |
| 342 | Crawdaunt | Water/Dark | 468 | 3 | Water type |
| 349 | Feebas | Water | 200 | 1 | Water type |
| 350 | Milotic | Water | 540 | 3 | Water type |
| 363 | Spheal | Ice/Water | 290 | 1 | Water type |
| 364 | Sealeo | Ice/Water | 410 | 2 | Water type |
| 365 | Walrein | Ice/Water | 530 | 3 | Water type |
| 366 | Clamperl | Water | 345 | 1 | Water type |
| 367 | Huntail | Water | 485 | 3 | Water type |
| 368 | Gorebyss | Water | 485 | 3 | Water type |
| 369 | Relicanth | Water/Rock | 485 | 3 | Water type |
| 370 | Luvdisc | Water | 330 | 1 | Water type |
| 393 | Piplup | Water | 314 | 1 | Water type |
| 394 | Prinplup | Water | 405 | 2 | Water type |
| 395 | Empoleon | Water/Steel | 530 | 3 | Water type |
| 400 | Bibarel | Normal/Water | 410 | 1 | Water type |
| 418 | Buizel | Water | 330 | 1 | Water type |
| 419 | Floatzel | Water | 495 | 3 | Water type |
| 422 | Shellos | Water | 325 | 1 | Water type |
| 423 | Gastrodon | Water/Ground | 475 | 3 | Water type |
| 456 | Finneon | Water | 330 | 1 | Water type |
| 457 | Lumineon | Water | 460 | 3 | Water type |
| 458 | Mantyke | Water/Flying | 345 | 1 | Water type |
| 479 | Rotom (Wash) | Electric/Water | 520 | 3 | Water type |
| 501 | Oshawott | Water | 308 | 1 | Water type |
| 502 | Dewott | Water | 413 | 2 | Water type |
| 503 | Samurott | Water | 528 | 3 | Water type |
| 515 | Panpour | Water | 316 | 1 | Water type |
| 516 | Simipour | Water | 498 | 3 | Water type |
| 535 | Tympole | Water | 294 | 1 | Water type |
| 536 | Palpitoad | Water/Ground | 384 | 2 | Water type |
| 537 | Seismitoad | Water/Ground | 509 | 3 | Water type |
| 550 | Basculin | Water | 460 | 3 | Water type |
| 564 | Tirtouga | Water/Rock | 355 | 2 | Water type |
| 565 | Carracosta | Water/Rock | 495 | 3 | Water type |
| 580 | Ducklett | Water/Flying | 305 | 1 | Water type |
| 581 | Swanna | Water/Flying | 473 | 3 | Water type |
| 592 | Frillish | Water/Ghost | 335 | 1 | Water type |
| 593 | Jellicent | Water/Ghost | 480 | 3 | Water type |
| 594 | Alomomola | Water | 470 | 3 | Water type |
| 656 | Froakie | Water | 314 | 1 | Water type |
| 657 | Frogadier | Water | 405 | 2 | Water type |
| 658 | Greninja | Water/Dark | 530 | 3 | Water type |
| 688 | Binacle | Rock/Water | 306 | 1 | Water type |
| 689 | Barbaracle | Rock/Water | 500 | 3 | Water type |
| 690 | Skrelp | Poison/Water | 320 | 1 | Water type |
| 692 | Clauncher | Water | 330 | 1 | Water type |
| 693 | Clawitzer | Water | 500 | 3 | Water type |
| 728 | Popplio | Water | 320 | 1 | Water type |
| 729 | Brionne | Water | 420 | 2 | Water type |
| 730 | Primarina | Water/Fairy | 530 | 3 | Water type |
| 746 | Wishiwashi | Water | 175 | 1 | Water type |
| 747 | Mareanie | Poison/Water | 305 | 1 | Water type |
| 748 | Toxapex | Poison/Water | 495 | 3 | Water type |
| 751 | Dewpider | Water/Bug | 269 | 1 | Water type |
| 752 | Araquanid | Water/Bug | 454 | 3 | Water type |
| 767 | Wimpod | Bug/Water | 230 | 1 | Water type |
| 768 | Golisopod | Bug/Water | 530 | 3 | Water type |
| 771 | Pyukumuku | Water | 410 | 2 | Water type |
| 779 | Bruxish | Water/Psychic | 475 | 3 | Water type |
| 816 | Sobble | Water | 310 | 1 | Water type |
| 817 | Drizzile | Water | 420 | 2 | Water type |
| 818 | Inteleon | Water | 530 | 3 | Water type |
| 833 | Chewtle | Water | 284 | 1 | Water type |
| 834 | Drednaw | Water/Rock | 485 | 3 | Water type |
| 845 | Cramorant | Flying/Water | 475 | 3 | Water type |
| 846 | Arrokuda | Water | 280 | 1 | Water type |
| 847 | Barraskewda | Water | 490 | 3 | Water type |
| 882 | Dracovish | Water/Dragon | 505 | 3 | Water type |
| 883 | Arctovish | Water/Ice | 505 | 3 | Water type |
| 902 | Basculegion | Water/Ghost | 530 | 3 | Water type |
| 912 | Quaxly | Water | 310 | 1 | Water type |
| 913 | Quaxwell | Water | 410 | 2 | Water type |
| 914 | Quaquaval | Water/Fighting | 530 | 3 | Water type |
| 960 | Wiglett | Water | 245 | 1 | Water type |
| 961 | Wugtrio | Water | 425 | 2 | Water type |
| 963 | Finizen | Water | 315 | 1 | Water type |
| 964 | Palafin | Water | 457 | 3 | Water type |
| 976 | Veluza | Water/Psychic | 478 | 3 | Water type |
| 977 | Dondozo | Water | 530 | 3 | Water type |
| 978 | Tatsugiri | Dragon/Water | 475 | 3 | Water type |
| 1009 | Walking Wake | Water/Dragon | 590 | 4 | Water type |
