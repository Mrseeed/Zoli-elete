ZOLI ÉLETE – ANDROID APK ÉPÍTÉSE (GitHub Actions-szel)
=====================================================

Ez a mappa egy kész Android-projekt. A telefonodra telepíthető APK-t egy
ingyenes GitHub-fiókban, a számítógép és Android Studio nélkül is
elkészítheted. Ezt a folyamatot itt nem tudtam kipróbálni, szóval ha hibát
jelez a GitHub, másold be nekem a hibaüzenetet.

LÉPÉSEK
1. Csinálj ingyenes fiókot a github.com oldalon (ha még nincs).
2. Hozz létre egy új, üres tárolót (New repository), nevezd el: zoli-elete.
3. Csomagold ki ezt a zip-et, és húzd be a kicsomagolt mappa TELJES
   TARTALMÁT a tároló „Add file > Upload files” oldalára. Fontos, hogy a
   ".github" mappa is bekerüljön (ha a rejtett mappák nem látszanak, a
   Windows/Mac fájlkezelőben kapcsold be a rejtett fájlok megjelenítését).
   Kattints a „Commit changes” gombra.
4. Nyisd meg a tároló „Actions” fülét. Az „APK építése” munkafolyamat
   magától elindul (vagy kattints rá, és „Run workflow”). Kb. 5–10 perc.
5. Ha lefutott (zöld pipa), nyisd meg a futást, és az oldal alján, az
   „Artifacts” részből töltsd le a „zoli-elete-apk” csomagot. Ebben van
   az app-debug.apk fájl.
6. Másold át a telefonodra (vagy töltsd le közvetlenül a telefonon), és
   nyisd meg. Az Android megkérdezi, hogy engedélyezed-e az ismeretlen
   forrásból való telepítést ennek a böngészőnek/fájlkezelőnek: engedélyezd.
7. Telepítés után a „Zoli élete” ikonról indul, mint egy normál app.

MEGJEGYZÉSEK
- Ez egy hibakereső (debug) APK, saját használatra és barátoknak jó.
  Play Áruházba másik, aláírt kiadás kell.
- A játék a telefon böngészőmotorjában fut, a mentés a készülék
  tárolójában van. A mentési kód és fájl is működik a játékon belül.
- Ha a játékot frissíteni akarod, cseréld ki a www/index.html fájlt, és
  tölts fel újra: az APK újraépül.

GYORSABB ÚT, APK NÉLKÜL
- A zoli-elete-offline.html fájlt töltsd le a telefonra, és nyisd meg
  Chrome-ban: internet nélkül is megy.
- Vagy nyisd meg a játék linkjét Chrome-ban, ⋮ menü > „Hozzáadás a
  kezdőképernyőhöz”.
