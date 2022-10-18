## Architektúra tervek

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