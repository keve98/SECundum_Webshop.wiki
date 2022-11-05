### A C++ nyelvű Parser implementálásban az egyszerűségre, átláthatóságra és könnyű felhasználhatóságra törekedtünk. A Parser működése egyszerű parancssorból a következő képpen használható:
 * Ha a programot buildeltük vagy az exe a birtokunkban van nyissunk egy parancssort.
 * A parancssorban futtassuk az exet és adjuk meg paraméterként a caff fájl elérési útját, amit parse-olni szeretnénk:
SECundum_WebshopParser.exe "C:\Users\Username\ParserTest\myCaff.caff"
 * Ezután ha ez egy valid caff fájl, akkor a program a következő kimeneteket produkálja:
       * Parancssorban: The .caff file is successfuly read.
       * Az exe-vel azonos mappába készít egy myCaff.json fájlt. (Ezt a továbbiakban a backend és/vagy frontend fogja felhasználni).
       * Az exe-vel azonos mappába még kapunk annyi .bmp formátumú képet, amennyi animációt a caff tartalmaz: myCaff_0.bmp, myCaff_1.bmp és így tovább.
 * Ha a caff fájl sérült vagy invalid, akkor ez a kimenet: The .caff file is invalid and cannot be read.
 * Ha valami ismeretlen hiba merült fel a parse-olás közben: Something went wrong while loading the file!
 * Ha paraméter nélkül hívtuk a parsert: Please call the application with parameters!
### Implementálása és tervezése
 * A kódot úgy alakítottuk ki, hogy könnyű átláthatósággal reprezentálja a parse-olni kívánt ciff és caff formátumokat. A modellek csak annyi kódot tartalmaznak, ami feltétlenül szükséges a folyamathoz.
 * Az alkalmazás megtervezésénél főszempont volt a könnyű felhasználhatóság, hogy később a backend és/vagy frontendnek ne okozzon gondot a használata.
 * A kód struktúráltan van felépítve legyen szó a validálásról, json generálásról vagy magáról az adat eléréséről.
 * A CIFF- és CAFFObject nevű osztályok tartalmazzák a hozzájuk tartozó Header, Content, Animation vagy Credits objektumpéldányokat.
 * Beolvasásnál az egész CAFFObject objektum hierarchikusan felépül.
 * Ezenkívül beolvasásnál az input hossza vizsgálva van, nehogy a program olyan adatot olvasson, ami esetleg nincs ott. Ha az input hossza nem felel meg, akkor invalidnak találja a fájlt a program.
 * Validálás is struktúráltan történik. A validáció hívása a fő CAFFObject objektumból egészen az alsó szintekig lemegy, ha bármit hibásnak talál a program az elvárt tulajdonságok vizsgálatánál, akkor invalidnak értékeli a caff fájlt.
 * A json sorosítás is a validációhoz hasonló módon legyűrűzik egészen az alsó szintekig. (Egyetlen kivétel: felhasználhatósági megfontolásból úgy döntöttünk a pixeleket nem sorosítjük, hiszen így több 100 megabájtos csomagok keletkeznének egy jó minőségű kép sorosításánál. Viszont a program a parse-olt képek nevét elhelyeze a json-ben, pl.: myCaff_0.bmp).
 * A képek elkészítését egy CImg nevű library segíti, ahol a beolvasott pixeleket egy képpé alakítjuk, majd a képet mentjük el bmp formátumban.