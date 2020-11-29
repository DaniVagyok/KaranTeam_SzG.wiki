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

* `app`: Ez az alap komponens, amely egy projekt létrehozásakor automatikusan létrejön. Ez tartalmazza az ún. `routing-outlet`-et, amely a routingért felelős az alkalmazásban. Tartalmazza továbbá a navigációs sávot, amelyen a még nem belépett felhasználóknál szerepel a Bejelentkezés és Regisztráció gomb. 

![Navbar kijelentkezve](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/navBarLogout.PNG)

A belépett felhasználóknál pedig Kijelentkezés, Profil módosítása is megjelenik. A Kijelentkezés gomb megnyomására a felhasználó a bejelentkező oldalra navigálódik és a tokenje (ld: Bejelentkezés komponens) eltávolításra kerül a böngészőből.

![Navbar bejelentkezve](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/navBarLogin.PNG)

* `register-page`: A regisztrációt lehet ezen a felületen végrehajtani. Az összes szükséges adatot egy formon tudja kitölteni a felhasználó. Ezek az e-mail cím, a felhasználónév és a jelszó. A jelszó típusa `password`, így a kliens felé nem látszik a begépelt szöveg. Majd a formon levő gomb segítségével lehet regisztrálni az alkalmazásba. Ekkor az `auth-service` service `registerUser` függvénye hívódik, amely `POST` kéréssel továbbítja az adatokat a szervernek.

![Regisztráció](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/register.PNG)

* `login-page`: A bejelentkezésért felelős komponens. A felületen egy formon megadható az e-mail cím és a jelszó. A jelszó a kliens elől rejtve van. Ez a bemeneti típusának `password `értékre való átállításával érhető el. A formon található Bejelentkezés gomb megnyomásával elindíthatjuk a folyamatot. Ha a felhasználó létező felhasználónevet és az ahhoz tartozó jelszót írta be, akkor beléphet az oldalra. A folyamat a kliens oldalon úgy zajlik, hogy a gomb meghívja a `login()` függvényt, amely tovább hív az `auth-service` servicere, amely a szerver felé közvetíti a kérést. Ha sikeres a bejelentkezés, akkor a felhasználó egy tokent kap, amelyet a böngészőben tárolunk el. Ezt később azonosításra használjuk.

![Bejelentkezés](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/login.PNG)

* `main-page`: A bejelentkezés után a felhasználó erre az oldalra kerül. Itt láthatók a feltöltött `CAFF`-ok, illetve egy Feltöltés gomb is. A feltöltött `CAFF`-ok között lehet keresni, amely annak név attribútumában kutat a beírt kifejezés után. Az Angular lehetővé teszi, hogy `<div>` tagen belül használjuk az `*ngFor` direktívát. Ennek segítségével egy listán végigiterálunk és ez pontosan annyiszor jeleníti meg az elemet, amennyi a lista hossza. Ehhez a következő kódot használva:

  `<karanteam-shop-item *ngFor="let item of searchedItems" [shopItem]="item" (click)="navigateToDetailsPage(item.id)">
    </karanteam-shop-item>`

  A `searchedItems` tömb a HTML fájlhoz tartozó TypeScript fájlban van. Egy iteráció során az `item` bekerül a `<karanteam-shop-item>` látókörébe, így azt használni tudja a saját komponensében. A `(click)="navigateToDetailsPage(item.id)` felel azért, hogy a kártyán való kattintásra megnyíljon egy részletesebb ablak a feltöltött `CAFF`-ról.

![Fóoldal](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/mainpage.PNG)

* `details-page`: A thumbnail-re való kattintás után jelenik meg egy részletesebb ismertető a fájlról, illetve a kommentek is megtekinthetők lesznek. A részletes nézeten van a fájl letöltése gomb, aminek megnyomására értelemszerűen letöltődik a `CAFF`. Látható, hogy ki töltötte fel a fájlt, milyen címet adott neki, mi a leírása, illetve a megjegyzések is itt tekinthetők meg.

![Részletek](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/details.PNG)

