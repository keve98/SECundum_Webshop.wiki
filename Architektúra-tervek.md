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

![Webshop komponens diagram](https://user-images.githubusercontent.com/61551640/196532801-59d6d23d-e0cf-4f67-b828-99646524bf0d.png)

A felhasználói adatokat, valamint a képeket és a hozzájuk tartozó adatokat közös adatbázisban, de külön táblában tároljuk. Az adatokat külön logikai komponens fogja kezelni. A képek tárolása és kezelése is hasonló módon lesz implementálva. Egy adatbázissal tervezünk, emiatt nem kell a felhasználói adatkezelő és a képkezelő funkció között interfészeket megvalósítani, hiszen mindkét komponens ugyanahhoz az adatbázishoz fér hozzá. Így a képkezelő funkció is látni fogja a felhasználói azonosítókat és a felhasználókhoz/adminokhoz tartozó jogosultságokat, ezért dönthet a képeken végrehajtott tevékenységek engedélyezéséről vagy tiltásáról.
A rendszer komponens diagramján UMLsec segítségével jelenítünk meg biztonsági követelményeket. A rendszer szempontjából kritikus fontosságú erőforrások a közös adatbázis és a napló, ezért critical sztereotípiával láttuk el. Az adatbázist és a naplót felhasználói és képkezelői komponensek dependenciákon keresztül mutatják függésüket az erőforrásoktól. A dependenciák szintén sztereotípiákkal vannak jellemezve. Mind az interfészeken, mind a komponenseken jelölten mutatjuk, hogy a rendszer milyen aspektusait kell védeni.

![Webshop komponens diagram sec](https://user-images.githubusercontent.com/61551640/196532856-33653b6f-8191-4fd7-8eee-d192aaabe618.png)

### A rendszer viselkedése
A rendszer viselkedésének tervezéséhez minden use-case diagramhoz készítünk szekvencia diagramot.

Regisztráció:

![Látogató regisztrál](https://user-images.githubusercontent.com/61551640/196533094-8a32f689-4afa-4148-a128-3f4455ba516a.png)

Bejelentkezés:

![Bejelentkezés](https://user-images.githubusercontent.com/61551640/196533137-b6af02c7-636e-4a2f-acf4-eca54b7a01fb.png)

Megjegyzés írása:

![Megjegyzés írása](https://user-images.githubusercontent.com/61551640/196533149-07972d6f-5b07-4bac-b0c3-65322baab4ef.png)

Módosítás:

![Módosítás](https://user-images.githubusercontent.com/61551640/196533160-37334e75-4c83-4929-a523-d39a4735cb86.png)

Kép törlése:

![Kép törlése](https://user-images.githubusercontent.com/61551640/196533173-d3465611-5e54-4028-b039-c389ee6286b6.png)

Keresés:

![Keresés](https://user-images.githubusercontent.com/61551640/196533184-62d08270-3cd3-490e-8d2a-2d29c71d4141.png)

Kép feltöltése:

![képfeltöltés](https://user-images.githubusercontent.com/61804703/196534347-d42b9be6-0ae3-4fd9-8b48-afe75e5c9a8c.jpg)

Kép letöltése:

![képletöltés](https://user-images.githubusercontent.com/61804703/196534375-a9846a8c-02a7-414e-aaa2-12e607806a81.jpg)

Admin kép feltöltése:

![admin képfeltöltés](https://user-images.githubusercontent.com/61804703/196534405-da00db5d-19cb-4fff-af61-a98ffb447c99.jpg)

Admin kép letöltése:

![aadmin képletöltés](https://user-images.githubusercontent.com/61804703/196534421-93fd17ee-09d2-454c-857a-43ec831972b9.jpg)
