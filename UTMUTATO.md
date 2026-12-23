# CHT Drift Judge – útmutató

A CHT Drift Judge az Assetto Corsa (Custom Shaders Patch) drift pontozó és bírói rendszere. Pontozza a futásokat a
Drift Masters 2025 szabályai szerint, méri a tandemet, és lebonyolítja a versenyt: kvalifikáció, tábla, csaták, bírói
szavazás. Van hozzá közvetítői kép, Discord-kép, közös TOP lista és bajnokság.

English: [GUIDE.md](GUIDE.md) · Licencszerződés: [LICENC_SZERZODES.md](LICENC_SZERZODES.md) · Adatkezelés:
[ADATKEZELES.md](ADATKEZELES.md)

## 1. Amit a vásárláskor kapsz

Egy e-mailt, benne:
- a **közösséged azonosítóját** (pl. `drift-klub`), amelyben a futásaid, a TOP, a szellemek, a pályatervek, a
  versenyek és a Discord-üzeneteid vannak; más közösség ezeket nem látja;
- a **licenckulcsot**: ez kell a szerverre, vagy szerver nélkül a programba;
- a **tulajdonosi kulcsot** (titkos): ezzel állítod be a programban a Discordot és a nyelvet.

Mindkét kulcs a tiéd. Ne add tovább (lásd 12. pont).

## 2. Telepítés szerverre

Nem kell semmit feltöltened. Minden szerver ugyanazt a nyilvános linket használja, a kulcs mondja meg, melyik
közösségé.

1. Nyisd meg a szerver CSP-beállítását:
   - **AssettoServer:** `cfg/csp_extra_options.ini`
   - **Content Manager szerver:** a szerver előbeállításában a CSP extra options rész
2. Írd bele (a `licence` sorba a saját kulcsod kerül):

   ```ini
   [SCRIPT_1]
   SCRIPT = 'https://raw.githubusercontent.com/martondavid04-design/cht-drift-judge-release/main/online/cht_drift_judge.lua'
   licence = 'A-TE-LICENCKULCSOD'
   ```

   Ha már van `[SCRIPT_1]`, használd a következő szabad számot (`[SCRIPT_2]` …).
3. Indítsd újra a szervert. A játékosok belépéskor megkapják a programot. A fő ablak Ctrl+Shift+D, a HUD
   Ctrl+Shift+H.
4. Ellenőrzés: a programban Beállítások → Közösség és Discord: „Ez a példány a(z) „…” közösségé”. Ha a fő ablak
   tetején „Licenc nélküli mód” sáv van, ott olvasható az oka.

A frissítések maguktól jönnek: a szerver mindig a legújabb programot adja, és aki már bent van, annál a program menet közben,
kilépés nélkül vált át az új verzióra, amikor áll (lásd 9. pont).

### További szerver-beállítások (nem kötelező, ugyanebbe a részbe)

| Sor | Jelentés | Alap |
| --- | --- | --- |
| `layout = 'Név'` | melyik pályaterv töltődjön be ezen a pályán | az első talált |
| `judges = '7656…, 7656…'` | a bírók Steam ID-je (vesszővel) | – (a szerveradmin a játékban is kijelölheti) |
| `broadcasters = '7656…'` | a közvetítő gép(ek) Steam ID-je | – |
| `pilotScores = 0` | a pontot csak a bírók és a közvetítő látják (versenyen) | 1 (a pilóta is látja) |
| `sendResults = 0` | a futások ne menjenek át a többi gépre | 1 |
| `showWelcome = 0` | belépéskor ne jelenjen meg a rövid üdvözlés | 1 |
| `upload = 0` | ne menjenek a futások a közös táblázatba (TOP, szellemek nélkül) | 1 |

## 3. Szerver nélkül (telepített app)

Edzéshez vagy pályaterv készítéséhez szerver nélkül:
1. Töltsd le a zipet a kiadó oldalról (`dist/CHT_DriftJudge_v….zip`).
2. Csomagold ki az Assetto Corsa főmappájába (ahol az `acs.exe` van), vagy húzd rá a Content Manager ablakára.
3. A programban: Beállítások → Közösség és Discord → **Licenckulcs (szerver nélküli használathoz)** → írd be a kulcsot
   → Ellenőrzés.

## 4. Első beállítás (a közösség tulajdonosa)

A programban: **Beállítások → Közösség és Discord**.
1. **Tulajdonosi kulcs:** írd be, és nyomj Entert (vagy **Állapot lekérése**). A „Megjegyzés ezen a gépen” pipával
   megmarad a gépen, és legközelebb a csatornák állapota magától betöltődik.
2. A csatornák mezője alatt mindig látszik, **mi van beállítva** (a cím rövidítve, a csatorna neve), és hogy az utolsó
   üzenet kiment-e.
