[English](README.md) · **Magyar**

# Heistfall

Harmadik személyű, nyílt világú játék egy kitalált városban, Pearlmontban. Egyedül küldetésekkel, autókkal, buszokkal és körözéssel, barátokkal pedig a Fogd és fuss meccsein. A pénz dollár, és valahol a városban ott van Az Erő Kesztyűje.

A Heistfall a 0.14-es verzióig GYTA néven futott.

A játék alapból angolul szól; a magyar a játék *Beállítások* oldalán és az indítóban választható. Pearlmont feliratai mindkét nyelven angolok.

![A Főtér](fo_ter.jpg)

## Telepítés

1. Töltsd le a **[HeistfallSetup.exe](https://github.com/Ram559/gyongyos/releases/latest/download/HeistfallSetup.exe)** fájlt, és indítsd el.
2. A Windows figyelmeztethet, mert a program nincs digitálisan aláírva. Ilyenkor: *További információ* → *Futtatás mindenképpen*.
3. Az indítóban jobbra fent válaszd a **HU** gombot, ha magyarul szeretnéd (ez a játékra is érvényes), majd nyomd meg a **Telepítés** gombot. Rendszergazdai jog nem kell.

Ezután az asztali **Heistfall** ikonnal indul a játék. Az indító minden alkalommal megnézi, van-e új verzió, és csak a megváltozott részeket tölti le.

**Gépigény:** 64 bites Windows 10 vagy 11, DirectX 12-es videokártya. A ray tracinghez azt támogató kártya kell; kikapcsolható. A képminőség és az élesség a főmenü *Beállítások* oldalán állítható.

## Fogd és fuss

Rablók és rendőrök meccse, alapból 20 perc.

- **Indulás:** a rabló repülőről ugrik ki a város fölött, ott, ahol akar, és ejtőernyővel ér földet. A rendőr a rendőrkapitányságon kezd, ahol öt rendőrautó várja (F: beszállás, H: sziréna); a rablóknak ezek zárva vannak. Kiesés után a rabló helikopterből ugrik újra, a rendőr az őrsre kerül vissza.
- **Rabló:** ládákat nyitsz, boltot és bankot rabolsz, majd a térképen zölddel jelölt helyek egyikén helikoptert hívsz. Csak az a pénz számít, amit kiviszel.
- **Rendőr:** a térképen körök mutatják, merre járt néhány másodperce a három leggazdagabb rabló. Akit megbilincselsz, annak a pénze a tiéd.
- **Bolt:** a kivitt pénz megmarad, és a főmenü *Bolt* oldalán fegyverre, felszerelésre és ruhára költheted. A pisztoly mindig nálad van.

Ha ötnél kevesebb a rendőr játékos, rabláskor gépi rendőrök is jönnek, hogy együtt öten legyenek egy rabló ellen.

A pénz és a megvett dolgok a saját gépeden tárolódnak.

## Meccs barátokkal az interneten

**A házigazda:**

1. A routerben irányítsa a **7777-es UDP** kaput a saját gépére. A gép helyi címét a játék a *Szoba megnyitása* gomb alatt kiírja.
2. A főmenü *Játék* oldalán válassza a *Fogd és fuss* kártyát, a *Szoba nyitása* részben adjon meg jelszót, majd *Szoba megnyitása*.
3. Ha a Windows tűzfal kérdez, engedélyezze a játékot.
4. A szobában látja az internetes címét, ezt küldje el a többieknek.

**A vendég:** *Játék* → *Fogd és fuss* → a *Csatlakozás* részben beírja a címet és a jelszót → *Belépés*. A *Felvétel a listára* gombbal a cím megmarad.

Helyi hálózaton a szobák maguktól megjelennek a listán. Mindenkinél ugyanannak a verziónak kell futnia.

## Irányítás

| Billentyű | Mit csinál |
|---|---|
| W A S D, egér | mozgás, nézelődés, vezetés |
| Shift, Space, C | futás, ugrás (autóban kézifék), guggolás |
| F | be- és kiszállás, autólopás, busz (nyomva tartva: utasként) |
| G | utasként átülés a volánhoz, buszlopás |
| H | duda, rendőrautóban sziréna |
| 1–4 vagy görgő, bal és jobb gomb, R | fegyverváltás, lövés, célzás, újratöltés |
| 5 | Az Erő Kesztyűje, ha megszerezted: bal gomb sugár, jobb gomb lökéshullám, Space nagy ugrás |
| E | küldetés, vásárlás; a Fogd és fussban láda, helikopter, bilincs |
| Space | a Fogd és fussban (rablóként) kiugrás a gépből, ejtőernyő nyitása |
| M, Tab, Esc | térkép, játékosok, menü |

## Források

- Térképadat: © [OpenStreetMap](https://www.openstreetmap.org/copyright) közreműködők (ODbL)
- A játékhoz ebből készített adatfájlok: [terkepadatok](terkepadatok) mappa, szintén ODbL licenccel, szabadon felhasználhatók
- Pearlmont térképrajza nyílt térképadatokból készült
- Kiegészítő épület-alaprajzok: Overture Maps Foundation, Microsoft ML Buildings (ODbL)
- Az épületek megrajzolásához mintául szolgáló fényképek: a [Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:Gy%C3%B6ngy%C3%B6s) fotósai (CC BY-SA és közkincs)
- Domborzat: Copernicus DEM GLO-30 © DLR e.V. 2010–2014 és © Airbus Defence and Space GmbH 2014–2018, a Copernicus program keretében az Európai Unió és az ESA biztosítja; minden jog fenntartva
- Unreal Engine, valamint a City Sample, a Lyra és a Niagara Examples elemei: Epic Games
- Repülőgép: [AN-2 Military](https://www.fab.com/listings/e1e1129f-9ca2-49f9-b43d-d09d68950659), David-SDUK, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), átfestve és átalakítva
- Pisztoly: [Compact 9mm Service Pistol](https://www.fab.com/listings/3f71c1d9-56c3-45f8-b3cf-82494512f573), ablaradi, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), átalakítva
- Helikopter: MH-6 Little Bird Helicopter Animated, Hephaestus Studio (Fab), átfestve
- Gépkarabély: FPS Weapon Bundle, Deadghost Interactive (Fab)
- Lövéshangok: a Lyra (Epic Games) és a Modern Pistols SFX (Sound Kajiya, Fab) felvételeiből keverve
- Fák: European Hornbeam, Quixel Megascans (Epic Games)
- Angol és magyar beszédhangok: MOSS-TTS modellel készült gépi hangok
- Betűk: Barlow és Barlow Condensed, © 2017 The Barlow Project Authors (SIL Open Font License 1.1)

A Heistfall az Unreal® Engine-t használja. Az Unreal® az Epic Games, Inc. védjegye vagy bejegyzett védjegye az Amerikai Egyesült Államokban és máshol. Unreal® Engine, Copyright 1998–2026, Epic Games, Inc. Minden jog fenntartva.

A játékban szereplő üzletek, bankok, benzinkutak és cégek neve kitalált, az intézmények felirata általános; a köztéri szobrok és szökőkutak saját tervek. A szereplők és a történet a képzelet műve, valódi személyhez vagy céghez nincs közük.

A Heistfall önálló, nem kereskedelmi játék, más játékok kiadóihoz nincs köze.
