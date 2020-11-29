# Natív komponens leírása 🔨
A féléves feladat megoldásához készült egy natív, C++ nyelven íródott parser `.CAFF` fájlokhoz. A parser feladata alapvetően az, hogy a paraméterként kapott `.CAFF` fájlban található képek alapján egy előnézetet generáljon.

A döntés azért született C++ mellett, mert így sokkal nagyobb teret kaptunk a memóriaműveletek menedzseléséhez, mintha egy modernebb nyelvet, például Java-t vagy C#-ot használnánk.

## Parser felépítése
Alapvetően a parser egy darab `.cpp` fájlból, a `CiffCAffParser.cpp`-ből áll. 
Ebben található meg a headerektől kezdve a képpé konvertálás kódkéig minden. A `.CIFF` és `.CAFF` leírások alapján a fájl elején felvettük a szükséges `struct`-okat, amik a fájlok egyes részét reprezentálják.

``` c++
...
struct CiffHeader
{
    char magic[4];
    uint64_t header_size;
    uint64_t content_size;
    uint64_t width;
    uint64_t height;
    string caption;
    string tags;
};

struct CiffContent
{
    vector<unsigned int> pixels;
};
...
```

Ezek után található meg az a metódus, aminek a segítségével a kinyert RGB kódot tényleges képpé konvertáljuk. Ezt a megoldást az alábbi [StackOverFlows link](https://stackoverflow.com/a/30423762) alapján készítettük el.

``` c++
void generateBMP(vector<unsigned int> rgbVector, int width, int height, string outputFileName) {
    BITMAPFILEHEADER bfh;
    BITMAPINFOHEADER bih;

    unsigned short bfType = 0x4d42;
    bfh.bfReserved1 = 0;
    bfh.bfReserved2 = 0;
    bfh.bfOffBits = 0x36;

    bih.biSize = sizeof(BITMAPINFOHEADER);
    bih.biPlanes = 1;
    bih.biBitCount = 24;
    bih.biCompression = 0;
    bih.biSizeImage = 0;
    bih.biXPelsPerMeter = 5000;
    bih.biYPelsPerMeter = 5000;
    bih.biClrUsed = 0;
    bih.biClrImportant = 0;


    bfh.bfSize = 2 + sizeof(BITMAPFILEHEADER) + sizeof(BITMAPINFOHEADER) + width * height * 3;
    bih.biWidth = width;
    bih.biHeight = height;

    FILE* file;
    string fileName = outputFileName + ".bmp";

    file = fopen(fileName.c_str(), "wb");
    if (!file)
    {
        printf("Could not write file\n");
        throw;
    }
    /*Write headers*/
    fwrite(&bfType, 1, sizeof(bfType), file);
    fwrite(&bfh, 1, sizeof(bfh), file);
    fwrite(&bih, 1, sizeof(bih), file);
    /*Write bitmap*/
    for (int i = (height * width * 3) - 1; i >= 0; i = i - 3) {
        unsigned int r = rgbVector[i];
        unsigned int g = rgbVector[i - 1];
        unsigned int b = rgbVector[i - 2];
        fwrite(&r, 1, 1, file);
        fwrite(&g, 1, 1, file);
        fwrite(&b, 1, 1, file);
    }
    fclose(file);
}
```

Ezután a `.CAFF` fájlok teljes feldolgozása a `main` függvényben található.
Mivel ismerjük a fájlok felépítését, ezért a program egyszerűen sorban, byte-onként dolgozza fel az argumentumként kapott fájlt.

``` c++
...
CaffBlock caffBlock;
myfile.read((char*)&caffBlock.id, 1);
myfile.read((char*)&caffBlock.length, 8);

CaffHeader caffHeader;
myfile.read((char*)&caffHeader.magic, 4);
myfile.read((char*)&caffHeader.header_size, 8);
myfile.read((char*)&caffHeader.num_anim, 8);
...
```

Mivel a parser feladata alapvetően az, hogy egy darab előnézetet generáljon kép formájában, ezért az első ilyen talált kép után kigenerálja azt `.bmp` formában és leáll a program működése.

A parser fordításához és futtatásához futtatásához tartozó leírás [ezen a wiki oldalon](https://github.com/DaniVagyok/KaranTeam_SzG/wiki/Nat%C3%ADv-CAFF-Parser-ford%C3%ADtása-és-futtatása) található.


# Statikus tesztelés 🧪
## Reverse engineering - Bináris visszafejtése

Fontos részét képezte a parser tesztelésének a bináris visszafejtése és az ebből adódó hibák keresése. 
Ehhez egy erre tervezett népszerű eszközt használtunk: a **Ghidra**-t.

### Ghidra inicializálása
Miután leszedtük a hivatalos oldalról a Ghidra forráskódját, ezután a mappában navigálva csak le kell futtatni a `./ghidraRun` futtatható állományt, aminek hatására elindul maga a program.

Ezután szükséges importálni a korábban elkészített CiffCaffParser binárisát, hogy elkezdődjön a visszafejtés.

### Futtatás
Miután lefuttatjuk az analizálást a korábban importált CiffCaffParserhez, látható, hogy a Ghidra megjeleníti azt, hogy melyik memóriacímen történt valamilyen művelet, és ehhez milyen assembly művelet tartozik.

![Ghidra analizálás](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/ghidra_analyze.png)

### Control-Flow Gráf
A fenti menüsorban lévő Display Function Graph gombra kattintva megjelenik nekünk a visszafejtett kódból összerakott **Control Flow gráf**.
Ennek a segítségével láthatjuk azt, hogy a binárisban milyen vezérlési szerkezetek találhatóak, melyik memóriacímről melyikre történik hívás.

![Control Flow gráf](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/ghidra_control_flow.png)

# Dinamikus tesztelés 🦾
Két oldalról közelítettük meg a dinamikus tesztelést. Első körben fuzzoltuk a forráskódunkat, ami lényegében egy olyan automatizált tesztelési technika, ahol mindenféle random, nem várt, esetekben hibás bemenetekkel próbáljuk ki az alkalmazásunkat. Ennek végeredményeként kijön az, hogy milyen bemenetekre hasal ez a tesztelt szoftver és ezek alapján javítható a program működése és minősége.

## Fuzzing - AFL Fuzzer 
A fuzzolást a Google eszközével: az [AFL fuzzerrel](https://github.com/google/AFL) végeztük.

### Eszköz inicializálása

Miután letöltöttük az eszközt a hivatalos GitHub oldalról, ezután két dolgot kellett inicializálni:
1. `config.h` fájl beállítása
2. Script írása az egyszerűbb a futtatáshoz

A config fájlban egy dologhoz kellett nyúlni: a `MAX_FILE` attríbútumot kellett átállítani úgy, hogy nagyobb fájlokat is képes legyen feldolgozni, mivel alapból ez az érték 1 MB-ra van beállítva. Mivel a példaként adott fájlok ~7-8 MB-ok, ezért ezt az értéket 10 MB-ra lőttük be.

Ahhoz, hogy ne parancssorból kelljen fordítanunk a kódunkat afl-el és ezután fuzzolnunk, ezért készítetettünk egy egyszerűbb bash scriptet (`fuzz.sh`), ami egyszerre elvégzi nekünk ezt a feladatot:

``` bash
#!/bin/bash

# AFL installation path, modify as required
AFL=~/NativeComponent/CiffCaffParser-fuzz/AFL

export CC=$AFL/afl-clang
export CXX=$AFL/afl-clang++

SL=/System/Library; PL=com.apple.ReportCrash
launchctl unload -w ${SL}/LaunchAgents/${PL}.plist
sudo launchctl unload -w ${SL}/LaunchDaemons/${PL}.Root.plist

echo core | sudo tee -a /proc/sys/kernel/core_pattern

mkdir -p aflbuild \
&& cd aflbuild \
&& cmake .. \
&& make \
&& $AFL/afl-fuzz -i ../testcases -o ../findings ./CiffCaffParser @@
```

Ennek a segítségével kiexportáljuk a szükséges fájlokat az afl-el való fordításhoz, kikapcsoljuk a rendszer szintű crashek reportolását (enélkül nem fut le a parancs), majd elvégezzük a fordítást és elindítjuk a fuzzolást.
Fontos megemlíteni, hogy mivel a bemeneti paraméterünk egy fájl, ezért a futtatás végéhez hozzá kell fűznünk a **@@** részt.

### Futtatás

A fenti scripttel futtatva elindul az afl.

Alapos tesztelés céljából futni hagytuk a **10 óra 48 percig**. Az eredmény az alábbi ábrán látható:

![AFL futtatása](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/afl_run.png)

### Eredmények

Végeredményben kijött az, hogy az alkalmazásunk 98-szor crashelt el, amik 3 különböző bemenetre történt. Ezek a bemeneteket kigenerálta a `./findings` mappába `crash_1.caff`, `crash_2.caff` és `crash_3.caff` néven.

Ezután a crashelő bemenetekkel való tesztelés következett, hogy javítsunk a szoftverünk minőségén.

- **crash_1.caff**

Legelőször az első hibás bementet vettük górcső alá, ahol kiderült hogy azért crashel el az alkalmazás, mert hibásan olvassuk ki a .CAFF fájl készítőjének a hosszát.
Ezt egyszerűen javítottuk, hogy ráellenőrzünk a beolvasás elött arra, hogy helyes értéket kapunk-e:
``` c++
if (caffCredits.creator_len < innerCaffBlock.length) {
     myfile.read((char*)&caffCredits.creator[0], caffCredits.creator_len);
}
```
- **crash_2.caff**

Ehhez a bemenethez nem tudtuk reprodukálni a crasht, ezért arra a következtetésre jutottunk, hogy ez a hiba is javult az előző javítással.

- **crash_3.caff**

Ennél a bemenetnél a hibát az okozta hogy nem egyezett meg a .CAFF fájl hossza a beolvasott szélességből és hosszúságból származtatott értékkel.
Így olyan memóriacímekről akart olvasni a szoftver, ami nem volt lefoglalva.

Ennek megoldásaként beszúrtunk egy ellenőrzést a fájl generálás elejére, hogy csakis akkor kezdjen bele a műveletbe, hogyha a két említett érték megegyezik.

``` c++
void generateBMP(vector<unsigned int> rgbVector, int width, int height, string outputFileName) {
    size_t pixelCount = width * height * 3;
    if (rgbVector.size() == pixelCount) {
        .
        .
        .
    }
}
```

## Memory leakek keresése - Valgrind

Memóriaszivárgással kapcsolatos teszteléseket a széles körben elterjedt [Valgrind](https://valgrind.org)-ot használtuk.

### Eszköz inicializálása

Mivel a legújabb macOS Big Sur-el nem kompatibilis az eszköz, ezért egy **Linux Ubuntu virtuális gépen** tudtunk csak tesztelni.


Első lépésként az eszköz használatához csak le kellett töltenünk a hivatalos oldalról a forrás file-t és ki kell csomagolnunk.
A telepítéshez ki kellett adni a `./configure --prefix=/where/you/want/it/installed` parancsot utóbbit kicserélve a telepítési helyére.

### Futtatás

A telepítést követően miután az elemzendő CiffCaffParser binárisához navigálunk, le kell futtatni a `valgrind ./CiffCaffParser` parancsot ay eszköz elindításához.

Eredményül az alábbi kimenetet kapjuk:
``` terminal
==15970== Memcheck, a memory error detector
==15970== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==15970== Using Valgrind-3.13.0 and LibVEX; rerun with -h for copyright info
==15970== Command: ./CiffCaffParser
==15970== 
==15970== Syscall param openat(filename) points to unaddressable byte(s)
==15970==    at 0x54ECD9E: open (open64.c:47)
==15970==    by 0x54695F9: _IO_file_open (fileops.c:189)
==15970==    by 0x54695F9: _IO_file_fopen@@GLIBC_2.2.5 (fileops.c:281)
==15970==    by 0x545BF19: __fopen_internal (iofopen.c:78)
==15970==    by 0x545BF19: fopen@@GLIBC_2.2.5 (iofopen.c:89)
==15970==    by 0x4EEFE4F: std::__basic_file<char>::open(char const*, std::_Ios_Openmode, int) (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.25)
==15970==    by 0x4F300D9: std::basic_filebuf<char, std::char_traits<char> >::open(char const*, std::_Ios_Openmode) (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.25)
==15970==    by 0x4F302AF: std::basic_ifstream<char, std::char_traits<char> >::open(char const*, std::_Ios_Openmode) (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.25)
==15970==    by 0x10977F: main (CiffCaffParser.cpp:142)
==15970==  Address 0x0 is not stack'd, malloc'd or (recently) free'd
==15970== 
==15970== Conditional jump or move depends on uninitialised value(s)
==15970==    at 0x109842: main (CiffCaffParser.cpp:152)
==15970== 
==15970== Conditional jump or move depends on uninitialised value(s)
==15970==    at 0x109891: main (CiffCaffParser.cpp:157)
==15970== 
==15970== Conditional jump or move depends on uninitialised value(s)
==15970==    at 0x1099C0: main (CiffCaffParser.cpp:170)
==15970== 
==15970== 
==15970== HEAP SUMMARY:
==15970==     in use at exit: 0 bytes in 0 blocks
==15970==   total heap usage: 2 allocs, 2 frees, 73,256 bytes allocated
==15970== 
==15970== All heap blocks were freed -- no leaks are possible
==15970== 
==15970== For counts of detected and suppressed errors, rerun with: -v
==15970== Use --track-origins=yes to see where uninitialised values come from
```

### Eredmények

Az eszköz alapvetően két hibát tárt fel nekünk:
1. Olyan memóriacímet használunk, ami nincs definiálva (_Syscall param openat(filename) points to unaddressable byte(s)_)
2. Olyan memóriacímet használunk, amit nem menedzselünk megfelelően (_Address 0x0 is not stack'd, malloc'd or (recently) free'd_)
3. Inicializálatlan memóriacímet akarunk használni (_Conditional jump or move depends on uninitialised value(s)_)

Az első hiba az `fopen` használata miatt van. Ez a metódus a modern IDE-kben már **deprecated**, pont a kockázatos működése miatt.
A hibára megoldás a biztonságos `ofstream`-el való olvasás és írás.

``` c++
ofstream file(fileName, ios::out | ios::binary);
if (!file)
{
    printf("Could not write file\n");
    throw;
}
/*Write headers*/
file.write((char*) &bfType, sizeof(bfType));
file.write((char*)&bfh, sizeof(bfh));
file.write((char*)&bih, sizeof(bih));
/*Write bitmap*/
for (int i = (height * width * 3) - 1; i >= 0; i = i - 3) {
    unsigned int r = rgbVector[i];
    unsigned int g = rgbVector[i - 1];
    unsigned int b = rgbVector[i - 2];
    file.write((char*)&r, 1);
    file.write((char*)&g, 1);
    file.write((char*)&b, 1);
}
file.close();
```
A második hibának az oka az, hogy létrehoztunk egy string változót, amivel nem kezdünk később semmit. 
A változó törlése megoldja a problémát.

A harmadik hibára megoldás lehet az, hogy a kérdéses értékeknek foglalunk helyet a memóriában.

Ezeken kívül nincs memóriaszivárgás, amit az eszköz jelez is nekünk (_All heap blocks were freed -- no leaks are possible_).
