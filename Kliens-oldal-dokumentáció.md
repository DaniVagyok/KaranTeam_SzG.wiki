#  :computer: Kliens oldal dokumentáció :computer:
 
##  :pencil: A feladat ismertetése :pencil:

A félév során egy open source alkalmazást kellett elkészíteni. Egy olyan online áruházat kellett megvalósítani, amiben egyedi formátumú animált képeket lehet vásárolni. A szoftvernek a `CAFF`(CrySyS Animated File Format) formátumot kell támogatnia. 

:beers: Amit a `CAFF`-ról tudni kell:
* tömörítés nélküli animációformátum
* `CIFF` képek tárolására alkalmas
* az animációhoz tartozó metaadatokat tárolja

:beer: Amit a `CIFF`-ről tudni kell:

* tömörítés nélküli képformátum
* pixel informácikat tartalmaz
* a képhez tartozó metaadatokat tárolja



### :pushpin: A kliens oldallal szemben elvárt követelmények :pushpin:
* Funkcionalitás
  * felhasználóknak kell tudni regisztrálni és belépni
  * felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
  * felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
  * a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni
* a CAFF fájlból egy előnézet generálása a webshopban megjelenítéshez
* vagy egy webes vagy iOS vagy Android implementáció

## :earth_americas: Megvalósítás :earth_americas:
[Angular](https://angular.io/) keretrendszerben valósítottuk meg az elkészítendő projektet.

Egy Angular projekt a következő elemekből épül fel:

* Különböző `.json` fájlok felelnek a projekt felkonfigurálásáért
* A `node_modules` mappában találhatók az npm-packagek
* Az `src` mappában vannak a forrásfájlok

Az Angularban jól ekülöníthetők egymástól a komponensek, a servicek és a modellek. A komponensek felelnek az oldal megjelenítéséért és a felhasználóval való interakció kezeléséért. A serviceket a kliens oldalt és a szerver oldalt összekötő rétegként képzelhetjük el. A modellek közé tartoznak a szoftver által használt elemek felépítése (pl. a felhasználó modell áll e-mail címből, felhasználónévből és jelszóból).

### Komponensek

* `app.component`: Ez az alap komponens, amely egy projekt létrehozásakor automatikusan létrejön. Ez tartalmazza az ún. `routing-outlet`-et, amely a routingért felelős az alkalmazásban. Tartalmazza továbbá a navigációs sávot, amelyen a még nem belépett felhasználóknál szerepel a Bejelentkezés és Regisztráció gomb. 

![Navbar kijelentkezve](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/navBarLogout.PNG)

A belépett felhasználóknál pedig Kijelentkezés, Profil módosítása is megjelenik.

![Navbar bejelentkezve](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/navBarLogin.PNG)



