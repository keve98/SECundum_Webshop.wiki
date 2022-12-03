## Codacy Static Analysis Tool

A SonarQube statikus toolt nem sikerült működésre bírni több különböző környezetben sem, ezért úgy döntöttünk, hogy a Codacy Static Analysis tool-al ellenőrízzük a megírt kódok minőségét. Az eszköznek megadtuk a github projektünk linkjét és az egy dashboard segítségével sikeres analizálta is a kisebb-nagyobb problémákat. Ez a következő felületen részletesen is áttekinthető: https://app.codacy.com/gh/keve98/SECundum_Webshop/dashboard?branch=main.
A Codacy által detektált issue-kat 3 csoportra osztottuk: backend, frontend, parser.
Mivel úgy terveztük, hogy mindegyik platformon futtatunk statikus analyzert, ezért a Codacy nagyon hasznosnak bizonyult abból a szempontból, hogy a projekt egészét átnézte nekünk.
Elsőként a parser issue-it tekintettük át, ebből 12 volt, amiből 6 minor 6 pedig medium szintű a tool szerint.

![image](https://user-images.githubusercontent.com/47779579/205448878-aacbbb4c-4f8b-4537-8e2f-5961c3db9c4e.png)

Ezeket átnézve úgy láttuk, hogy a medium szintűek a dinamikus memóriafoglalás miatt ajánlják, hogy copy constructort is készítsünk a különböző cpp-s osztályoknak. A parser viszont ezekből az objektumokból mindig pontosan csak egyet tárol a memóriában és sehol sincs másolás vagy "=" értékadás, ezért nem volt szükség ezen issuek javítására.
Második volt a backendhez tartozó issue-k átnézése. Itt főként "unused import" issue-kat találtunk, ezeket javítottuk is. Ezeken kívül még olyan problémákat detektáltunk, amik generált programrészek.
Végül pedig a frontend következett. Ennél a komponensnél jelezte a tool a legtöbb issue-t (több mint 100).

![image](https://user-images.githubusercontent.com/47779579/205453655-338985a9-fe6e-4f9b-a39a-4413790c0338.png)

Átnézés után találtunk néhány fals issue-t, amik az importokat jelezték kritikus hibának, ezeket figyelmen kívül hagytuk. A többiből megpróbáltunk a rendelkezésünkre álló időn belül a hasznos jelzéseket kijavítani.

## Visual Studio 2019 Memory Diagnostic Tool

A memória ellenőrzésére a parser komponensnél került sor. Erre pedig a Visual Studio 2019 beépített profilerében a Memory Diagnostic Toolt használtuk.
Az elgondolás a következő volt: megnéztük a program indulásakor és a futás befejezésekor (return) mennyi memóriát foglaltunk. Ha eltérést találtunk az valamilyen memóriaszivárgásra enged következtetni.

![image](https://user-images.githubusercontent.com/47779579/205449237-bf33654a-3538-4508-878c-65e9ba31eb9b.png)

(A képen egy jó formátumú caff kép beolvasásával teszteltünk de később a hibás megoldásra is megnéztük a memóriát).
Az első és második breakpointnál is csináltunk egy snapshotot a memóriáról és azokat hasonlítottuk össze és ez jelezte is nekünk, hogy van memóriaszivárgás.

![image](https://user-images.githubusercontent.com/47779579/205449327-bbda0a37-b30d-40d7-8559-02000f072c9f.png)

Láthatjuk, hogy 3919 kb-nyi különbség figyelhető meg. Ennek oka az volt, hogy a program befejezte a futását mielőtt a fent látható képen lévő delete meghívodott volna. A hiba javítása után újra teszteltük a memóriát. Ennek a kimenetét itt láthatjuk:

![image](https://user-images.githubusercontent.com/47779579/205449428-f40b9122-bf06-4c4e-bd01-24b1ebe3e599.png)

Látható, hogy a memóriaszivárgás teljesen megszűnt, ugyanis a fennmaradó 4 kb méretű blokk az inputstream-ből érkezik, ami még az első breakpoint után fut le, így különbségként mutatja a tool de abban a kódrészletben nem történik dinamikus memóriafoglalás.

![image](https://user-images.githubusercontent.com/47779579/205449725-6b3cd2ca-e1e1-4d6c-8555-5daef1cd60b8.png)


## Unit tesztelés

Unit tesztelésre a backenden került sor, amit Java nyelven implementáltunk.
Leteszteltük egyesével az üzleti logika azon részéhez tartozó függvényeket, amik az endpointra érkező különböző hívásoknál futnak le, mint pl.: login, kommentelés, képek lekérdezése.
A Unit tesztekben megadtuk az adatokat és az azokhoz tartozó elvárt kimenetet (http response). Leteszteltük a backend alkalmazást valid és invalid hívásokkal is, a tesztek lefutottak sikeresen, a kimenet alább látható:

![image](https://user-images.githubusercontent.com/47779579/205450417-6bd8e5d5-6d06-4cdd-9641-a8efe3c5bfc4.png)


## Fuzzing

A parser átnézése után rájöttünk, hogy az egyetlen bemenete egy string ami a beolvasott fájl elérési útja. Ha ez hibásan vagy nincs beadva, akkor bármilyen másik esetben exception keletkezik, ami a lekezelésnél kiír a konzolra egy hibaüzenetet. Ezért végül nem futtattunk fuzzingot a parser-en.

