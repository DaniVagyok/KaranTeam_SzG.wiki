Az alkalmazásban a CAFF fájlokhoz egy natív c++ nyelven implementált parser készült.

## Fordítás
A fordítás egy makefile segítségével történik:
``` shell
CXX = g++
CXXFLAGS = -Wall -g
EXECUTABLE  := CiffCaffParser

$(EXECUTABLE): $(EXECUTABLE).o
	@echo "🚧 Building..."
	$(CXX) $(CXXFLAGS) -o $(EXECUTABLE) $(EXECUTABLE).o

$(EXECUTABLE).o: $(EXECUTABLE).cpp
	$(CXX) $(CXXFLAGS) -c $(EXECUTABLE).cpp

clean:
	@echo "🧹 Clearing..."
	-rm $(EXECUTABLE)
	-rm $(EXECUTABLE).o

```
Makefile futattása megegyező könyvtárban:
* **Unix (macOS, Linux)**: `make`
* **Windows**: * 

A parancs hatására két fájl generálódik ki: Egy futtatható `CiffCaffParser` állomány és egy `CiffCaffParser.o` fájl.

A generált fájlok törlése a `make clean` paranccsal lehetséges.

## Futtatás

A generált állomány futtatása a következő paranccsal lehetséges:
* **Unix (macOS, Linux)**: `chmod +x ./CiffCaffParser`
  1. `chmod +x ./CiffCaffParser`
  2. `./CiffCaffParser {CAFF fájl path} {output file neve}`, pl: `./CiffCaffParser 1.caff output`
* **Windows**:
  1. **make** letöltése a SourceForge-ról: [gnuwin32](https://sourceforge.net/projects/gnuwin32/files/make/3.81/make-3.81.exe/download?use_mirror=iweb&download=)
  2. Telepítés
  3. A **C:\Program Files (x86)\GnuWin32\bin** mappából az összes fájl másolása a Makefile-t tartalmazó mappába
  4. Parancsablak nyitása a Makefile-t tartalmazó mappában, majd **make.exe** parancs kiadása
  5. Futtatás  a következő módon: `CiffCaffParser.exe {CAFF fájl path} {output file neve};` pl: `CiffCaffParser.exe 1.caff output`

## Kimenet

Minden esetben egy `.bmp` kiterjesztésű képfájl a kimenete a parsernek.