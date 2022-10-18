## Architektúra tervek
A terveket különféle UML diagramok segítségével vizualizáljuk. Komponens diagramon ábrázoljuk a rendszer struktúráját, szekvencia diagramon pedig a rendszer viselkedését.
### A rendszer struktúrája
A felhasználók számára elérhető interfészek:
* Felhasználói fiók létrehozása: A felhasználók ezen az interfészen keresztül tudják létrehozni a fiókjukat.
* Bejelentkezés: A felhasználók ezen az interfészen keresztül tudnak bejelentkezni a webshopba.
* Felhasználói adat módosítása: A felhasználók ezen az interfészen keresztül tudják módosítani a megadott adataikat.
* Felhasználói adat lekérdezése: Egy felhasználó adatait ezen az interfészen keresztül lehet lekérni.
* Kép letöltése: Ezen az interfészen keresztül tudnak a felhasználók és adminisztrátorok képeket letölteni. Különbséget teszünk felhasználói és adminisztrátori kép letöltése között.
* Kép feltöltés: A felhasználók és adminisztrátorok ezen az interfészen keresztül tudnak képeket feltölteni. Különbséget teszünk felhasználói és adminisztrátori kép feltöltése között.
* Keresés: Ezen az interfészen keresztül tudnak az adminisztrátorok, bejelentkezett felhasználók és látogatók keresni a webshop képei között.
* Törlés: Ezen az interfészen keresztül tudják a felhasználók törölni a saját képeiket és megjegyzéseiket, valamint az adminisztrátorok törölni tudják a szerintük nem helytálló megjegyzéseket vagy képeket.
* Megjegyzés írása: A felhasználók ezen az interfészen keresztül tudnak megjegyzéseket fűzni az egyes képekhez.
* Módosítás: A felhasználók és adminisztrátorok ezen az interfészen keresztül tudják módosítani a megjegyzéseket és képeket.
* Felhasználók és képek összerendelése: Ezen az interfészen keresztül tudják az adminisztrátorok a felhasználókat és a hozzájuk tartozó képeket összerendelni.

A felhasználói adatokat, valamint a képeket és a hozzájuk tartozó adatokat közös adatbázisban, de külön táblában tároljuk. Az adatokat külön logikai komponens fogja kezelni. A képek tárolása és kezelése is hasonló módon lesz implementálva. Egy adatbázissal tervezünk, emiatt nem kell a felhasználói adatkezelő és a képkezelő funkció között interfészeket megvalósítani, hiszen mindkét komponens ugyanahhoz az adatbázishoz fér hozzá. Így a képkezelő funkció is látni fogja a felhasználói azonosítókat és a felhasználókhoz/adminokhoz tartozó jogosultságokat, ezért dönthet a képeken végrehajtott tevékenységek engedélyezéséről vagy tiltásáról.
A rendszer komponens diagramján UMLsec segítségével jelenítünk meg biztonsági követelményeket. A rendszer szempontjából kritikus fontosságú erőforrások a közös adatbázis és a napló, ezért critical sztereotípiával láttuk el. Az adatbázist és a naplót felhasználói és képkezelői komponensek dependenciákon keresztül mutatják függésüket az erőforrásoktól. A dependenciák szintén sztereotípiákkal vannak jellemezve. Mind az interfészeken, mind a komponenseken jelölten mutatjuk, hogy a rendszer milyen aspektusait kell védeni.

### A rendszer viselkedése
A rendszer viselkedésének tervezéséhez minden use-case diagramhoz készítünk szekvencia diagramot. 

## Tesztelési tervek

### Funkcionális tesztelés

Az alkalmazás használatát biztosító legfontosabb funkciók működésének helyességének eldöntéséről a funkcionális tesztelési tervek elengedhetetlenek. Ezekkel képesek vagyunk szimulálni, hogy az alkalmazásban szereplő különböző felhasználók, adminok vagy látogatók milyen interakciókat hajthatnak végre a felületen. Ezek alapján az alkalmazás működéséhez közvetlen kapcsolódó funkcionális tesztelési esetek a következők:

* Egy új felhasználó tud regisztrálni a felületre, majd a regisztrált adatokkal képes bejelentkezni.
* Az alkalmazás képes CAFF fájlokat megjeleníteni.
* A felhasználóknak módjukban áll saját CAFF fájljaikat feltölteni, illetve a már feltöltött CAFF fájlok között képesek keresni és azokat letölteni, vagy megjegyzést fűzni hozzájuk.
* Egy adminisztrátor felhasználó képes például már feltöltött CAFF fájlok és megjegyzés törlésére.

### Biztonsági tesztelés

Egy készülő alkalmazás elengedhetetlen követelménye a kód minőségének ellenőrzése külalak és működés szempontjából. Az alkalmazás különböző komponensei mind különböző programozási nyelven fognak készülni így ezekhez nem használhatjuk ugyanazokat a coding standardeket, ebből kifolyólag különböző statikus kódanalizátorokat kell használnunk. 

Az adatbázis feletti 3 fő komponens és biztonsági tesztelése:
* A szerver Spring Boot Rest API-ként Java nyelven fog íródni. A kódminőséget az Infer statikus analyser segítségével fogjuk ellenőrizni.
* A szerveren belül található egy natív komponens mely C++ nyelven kerül implementálásra. Ez végzi a CIFF és CAFF fájlok parszolását. Mivel ez a komponens elég sok biztonsági kockázatot rejt magában, mélyreható tesztelésnek fogjuk alávetni. Ehhez a fuzzing programtesztelési technikát fogjuk használni, memóriahasználati szempontból pedig a Valgrind Memcheck toolt. Kódminőség szempontjából szintén az Infer statikus analysert hívjuk segítségül.
* A webes kliens megvalósítása Angular keretrendszerben JavaScript nyelven történik. Ezen komponens ellenőrzésére a JavaScript security analysis (JSA) toolt fogjuk használni.
 
Természetesen ezeken felül szükség lesz különböző unit testek írására is, hogy a legkisebb egységes helyes működését is ellenőrizni tudjuk. További fontos szempont, hogy ne csak a funkciók működésének helyességét, hanem a jogosultsági kérdéseket is teszteljük, ezáltal biztosítva, hogy minden felhasználó csak azt a műveletet hajthassa végre, ami a fiókjának típusához hozzá van rendelve.