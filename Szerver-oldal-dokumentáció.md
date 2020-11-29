# Szerver ismertetése 🖥

- A szerver .Net Core 3.1 keretrendszeren alapszik, ezen belül egy ASP.NET Core alapú REST API-t valósít meg,
melynek elérhető végpontjaira később a dokumentum részletesebben kitér.
- Az adatok tárolására az alkalmazás egy MS SQL adatbázishoz csatlakozik. Köztes absztrakciós rétegként működik az üzleti logika és az adatbázis között az Entity Framework Core, ami kizárja az SQL injection lehetőségét.

# Végpontok 🧭

A különböző kérések a következő végpontokon történnek.

### CaffFile
- `GET api/caff`: Az adatbázisban tárolt CAFF fájlok lekérése.
- `GET api/caff/{id}`: Egy adott azonosítójú CAFF fájl lekérése.
- `GET api/caff/{id}/download`: Egy adott azonosítójú CAFF fájl letöltése a kliensre.
- `GET api/caff/{id}/thumbnail`: Egy adott azonosítójú CAFF fájl borítóképének letöltése a kliensre.
- `PUT api/caff/{id}`: Egy adott azonosítójú CAFF fájl módosítása.
- `DELETE api/caff/{id}`: Egy adott azonosítójú CAFF fájl törlése.
- `POST api/caff`: Egy CAFF fájl feltöltése.

### Comment
- `PUT api/comment/{fileId}`: Komment hozzáadása egy adott azonosítójú fájlhoz.
- `DELETE api/comment/{id}`: Egy adott azonosítójú komment törlése.

### User
- `GET api/user`: Az aktuálisan bejelentkezett felhasználó lekérése.
- `GET api/user/{id}`: Egy adott azonosítójú felhasználó lekérése.
- `PUT api/user/{id}`: Egy adott azonosítójú felhasználó módosítása.

# Biztonsági követelmények és megvalósítások 🔒

### Felhasználók azonosítása
A felhasználók azonosítására szabványos [JSON Web Token](https://jwt.io/) -eket használ az alkalmazás
Ezket a tokeneket HmacSha256 szimmetrikus kódolással titkosítjuk.
A bejelentkezett felhasználónak valid tokennel kell rendelkeznie az alkalmazás használatához.
A token ezen felül azonosítani is tudja a felhasználót aki kérést intéz a backendhez.

### Felhasználói adatok tárolása
A felhasználói adatok tárolására [IdentityServer4](https://identityserver4.readthedocs.io/en/latest/) -et használ az alkalmazás
Ez beépítetten támogatja a szenzitív felhasználói adatok biztonságos titkosítását,
így nincs szükség saját rejtjelező algoritmusok vagy egyéb külső könyvtárak használatára.
A jelszavak hash-elésére PBKDF2 algoritmust használ.

### A szerveren tárolt fájlok védelme
A szerveren tárolt fájlokat, csak az arra jogosult felhasználók érhetik el.
Nem tartozik content delivery network a fájlokhoz, minden fájlt a biztonságos API-n keresztül lehet csak elérni.
Klasszikus értelemben vett linkeket a frontenden generálunk a képeknek, amelyek az adott session-ön kívül nem hasznáhatóak.

### A natív parser használta
A C++ nyelven implementált előnézet generátort, felügyelt környezetből hívjuk meg és mivel nem tér vissza semmivel,
csak a generálás eredményét eltárolja a diszken ezért nem képez támadási felületet a szerverre.

### Kapcsolódás a szerverre
A szervert csak HTTPS kapcsolaton keresztül lehet elérni, nem biztonságos HTTP kérést nem fogad.

### Környezeti változók
Az alkalmazás éles környezetben számos lehetőséget biztosít az érzékeny adatok, mint például adatbázis jelszó,
titkosítási kulcsok külső változóból való betáplálására.