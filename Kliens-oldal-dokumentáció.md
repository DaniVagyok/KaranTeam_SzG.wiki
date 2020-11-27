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