* `uploader`: Ez a komponens felel a fájlok feltöltéséért. A főmenüben a `Feltöltés` gombra kattintva jelenik meg egy dialógusablak, amelyben két input mező vár kitöltésre. Az elsőben a nevet kell megadni, a másodikban pedig egy leírást. Található egy fájl felöltése gomb is, melyen kattintással előhozható a Fájlkezelőnk és betallózhatjuk a kívánt `CAFF`-ot. Majd a Mentés gombbal elküldhetjük a szervernek az eladára szánt mozgóképünket, amely meg fog jelenni attól fogva a többi `CAFFShop` felhasználónak.

![Feltöltés](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/upload.PNG)

* `profile`: A profile komponensben található meg a profilunk kezelésével kapcsolatos információ. Megtekinthető a felhasználónév, amelyet a többi `CAFFShop` felhasználó lát, az e-mail cím. Módosítható a felületen a felhasználónév, az e-mail cím, és a jelszó is. Ezeket az adatokat egy formon kéri a frontend, majd annak `onSubmit `metódusával továbbítja a szerver felé a beírt adatokat.

![Profil](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/profile.PNG)

## Service-k (Szervízek)

* `auth`: Ez a szervíz felel a felhasználóval való interakciók kezelésével. Ide tartozik a bejelentkezés, a kijelentkezés, a regisztráció és a token kezelés is. 
  1. `loginUser(user: User)` A paraméterben kapott felhasználó bejelentkezése
  2. `loggedIn()` Annak ellenőrzése, hogy van-e felhasználó bejelntkezve az oldalra
  3. `registerUser(user: User)` A paraméterben kapott regisztrációja
  4. `logoutUser()` A felhasználó kijelentkezése
  5. `setLocalToken(token: string)`, `removeLocalToke()`, `getLocalToken()` Token kezeléssel kapcsolatos függvények

* `auth-guard`: Az auth-guard szervíz használata nagyon fontos azért, hogy csak bejelentkezett felhasználók tudjanak bizonyos oldalat elérni. Azon oldalra látogató egyedek, akik nincsenek bejelentkezve, csak és kizárólag a regisztráció és bejelntkezés oldalakat érik el.

* `profile`: Profilkezeléssel kapcsolatos metódusokat tartalmaz. Ezen a szervízen keresztül lekérni a felhasználó adatát és módosítani azt.
  1. `getUserData()`, `getUserDataById(id: string)` Felhasználó lekérdezése
  2. `modifyUserData(user: User)`, Felhasználó módosítása

* `main-page`: Ebben a szervízben van minden olyan funkció, amely a fájlok feltöltésével és azoknak kezelésével összekapcsolható.
  1. `getShopItemsList()` Egy `GET `kérést küld a szerver felé, amely válaszában szerepel az összes `CAFF`.
  2. `getShopItemById(shopItemId: number)` Szintén GET kéréssel csak egy `CAFF`-ot kér le a szervertől.
  3. `downloadCiffCaffFile(shopItemId: number)` A letöltést megvalósító metódus.
  4. `getThumbnail(shopItemId: number)` A `CAFF` fájl előnézetének lekérése
  5. `updateShopItem(shopItem: IShopItemModel)` A boltban található `CAFF` módosítása, amely paraméterében a módosított elem utazik.
  6. `deleteShopItem(shopItemId: number)` Admin privilégium, DELETE kérés a paraméterben megadott fájlra
  7. `uploadShopItem(shopItem: IShopItemModel)` Fájl feltöltésekor hívódik. Ez továbbítja a szerver felé a feltöltött `CAFF`-ot és paramétereit.
  8. `addComment(comm: string, shopItem: IShopItemModel)` A `comm` megjegyzést hozzáteszi a második paraméterben adott elemhez.

## Modellek 🌵 

A következő modelleket használtuk fel a szoftverben:

![Modellek](https://github.com/DaniVagyok/KaranTeam_SzG/blob/master/res/documentation/models.PNG)

### ***A fentebb feltüntetett képek, illetve a szoftver működése a dokumentáció kelte után változhat***