3. **Discord-csatorna webhookja:** a Discordban a csatorna beállításai → Integrációk → Webhookok → Új webhook → Webhook
   URL másolása. Ezt illeszd be:
   - **TOP csatorna:** TOP 5, pályacsúcs (pályánként egy üzenet: ha ugyanaz a pilóta 1 órán belül újra javít, a kép frissül csendben; ha más dönti meg, a régi üzenet törlődik, és új jön), heti összefoglaló;
   - **Verseny csatorna:** bejelentő, kvalifikáció, tábla, végeredmény.

   Csatornánként a mező melletti **Mentés** (vagy Enter) menti: a táblázat megkérdezi a Discordot, hogy él-e a
   webhook, és próbaüzenetet küld – a mező alatt azonnal látszik az eredmény („✓ Mentve. A próbaüzenet megérkezett…”,
   vagy pirosan, mi a baj). Ha a cím nem webhook-cím, el sem küldi. **Próbaüzenet:** még egy; **Kikapcsolás:** oda
   nem megy több üzenet.
4. **A képek nyelve** (Magyar / English), **Képek** be/ki (kikapcsolva szöveges kártya), **TOP-üzenet**: pályánként
   vagy egy közös. Kattintásra azonnal a közös táblázatba mentődik (a közösség minden gépére); alatta látszik, mi van
   most a táblázatban. Angolnál a próbaüzenet is angol.
5. **Csatorna cseréje:** az új webhook-címet a mezőbe, **Mentés** – a régi helyére kerül. Rossz vagy üres címnél a
   Mentés kiírja, miért nem mentette.
6. **Szerver-chat nyelve:** a program üzenetei a szerver chatjében (verseny, régi program figyelmeztetése) – gépenként
   állítható, a versenyigazgató gépén számít.
7. **Logó a HUD tetején:** a közösség logójának kép-címe (`https://…png` vagy `jpg`; a képen jobb gomb → Kép címének
   másolása) → **Mentés**. A közösség minden gépén a HUD tetején ez látszik a „CHT DRIFT HUD” felirat helyett (a
   következő belépéskor; ezen a gépen azonnal), alatta előnézet. **Törlés:** újra a felirat. A mérete gépenként
   állítható (HUD beállításai → Logó magassága). A Discord-képeken és a Facebook-képen is ez a logó van – ehhez PNG kép
   kell; ha a képet lecseréled, legkésőbb 6 óra múlva az új látszik.

Minden változtatás a közös táblázat naplójába kerül (a webhook címe maszkolva).

## 5. Szerepek: bírók, közvetítő

- **Admin és felhasználói nézet:** a szerveradmin (a szerver Admins listája, vagy `/admin <jelszó>` a chatben) mindent
  lát; a pilóták nem látják a Pálya fület, a Versenyzők fület, a verseny kezelését és a haladó beállításokat (pontozás,
  Közösség és Discord, Haladó). Az admin a felső sor **Nézet** gombjával megnézheti, mit látnak a pilóták.
- A szerveradmin a játékban, a **Versenyzők** fülön ad bíró vagy közvetítő szerepet (vagy a szerver beállításában a
  `judges` / `broadcasters` sor).
- A bírók látják a pontokat, szavaznak a csatákban, és levonhatnak. A közvetítő gép teljes képernyős közvetítői képet
  kap (Beállítások → Közvetítői HUD).

## 6. Pályaterv

- A szerverről jövő pályaterv magától betöltődik.
- Sajátot a **Pálya** fülön 7 lépésben készíthetsz (szabad kamera: F7). „Feltöltés mindenkinek”: a közösséged minden
  gépe megkapja.
- **A pontozás is a pályatervben van**, ezért mindenkinél ugyanaz; csak szerveradmin változtathatja (Beállítások → Pontozás),
  és a feltöltéssel kapja meg mindenki. Aki mással mér, annak a futása jelölést kap, és nem számít a TOP-ba és a versenybe.
- **Változatok:** ha a zónák, a kapuk vagy a pontozás változnak, új TOP lista indul. A régi lista a Versenyzők fülön egy
  gombbal megnézhető, és a régi legjobb körök a felvételükből az új zónákkal újraszámolhatók (szerveradmin vagy bíró).

## 7. Verseny lebonyolítása

A **Verseny** fülön a versenyigazgató (szerveradmin vagy bíró):
1. kvalifikáció (pilótánként 2 futás, a jobb számít; két kör: előbb mindenki 1. futása, utána ugyanabban a sorrendben
   mindenki 2. futása; a sorrend bajnokságban a fordított állás, különben sorsolt). Sorrendnél csak a hívás után kezdett
   kör számít, a többi „soron kívüli”, egy kattintással beszámítható. A pilóta látja, hogy a futása beérkezett;
