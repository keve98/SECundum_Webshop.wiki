A webshop rendszer fejlesztésének első lépése a követelmények meghatározása, ide értve a funkcionális és biztonsági követelményeket is. A funkcionális követelmények meghatározásának eredményeit UML use-case diagramokkal dokumentáljuk. A biztonsági követelmények meghatározásához a Threat, Risk, Vulnerability Analysis módszert használjuk.

## Funkcionális követelmények
Többszöri egyeztetés után sikerült összeállítani a rendszerrel szemben támasztott funkcionális követelményeket. A rendszernek többféle felhasználója lesz(adminisztrátor, felhasználó, látogató), így sokféle szcenárióra kell felkészíteni. A legfontosabb felhasználói szcenáriókat az alábbi ábrák ismertetik.
* A látogatónak tudnia kell regisztrálni, és létező fiókkal bejelentkezni és keresni.
* A regisztrált felhasználónak tudnia kell fájlokat letölteni, feltölteni, keresni és megjegyzést hozzáfűzni, valamint képes törölni is, de csak az általa feltöltött képek közül.
* Az adminisztrátornak tudnia kell adatokat módosítania, törölnie, keresnie, valamint teszt jelleggel feltöltenie és letöltenie admin képeket.
![Felhasználási szenáriók](https://user-images.githubusercontent.com/61551640/196531334-e42fc070-afa7-4c2d-aeaa-22eaaeac1b81.jpg)


## Biztonsági követelmények és célok
Az online áruházat adminisztrátorok, felhasználók és látogatók használják, velük kerülhet interakcióba a rendszer. Mivel a tőlük érkező kéréseket, viselkedésüket nem tudjuk kontrollálni ezért a velük történő interakcióval számolni kell. A rendszer működtetéséhez szükség lesz a különböző felhasználók bejelentkezési adatainak és az egyes termékek adatainak tárolására. Az adatok között kapcsolatot kell létesíteni a funkcionális követelmények teljesítéséhez. A felhasználókat össze kell kötni a bejelentkezési adataikkal és az elérhető termékekkel. Megkülönböztetünk felhasználók által feltöltött képeket és admin által feltöltött képeket, továbbiakban képek és admin képek.

![kép](https://user-images.githubusercontent.com/61551640/196531589-3738e8ba-dbdb-4050-8ae7-9c6167aab11c.png)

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

## Threat assessment
A threatek, veszélyek meghatározásához a STRIDE modellt használjuk. A STRIDE adott pontoknál felsorolunk néhány abuse case-t, azaz példákat arra, hogy a rendszerünket hogy nem lenne szabad majd használni.
### Assetek megállapítása
A funkcionális és biztonsági követelmények ismeretében pontosíthatjuk a kezdeti adatfolyam diagramot és részletezhetjük a rendszer komponenseit. Ehhez egyesével, iteratívan elemeznünk kell az egyes use case-eket, hogy megállapíthassuk a rendszer assetjeit. A Threat, Risk, Vulnerability Analysis során háromfajta assetet különítünk el:
* Fizikai asset (hardver)
* Emberi asset (látogató, felhasználó, admin)
* Logikai asset (adatok és információk tárolása és feldolgozása)

A látogatók három use-case-ben jelennek meg: a regisztrációban, a bejelentkezésben és a keresésben. Ezeket a use-caseket a következő ábra foglalja össze:

![Látogató use-case](https://user-images.githubusercontent.com/61551640/196531732-af0bd82c-c1e7-441c-a792-9e52fe36b231.png)

A use-casek alapján megállapíthatjuk a megvalósításhoz szükséges asseteket. Ezek közül a fizikai assetek lesznek a szerverek, a fizikai gépek amiken a szoftverek futnak. A távoli eléréshez szükségünk lesz hálózati eszközökre is. Emberi asset egy lesz, csak a látogató. A logikai asset lesz a webszerver, hiszen a látogató egy böngészőben jeleníti meg a webshopot. Emellett még logikai asset az authentikációs komponens, ami a bejelentkezéshez szükséges, ennek hozzáférésre lesz szüksége az adatbázishoz, ahol felhasználói adatok vannak. Logikai assetek továbbá a képkezelő és a felhasználói adatokat kezelő funkciók. Ezek fogják a beérkező kéréseket kiszolgálni. Ezeket az asseteket a következő ábra mutatja:

![kép](https://user-images.githubusercontent.com/61551640/196531892-4e47e189-3b8f-4562-96e8-a9320ea66d93.png)

A felhasználók számára a funkcionális követelmények a következők lesznek:
* Kép feltöltése és letöltése
* Megjegyzés írása
* Saját megjegyzés módosítása
* Saját kép törlése
* Képek közötti keresés

![Felhasználó use-case](https://user-images.githubusercontent.com/61551640/196531961-0962568a-3b52-456e-aa1d-743cf4d9b3cb.png)

A felhasználói use-case alapján új assetek kerülnek az ábrába. A képkezelői funkciók közül több mindent fog elérni a felhasználó. Ennek megfelelően változik az ábrán a képkezelő logikai asset. Ugyanazokra az assetekre is szüksége lesz, mint amelyekre egy látogatónak, ahogy a következő ábra mutatja:

![kép](https://user-images.githubusercontent.com/61551640/196532050-87a4b951-ffe9-4798-9b3e-e293ff64354e.png)

Az adminisztrátorhoz tartozó use-casek:
* Admin kép feltöltése és letöltése
* Megjegyzés törlése
* Kép törlése
* Keresés a képek között

![Admin use-case](https://user-images.githubusercontent.com/61551640/196532141-2bd5f20a-d15c-4eec-909e-ed4d41734bfd.png)

Az adminisztrátorhoz tartozó assetek hasonlóak a felhasználóhoz tartozó assetekhez. Az assetek közötti kapcsolatok mások, hiszen egy adminisztrátor jogosultsága különbözik egy felhasználó jogosultságától. 

![kép](https://user-images.githubusercontent.com/61551640/196532232-c28f1c65-4b09-42fe-8e3e-f84168436ed5.png)

### Támadó modell kidolgozása
A támadó modellhez figyelembe kell vennünk egyes assetek gyengeségeit és azok veszélyeit. A veszélyforrások rendszerezéséhez a STRIDE keretrendszert használhatjuk, melynek elemei a következők: 
* Spoofing: 
  * Más nevében megpróbálunk képeket feltölteni.
  * A felhasználó megpróbál törölni egy képet vagy kommentet amit nem ő töltött fel.
  * Látogató próbál meg képet feltölteni.
* Tampering:
  * Jogosulatlan adatbázis szerkesztés
* Repudiation:
  * Az admin nem az előírásoknak megfelelően töröl képet vagy hozzászólást és erről nem készül naplóbejegyzés
* Information disclosure:
  * Egy felhasználó vagy adminisztrátor adatai nyilvánosságra kerülnek
* Denial-of-Service:
  * Túl sok kérés érkezik egyszerre a webszerverhez
* Elevation of Privilege:
  * Egy látogató felhasználói vagy adminisztrátori jogokhoz jut, vagy egy felhasználó admin jogokhoz jut

## Szükséges biztonsági funkcionalitások
A biztonsági követelmények kielégítéséhez több biztonsági funkcionalitást kell megterveznünk, implementálnunk és tesztelnünk. Ezeket biztonsági követelmények és az abuse-casek elemzésével kaphatjuk meg. Először az authentikációt kell megvalósítani, ez a mi esetünkben egy felhasználónév és jelszó alapú authentikáció. Az oldalt használókat háromféle szerepre oszthatjuk: látogató, felhasználó és adminisztrátor. Az egyes szerepkörökhöz más jogosultságok tartoznak, ezért minden tevékenyég előtt ellenőrizni kell, hogy az oldalt használó személynek mihez van jogosultsága. Ehhez szerep alapú authorizáció kell. Az adminisztrátori tevékenység annyiban korlátozva van, hogy felhasználói képeket nem tölthetnek se fel, se le, ezzel korlátozva a visszaélést. Ezen felül az adminok elszámoltathatóságához (és a felhasználókéhoz is) naplózás kerül a rendszerbe. Az adatbázisunkat védeni kell szivárgás és illetéktelen hozzáférés ellen. A felhasználói adatokat védenünk kell átvitel és tárolás során, jelszavakat pedig érdemes hash-elni és salt-olni. Emellett még bevezetünk egy jelszó policy-t is.  