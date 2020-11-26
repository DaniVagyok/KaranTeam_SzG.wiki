# Statikus tesztelés
## Reverse enginieerig - Bináris visszafejtése

Fontos részét képezte a parser tesztelésének a bináris visszafejtése és az ebből adódó hibák keresése. 
Ehhez egy erre tervezett népszerű eszközt használtunk: a **Ghidra**-t.

### Ghidra inicializálása
Miután leszedtük a hivatalos oldalról a Ghidra forráskódját, ezután a mappában navigálva csak le kell futtatni a `./ghidraRun` futtatható állományt, aminek hatására elindul maga a program.

Ezután szükséges importálni a korábban elkészített CiffCaffParser binárisát, hogy elkezdődjön a visszafejtés.

### Futtatás
Miután lefuttatjuk az analizálást a korábban importált CiffCaffParserhez, látható, hogy a Ghidra megjeleníti azt, hogy melyik memóriacímen történt valamilyen művelet, és ehhez milyen assembly művelet tartozik.

![Ghidra analizálás](https://github.com/DaniVagyok/KaranTeam_SzG/blob/feature/parser-fuzz/res/documentation/ghidra_analyze.png)

### Control-Flow Gráf
A fenti menüsorban lévő Display Function Graph gombra kattintva megjelenik nekünk a visszafejtett kódból összerakott **Control Flow gráf**.
Ennek a segítségével láthatjuk azt, hogy a binárisban milyen vezérlési szerkezetek találhatóak, melyik memóriacímről melyikre történik hívás.

![Control Flow gráf](https://github.com/DaniVagyok/KaranTeam_SzG/blob/feature/parser-fuzz/res/documentation/ghidra_control_flow.png)

# Dinamikus tesztelés
## AFL Fuzzing

## Memory leakek keresése

Valgrind