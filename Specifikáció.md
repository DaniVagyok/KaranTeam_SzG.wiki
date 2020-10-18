# Számítógép-biztonság Házi feladat - Tervezési fázis

## Bevezetés
A rendszer célja egy olyan online áruház, amiben egyedi formátumú animált képeket lehet vásárolni. 
A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. 
A teljes rendszer kell, hogy tartalmazzon egy HTTP(S) protokollon elérhető távoli szolgáltatást, 
valamint az ahhoz tartozó webes vagy mobil klienst.

## Funkcionális követelmények
* A felhasználóknak kell tudni regisztrálni és belépni
* A felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
* A felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
* Az adminisztrátornak kell tudni CAFF fájlt módosítani vagy törölni

![Legfontosabb felhasználási scenáriók](https://github.com/DaniVagyok/KaranTeam_SzG/blob/feature/specification/res/use_case.png)

_**1. ábra**_ A rendszer felhasználási scenáriói

## Szerver oldali funkciókövetelmények
* A szerver képes legyen feldolgozni a CAFF fájlformátumot
* A szoftver C/C++ nyelven legyen implementálva
* A webshop megjelenítésénél generálni kell CAFF fájlból egy előnézetet

## Kliens oldali követelmények
* A szoftvernek működnie kell webes felületen
* A szoftver Angularban, typescript nyelven legyen implementálva


## Biztonsági követelmények és célok
A 2. ábrán látható a rendszer és annak környezete. Ezt a funkcionális követelmények ismeretében tudjuk felvázolni. 
A webshop rendszert regisztrált felhasználók használják, velük kerülhet interakcióba a rendszer. 
A tőlük érkező kéréseket nem tudjuk kontrollálni, ezért az interakció bizalmi kérdéseket vet fel. 
A 2. ábrán ezt a szaggatott piros vonal jelzi. 
A rendszer működéséhez szükség van a felhasználók adatainak tárolására, 
valamint tárolni kell a feltöltött fájlokat és a hozzá tartozó megjegyzéseket is.
A webshop rendszer biztonsági követelményeit hat kategóriába osztjuk: **bizalmasság, integritás, elérhetőség, autentikáció, autorizáció, auditálás**. 

A kategóriákhoz a következő követelményeket fogalmazhatjuk meg:

**1. Bizalmasság**
> * A regisztrált felhasználók adatait csak ők maguk láthatják.
> * A felhasználók láthatják az összes feltöltött státuszú elemet.
> * A felhasználók csak a saját letöltött elemeiket tekinthetik meg.

**2. Integritás**
> * A felhasználók csak a saját személyes adataikat módosíthatják.
> * Csak regisztrált felhasználók tölthetnek fel és le elemet.
> * A felhasználók nem módosíthatják mások feltöltött adatait.
> * A felhasználók nem törölhetik mások feltöltött adatait.

**3. Elérhetőség**
> * Bármikor lehet regisztrálni felhasználót.
> * Elemet fel-, letölteni bármikor lehet.
> * Megjegyzést bármelyik feltöltött fájlhoz lehet adni
> * Az adminisztrátor bármikor módosíthat és törölhet elemet

**4. Autentikáció**
> * A webshopot elérni kívánók csak regisztráció és bejelentkezés után használhatják a rendszert.

**5. Autorizáció**
> * Elemek feltöltése és a megjegyzés szerkesztése egy adott személyhez tartozó tevékenység lehet.
> * Az elemek módosításához és törléséhez adott adminisztrátori szerepkörhöz kötött.

**6. Auditálás**
> * A felhasználók tevékenységét naplózni kell.
> * A fájlkezelő műveleteket naplózni kell.
 
![A webshop rendszer és környezete](https://github.com/DaniVagyok/KaranTeam_SzG/blob/feature/specification/res/environment.png)

_**2. ábra**_ A webshop rendszer és környezete

## Threat assessment

A threat assessment két részből áll össze: az **assetek azonosítása** és az **azokat veszélyeztető működések (threat) azonosítása**.

### Assetek megállapítása

A Threat, Risk, Vulnerability Analysis során három különböző típusú assetet különítünk el:
* fizikai assetek
* emberi assetek
* logikai assetek
 
![Felhasználókhoz köthető use casek](https://github.com/DaniVagyok/KaranTeam_SzG/blob/feature/specification/res/user_use_case.png)

_**3. ábra**_ Felhasználókhoz köthető use casek

A logikai assetek meghatározásához végig kell gondolnunk az egyes use case-ek megvalósításához szükséges adatfolyamot. 
A megrendelő szeretne távoli elérést a rendszerhez, ezért úgy döntünk, 
hogy a rendszer felületét böngészőben fogjuk megjeleníteni a felhasználók számára. 
Mivel minden tevékenység bejelentkezéshez kötött, szükségünk lesz egy autentikációt megvalósító komponensre. 
Ennek a komponensnek szüksége van a felhasználók adataira, ezt egy adatbázisban fogjuk tárolni. 
A hallgatóknak biztosítani kell, hogy megnézhessék, szükség esetén módosíthassák felhasználói adataikat. 
A fájlok feltöltéséhez és letöltéséhez két assetre is szükségünk van: tárolnunk kell a fájlok adatait egy adatbázisban, 
valamint a felhasználókat össze kell kötnünk a feltöltött fájljaikkal. 

Az összekötést egy külön logikai komponens fogja elvégezni. 
Az asseteket összefoglaló adatfolyam diagramot a 4. ábra mutatja

![A rendszer adatfolyam ábrája a felhasználói interakciók elemzése után](https://github.com/DaniVagyok/KaranTeam_SzG/blob/feature/specification/res/interactions.png)

_**4. ábra.**_ A rendszer adatfolyam ábrája a felhasználói interakciók elemzése után

### Támadó modell kidolgozása

Megszemélyesítéssel kapcsolatos veszélyek forrása lehet bármelyik külső szereplő, akivel interakcióba lépünk.

Néhány lehetséges támadás:

* Egy vásárló megpróbál egy másik vásárló személyes adataihoz hozzáférni, pedig ezt csak adminisztrátorok tehetnék meg.
* Egy vásárló megpróbálja átírni a termékek árát ingyen vásárlás céljából, miközben árat csak adminisztrátorok írhatják át.
* Egy vásárló megpróbálja kitörölni az adott fájlt, miközben törlésre csak az adminisztrátor jogosult


## Szükséges biztonsági funkcionalitások
A biztonsági követelmények kielégítéséhez többféle biztonsági funkcionalitást kell megterveznünk, implementálnunk és tesztelnünk. 
A szükséges biztonsági funkcionalitások listáját a biztonsági követelmények és abues case-ek elemzésével kaphatjuk meg.


Először is, a webshop használatához az autentikációt kell megvalósítanunk. 
A tervezett webshoppal böngészőn keresztül léphetnek interakcióba a felhasználók, ezért jelszó alapú autentikációt választottunk.


A felhasználó lehet vásárló vagy adminisztrátor. A felhasználó tud CAFF fájlt letölteni, keresni, belépni és megjegyzést hozzáfűzni. 
Az adminisztrátor ezen felül CAFF fájlokat tud törölni és módosítani. 
Ehhez szerep alapú autorizációs mechanizmust kell implementálnunk.


A felhasználók személyes adatait és az autentikációhoz szükséges jelszót védenünk kell szivárgás és illetéktelen hozzáférés ellen. Azért a személyes adatokat titkosítanunk kell tárolás és átvitel során, a jelszavakat pedig biztonságosan kell tárolnunk. A jelszóhoz policy-t dolgozunk ki (legalább 8 karakter, kis- és nagybetűt kell tartalmaznia).


## Architektúra tervek
A követelmények ismeretében két oldalról közelítjük meg az architektúrális tervezést. 
Első körben a rendszer struktúráját komponensdiagramon szemléltetjük a különböző biztonsági követelményekkel együttvéve UMLsec segítségével. Ezt követően a rendszer működését szekvencia diagramokon keresztül mutatjuk be a különböző szerepkörök szemszögéből. 

![A rendszer struktúrája](https://github.com/DaniVagyok/KaranTeam_SzG/blob/feature/specification/res/structure.png)

_**5. ábra.**_ A rendszer struktúrája

A rendszer több balkomponensből épül fel és nyolc interfészt nyújt a felhasználók számára:
**1. Felhasználói fiók létrehozása:** Ezen az interfészen keresztül tudják a felhasználók létrehozni a saját felhasználó fiókjukat.
**2. Bejelentkezés:** Egy email cím, jelszó párossal ezen az interfészen keresztül tudnak bejelentkezni a felhasználók a rendszerbe.
**3. Felhasználói adatok módosítása:** A felhasználók tudják módosítani a bejelentkezési adataikat és jelszavukat ezen az interfészen keresztül.
**4. Felhasználói adatok lekérdezése:** Ennek az interfésznek a segítségével tudják lekérdezni a saját adataikat a felhasználók.
**5. Fájl letöltése:** A fájlok megvásárlásához és letöltéséhez ez az interfész nyújt szolgáltatásokat a felhasználók számára.
**6. Fájl feltöltése:** A különböző fájlok feltöltéséhez ezt az interfészt tudják használni a userek.
**7. Fájl keresése:** A fájlok közötti kereséshez ez az interfész nyújt szolgáltatásokat.
**8. Fájl módosítása:** Az admin jogosultságú felhasználóknak lehetősége van módosítani az egyes fájlokat.
**9. Fájl törlése:** Az admin jogosultságú felhasználóknak lehetősége törölni az egyes fájlokat.
**10. Megjegyzés hozzáadása:** A felhasználóknak lehetőségük van megjegyzéseket fűzni az egyes fájlokhoz. Ehhez ezt az interfészt tudják használni.


A személyes adatokat a felhasználói adatbázisban fogjuk tárolni, amiknek a lekéréséhez egy különálló, felhasználói adatkezelő komponenst használunk. A különböző fájlok tárolása hasonló módon egy fájl adatbázisban történik majd, amiknek a kezeléséért egy fájlkezelő komponens lesz a felelős. 


A rendszerrel elvárt követelmény, hogy a felhasználó tudjon fájlt letölteni, feltölteni, illetve keresni, ezért az ISP objektumorientált elvnek megfelelően külön interfészeket fogunk készíteni az egyes use-casekhez.


A fájlkezelőnek a feladata még az egyes szerepkörökhöz tartozó tevékenységek felülvizsgálata és ezek alapján történő engedélyezése vagy tiltása. Az admin jogosultságú felhasználók kezelhetik az oldalt úgy, hogy módosíthatják és törölhetik az egyes fájlokat.
Mind a felhasználói, mind a fájlkezelő komponens biztonsági okokból naplózni fogja az egyes eseményeit. 

A 6. ábrán láthatóak a biztonsági követelmények, amit UMLsec segítségével ábrázoltunk. A rendszer szempontjából biztonságkritikus komponenseknél látható a <<critical>> sztereotípia.

![A rendszer struktúrája UMSsec-el kiegészítve](https://github.com/DaniVagyok/KaranTeam_SzG/blob/feature/specification/res/structure_sec.png) 

_**6. ábra.**_. A rendszer struktúrája UMSsec-el kiegészítve


## A rendszer viselkedése

A rendszer viselkedését az alábbi szekvencia diagramok mutatják be, melyek egy-egy felhasználói use-case-hez:

### Regisztráció és bejelentkezés

![Regisztráció és bejelentkezés](https://github.com/DaniVagyok/KaranTeam_SzG/blob/feature/specification/res/seq_authentication.png) 

### Fájl feltöltés és megjegyzés hozzáfűzése
  
![Fájl feltöltés és megjegyzés hozzáfűzése](https://github.com/DaniVagyok/KaranTeam_SzG/blob/feature/specification/res/seq_upload_comment.png) 

### Fájl letöltés és keresés
 
![Fájl letöltés és keresés](https://github.com/DaniVagyok/KaranTeam_SzG/blob/feature/specification/res/seq_download_search.png) 

### Admin módosítás és törlés

![Admin módosítás és törlés](https://github.com/DaniVagyok/KaranTeam_SzG/blob/feature/specification/res/sec_edit_delete.png) 

## Tesztelési tervek

A különböző komponensekhez unit teszteket fogunk írni és a határértékeket fogjuk vizsgálni. 
A Unit tesztelést már a fejlesztés során alkalmazzuk, hogy biztosítsuk azt, hogy helyes funkcionalitású program készül. 
Fontos, hogy ezen tesztek segítségével elég nagy kódlefedettséget érjünk el. 
Használni fogjuk a Usability Testing nevű tesztelési stratégiát, 
amely során egy-egy elkészült funkciót az tesztel, aki nem vett részt annak a funkciónak az elkészítésében.

### Biztonsági követelmények tesztelése

Frontenden a codelyzer nevű toolt fogjuk használni, ami segít biztonságosabb kódot írni a kliens oldalon.
Backenden SonarLint Visual Studio 2019 extensionjét fogjuk használni a kódminőség és a biztonság fenntartása érdekében.

Fuzzolásra a következő példákat fogjuk vizsgálni:

* CIFF vagy CAFF fájlon kívül másik kiterjesztésű fájl feltöltése (például JPG)
* CIFF vagy CAFF fájl helyett más kiterjesztésű fájlt kap a kliens
* Egy felhasználó egy másik felhasználó profilját próbálja meg módosítani
* Egy nem admin felhasználó megpróbál fájlokat törölni
