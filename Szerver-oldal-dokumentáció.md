# Szerver ismertetése 🖥
// TODO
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
// TODO