2. tábla (Top 4–32);
3. csaták: élesítés, vagy a pilóták beállnak a LEAD- és CHASE-dobozba (3-2-1-RAJT); a 2. futás magától jön;
4. a bírók szavaznak (A / B / One More Time). Egy táblázatban látják a két pilótát, zölddel, ki volt a jobb; szavazáskor a
   fontos jelenetek (indítás, kontaktus, lemaradás) maguktól lejátszódnak 3D-ben, a valódi autókkal, és felülnézetben is;
   alattuk a távolság, a sebesség és a szög grafikonja. Kontaktusnál kiírja, melyik gép látta, és akadozott-e a kapcsolat;
5. a döntés után 10 másodperccel magától jön a következő csata („Most” / „Megállítás”). A jobb kvalifikált választ: LEAD
   vagy CHASE (Ctrl+Shift+L / Ctrl+Shift+C); ha az OMT után sincs többség, a kvalifikáció dönthet.

Az **Ellenőrzés a verseny előtt** listán a hiba mellett ott a javító gomb is, a „Próbaüzenet” megmutatja, melyik gép nem
válaszol. Ha a versenyigazgató gépe újraindul, a verseny ugyanott folytatódik, minden eredménnyel.

Az állás és a végeredmény a Verseny csatornára megy (ha be van állítva). Verseny közben mindenki képernyőjén látszik, ki
fut most és ki a következő. A **Verseny lezárása mindenkinél** gomb minden gépen bezárja a versenyt.

A Verseny fül **Beállítások** részében a verseny beállításai **sablonként** menthetők (a következő fordulóban egy
gombbal betölthetők), és itt állíthatók a **tandem küszöbök** is (① ajtó, ② tükör, a 2 / 5 m-es sávok, a lead és a
chase része, az ① ② ③ súlya) – a verseny alatt minden gépen ugyanazok. A tandem pontjai (lead 60 a zónáiért + chase 40
az ① ② ③-ért) versenyen tájékoztatók: a bírók szavaznak. Ha a versenyigazgató gépe 30 mp-ig nem jelentkezik, a következő bíró
gépe felajánlja az átvételt. A közvetítés a rajthoz hívást („HÍVVA · 3-2-1”) és kvalifikációban azt is mutatja, mennyi
pont kell a továbbjutáshoz.

## 8. Edzés

- **Élő fül:** a pont, a szög, a zónák futás közben; tandem edzés párban (a párok a közös táblázatba kerülnek, és van
  tandem-edzés ranglista; a pont mindkét gépen ugyanaz: a kör végén egyeztetik). Ha valakivel 15 m-en belül együtt mész át a START-on, a program magától tandemként méri; a
  futás után közelség-grafikon mutatja, hol szakadt le a chase.
- **Rajt-dobozok:** aki a társára vár, annak a doboza fölött piros **FOGLALT** áll (kire és melyik futásra vár), és más nem
  indulhat vele; aki egyedül, társ nélkül áll bent, annál zöld **SZABAD**. „Szabad vagyok” (Élő fül vagy Ctrl+Shift+F): a páros
  véget ér, bárki beállhat. Ha a rajt után, még az első zóna előtt úgy értek össze, hogy a kör nullás lenne, rögtön
  **ÉRVÉNYTELEN START** jelenik meg, a futás nem számít, és a dobozok ugyanazt a futást várják újra.
- **Szóló tandem:** egy korábbi futás szellemautója vezet, te chase-elsz (a sajátod, a követett pilótáké, vagy bárkié a
  közösségben). Ha vannak rajt-dobozok, a szellem a LEAD-dobozban áll: állj mellé a CHASE-dobozba, és 3-2-1 után együtt
  indultok. Ha egyedül állsz be, 4 mp múlva magától a legjobb futásod lesz a szellem. 2 kör után a szellem eltűnik
  (Beállítások → Szóló tandem; 0 = marad); vissza: Ctrl+Shift+G vagy az Élő fül gombja. Nem lehet átmenni rajta: ha
  nekimész, kitol magából.
- **Eredmény fül:** a futás részletei, térkép, 3D visszajátszás; egyéni csúcs autónként; zónastatisztika a gépről vagy a
  közös táblázatból. Nullás futás után a hibát okozó 5 mp a képernyő sarkában magától lejátszódik.
- **Gyorsbillentyűk bíróknak:** Ctrl+Shift+1 kamera a LEAD-re, Ctrl+Shift+2 a CHASE-re, Ctrl+Shift+V a saját autódra.
- **Zóna-tipp:** a futás után a HUD megmondja, melyik zónában nyerheted a legtöbbet a pálya TOP 1 futásához képest,
  számokkal („9 km/h-val lassabban érkezel, és 6°-kal kisebb a szöged”); az Eredmény fülön zónánként a táblázat is.
