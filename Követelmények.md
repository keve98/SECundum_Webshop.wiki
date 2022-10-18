A webshop rendszer fejlesztésének első lépése a követelmények meghatározása, ide értve a funkcionális és biztonsági követelményeket is. A funkcionális követelmények meghatározásának eredményeit UML use-case diagramokkal dokumentáljuk. A biztonsági követelmények meghatározásához a Threat, Risk, Vulnerability Analysis módszert használjuk.

### Funkcionális követelmények
Többszöri egyeztetés után sikerült összeállítani a rendszerrel szemben támasztott funkcionális követelményeket. A rendszernek többféle felhasználója lesz(adminisztrátor, felhasználó, látogató), így sokféle szcenárióra kell felkészíteni. A legfontosabb felhasználói szcenáriókat az alábbi ábrák ismertetik.
* A látogatónak tudnia kell regisztrálni, és létező fiókkal bejelentkezni és keresni.
* A regisztrált felhasználónak tudnia kell fájlokat letölteni, feltölteni, keresni és megjegyzést hozzáfűzni, valamint képes törölni is, de csak az általa feltöltött képek közül.
* Az adminisztrátornak tudnia kell adatokat módosítania, törölnie, keresnie, valamint teszt jelleggel feltöltenie és letöltenie admin képeket.


### Biztonsági követelmények és célok
Az online áruházat adminisztrátorok, felhasználók és látogatók használják, velük kerülhet interakcióba a rendszer. Mivel a tőlük érkező kéréseket, viselkedésüket nem tudjuk kontrollálni ezért a velük történő interakcióval számolni kell. A rendszer működtetéséhez szükség lesz a különböző felhasználók bejelentkezési adatainak és az egyes termékek adatainak tárolására. Az adatok között kapcsolatot kell létesíteni a funkcionális követelmények teljesítéséhez. A felhasználókat össze kell kötni a bejelentkezési adataikkal és az elérhető termékekkel. Megkülönböztetünk felhasználók által feltöltött képeket és admin által feltöltött képeket, továbbiakban képek és admin képek.
* Bizalmasság
  * A felhasználók regisztrációval kapcsolatos adatait csak ők maguk és az adminisztrátorok ismerik.
  * Az adminisztrátorok minden felhasználó regisztrációval kapcsolatos adataikhoz hozzáférnek.
  * Megjegyzések a látogatók számára nem, csak bejelentkezés után láthatóak.
  * Admin képeket csak adminisztrátorok láthatnak.
* Integritás
  * Az adminisztrátorok képeket, admin képeket és megjegyzéseket módosíthatnak és törölhetnek.
  * A regisztrált felhasználók csak a saját feltöltött képeiket és megjegyzéseiket módosíthatják és törölhetik.
  * Csak a regisztrált felhasználó tölthet fel és le képeket.
  * Az adminisztrátorok csak admin képeket tölthetnek le funkcionalitás tesztelése céljából.
* Elérhetőség
  * Online áruházhoz hűen az állandó rendelkezésre állást minden funkcióhoz biztosítani kell.
* Autentikáció
  * Felhasználók csak bejelentkezés után használhatják az online áruház funkcióit.
  * Felhasználói fiókot a felhasználók hozzák létre.
* Autorizáció
  * Letöltés, feltöltés, megjegyzés írása, módosítás és törlés szerepkörhöz kötött tevékenység.
* Auditálás
  * A felhasználói és adminisztrátori tevékenységet naplózni kell.

A biztonsági célok közé tartozik: biztonságos adattárolás, naplózás, szerepkör alapú hozzáférés-védelem és funkcióelérés, felhasználói fiókok menedzsmentje.