# Riport-formátum

A bevált alak egy **lapozható deck** artifact, a döntéshozónak írva. Nem a találatok listája,
hanem egy állapotjelentés: mi romlott el, mit okozott, hol tartunk vele.

Töltsd be az `artifact-design` skillt a megírás előtt. Az alábbi a szerkezet, nem a stílus —
a vizuális nyelvet minden vadászatnál választhatod újra, de a szerkezet maradjon.

## Öt dia

### 1 — Címlap
Eyebrow (`Állapotjelentés · <dátum>`), két soros `h1` (a második sor accent színnel), egy mondat lede.
Négy statisztika-csempe: **talált hiba / javítva a mainen / PR-en / nyitott**. Alatta egy arányos
`statusbar` (flex-arányok a három állapotra) + jelmagyarázat. Meta-sor: időszak, ticket-tartomány,
„állapot: GitHub és origin/main, `<dátum>`". Végül billentyű-hint (`→` `←`).

### 2 — A legnagyobb hatású hibák
Kártyarács (3 oszlop). Kártyánként: ticketszám, súlyosság-mérő, cím **a hatásról, nem a kódról**,
és vagy egy mondat, vagy egy **nagy szám** a konkrét kárral (`40 / 751 értékelés`).
Lábléc: állapot-pill + commit/PR hivatkozás.

A lede mondja ki a közös mintát, ha van: *„Az első öt csendben hibázott: nem volt kivétel, riasztás
vagy piros teszt, az adat viszont hiányzott vagy hibás volt."*

### 3 — Hol voltak a hibák
Kétoszlopos: bal oldalt vízszintes sávdiagram területenként, a sáv **állapot szerint szegmentálva**
(javítva / PR-en / nyitott), skálával és jelmagyarázattal. Jobb oldalt panel: súlyosság szerinti
bontás három sorban, alatta egy bekezdés arról, hol áll a magas súlyú halmaz.

A dia címe legyen állítás, ne kategória: *„Az adatforrások viszik a legtöbbet."*

### 4 — Teljes lista
Szűrő-chipek darabszámmal (Mind / Javítva / PR-en / Nyitott / Elvetve), majd egy táblázat
terület szerinti csoportsorokkal. Öt oszlop:

| Ticket | Hiba | Mi volt a hiba | Hogyan javítottuk | Állapot |
|---|---|---|---|---|
| szám + súlyosság-mérő | félkövér cím + egy soros „mit érint" | történet, végén `Hatás` címkével | `PR-ben` / `Irány` címke, `callout` a nyitott kérdéshez | pill + commit/PR ref |

A „Mi volt a hiba" **prózában** íródik, nem kódrészletként: mit csinált a rendszer, miért, és mi lett
belőle. Kódot csak akkor idézz, ha egy azonosító nélkül nem érthető.

Nyitott tételnél a negyedik oszlop a javítás **irányát** adja, és ha döntés kell, azt `callout`-ban
kérdésként fogalmazd meg.

### 5 — Teendők
Panelek: **Nyitott, magas súlyú** (kiemelt kerettel), **Review-ra vár**, **Megbeszélendő**,
**Ütemezhető**, és ha van, egy széles panel a karbantartási sorozatnak. Panelenként ticket-link +
egy mondat, hogy mi a következő lépés vagy mi a kérdés.

## Mechanika

- `scroll-snap-type: y proximity` a `html`-en, diánként `min-height: 100svh` és `scroll-snap-align: start`.
- Fix navigáció jobb alul: előre/hátra gomb + pozíció (`3 / 5`), `IntersectionObserver`-rel frissítve.
- Billentyű: `→` `←` `PgDn` `PgUp`; input/gomb fókuszban ne nyeld el.
- `@media print`: snap ki, nav és szűrők rejtve, diánként oldaltörés, `tr { break-inside: avoid }`.
- Telefonon: `min-height: auto`, snap ki, a rácsok egy oszlopba.

## Sorszámozás és hivatkozhatóság

Minden találat kapjon **sorszámot** (`01`…`NN`) és `id="f07"` horgonyt, a sorszám legyen link a
saját horgonyára. A sorszám a markupban rögzített, **nem futásidőben számolt** — különben szűréskor
átszámozódik, és a hivatkozás elromlik. A ticket-táblázat is a sorszámokra hivatkozzon.

## Állapot-szótár

Ne mosd össze a „kész a javítás" és a „kint van" állapotot:

| Pill | Jelentés |
|---|---|
| **Javítva / Merge-elve** | a `main`-en van, az issue lezárva |
| **PR-en** | a javítás kész, review-ra vár |
| **Részben** | a találat egy része javítva, a többi nyitott |
| **Nyitott** | nincs javítás |
| **Elvetve** | téves pozitív vagy dokumentáltan szándékos — az indoklással és a forrással együtt |

Az **Elvetve** tételeket ne töröld a riportból. A „megnéztük és nem hiba" ugyanolyan eredmény,
és megakadályozza, hogy legközelebb újra bekerüljön.