- **Tandem értékszám:** mint a sakkban: 1000-ről indul, erősebb ellenfelet legyőzni többet ér, a versenycsaták is
  beleszámítanak (Élő fül → Tandem-edzés ranglista).
- **TOP:** a közösséged legjobbjai pályánként.
- **A feliratok helye:** Beállítások → Feliratok helye és mérete: a 3-2-1, az üzenetek, a HUD és a visszajátszás doboza
  egérrel a helyére húzható. Beállítások → Visszajátszás képe: fényerő, kontraszt, színek, próbával.
- **VR és több monitor:** VR-ban minden magától a látómező közepére kerül, nagyobb betűkkel (Beállítások → VR), három monitoron
  a középsőre. A fő ablak, a HUD, a pályarajz, a visszanézés és a szellem gombja a kormányra is tehető (Beállítások → Gombok a
  kormányon és a kontrolleren).

## 9. Frissítés

Szerveren magától jön, a 0.10.8-tól kilépés nélkül is: a program a háttérben letölti az új verziót, és amikor állsz, és nem
megy futás, tandem vagy verseny, pár másodperc alatt átvált rá. A futásaid, a pályaterv és a beállításaid megmaradnak; ha az új
verzió hibázna, magától visszaáll a régi. Beállítások → A program frissítése: kikapcsolható, és ott a „Betöltés most” gomb.
A telepített appnál a fő ablak alján látszik a verzió; újabb zip esetén csak felül kell írni (a
beállítások, pályatervek és futások megmaradnak).

## 10. Hibaelhárítás

| Gond | Megoldás |
| --- | --- |
| „Licenc nélküli mód” sáv | Az okát a sáv írja. Szerveren a `licence` sor hiányzik vagy rossz; szerver nélkül a Beállításokba kell a kulcs. Internet nélkül még 7 napig minden működik. Felfüggesztett licencnél írj az eladónak. |
| Nem jelenik meg a program a szerveren | A `[SCRIPT_…]` rész, a link és az idézőjelek pontosan úgy legyenek, mint a 2. pontban; utána szerver-újraindítás. |
| Nem látszik a TOP | Kell internet és érvényes (nem nullás) futás a pályán; néhány perc egy új futás után. |
| Nem menti a Discord-beállítást | Előbb a tulajdonosi kulcs kell. A webhookot csatornánként a saját Mentés gombja (vagy Enter) menti, próbaüzenettel; a mező alatt látszik, mi van beállítva, és ha valami nem jó, miért. |
| Nem jön le a pályaterv | Pálya fül → 1. lépés: a szerverről jövő tervek. Ha üres, nincs feltöltve, vagy nincs internet. |
| Eltér a pont két gépen | A hivatalos pont a pilóta gépéé; amint megjön, minden gép azt mutatja. |
| Lassul a játék | Beállítások → Megjelenítés → Teljesítmény: „Gyorsabb” (automatikusan magától vált, ha kevés a kép másodpercenként). Beállítások → Haladó: teljesítmény és hibanapló. Kapcsold ki, amit nem használsz, vagy a pályarajzot (Ctrl+Shift+Z). |
| Sötét vagy túl világos a visszajátszás képe | Beállítások → Visszajátszás képe → „Próba”, és húzd a Fényerő, Kontraszt csúszkát. |
| Az új verzió nem jön be menet közben | Állj meg, és zárd be a fő ablakot; vagy Beállítások → A program frissítése → „Betöltés most” (alatta látszik, mire vár). Kilépés és visszalépés is hozza. |

## 11. Segítség

- A programban: **Info fül → Segítséget kérek**. A válasz azonnal jön az ismert megoldásokból, és a kérdés (a
  hibanaplóval) az eladóhoz is eljut.
- Vagy válaszolj a vásárláskor kapott e-mailre.

## 12. A licenc szabályai röviden

- Egy licenc **egy közösségé**: a szervereié és a tagjaié.
- A programot, a licenckulcsot és a tulajdonosi kulcsot **tilos továbbadni, megosztani, eladni**, és tilos a programot
  visszafejteni vagy módosítani.
- Minden használat nyomon követhető: a szerver címe, a program verziója, a licenckulcs.
- Szabályszegésnél a licenc **visszatérítés nélkül felfüggeszthető**.
- A részletek: [LICENC_SZERZODES.md](LICENC_SZERZODES.md).

## 13. Adatok

A program a közös táblázatba küldi a futások adatait (pilótanév, Steam ID, autó, pálya, pont, a futás felvétele), a
belépéseket és a hibanaplót. A felvételek 7 nap után véglegesen törlődnek, pályánként (és pályaterv-változatonként) mindenkinek a legjobb köre marad
meg. A részletek: [ADATKEZELES.md](ADATKEZELES.md).

© 2026 buberix · Minden jog fenntartva.
