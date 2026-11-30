---
name: bug-hunting
description: 'Hibavadászat egy kódbázison — egy időszak, feature, projekt vagy service átnézése párhuzamos review-körökkel, a találatok igazolása, ticket minden igazolt hibára, és egy riport. Használd, ha a felhasználó "hibavadászat", "bug hunt", "nézd át az elmúlt X commitot", "keress hibákat/egyértelmű hibákat", "mi romlott el mostanában" jellegű kérést ad. A javítások külön skillben vannak: `bug-fixing`.'
---

# Hibavadászat

Öt szakasz: **fókusz → felderítés → igazolás → ticketek → riport**. A felderítés olcsó és
párhuzamosítható, az igazolás drága és soros. A legtöbb hibát nem a felderítés rontja el, hanem az
igazolás kihagyása — lásd lent a *Tanulságok*at.

A javítás **nem ebben a skillben van**. Amikor a ticketek megvannak, a `bug-fixing` skill veszi át,
akár egy másik sessionben. Ezért a ticketek úgy íródnak, hogy kontextus nélkül is végrehajthatók
legyenek — ez a vadászat legfontosabb tartós terméke, nem a riport.

## 0. A repó tudnivalói

Ez a skill bármely repón fut; ami csak az adott repóra igaz, az a repóban van, nem itt. Mielőtt
bármit futtatnál, olvasd be, ami megvan:

| Fájl | Mit veszel belőle |
|---|---|
| `CLAUDE.md` / `AGENTS.md` | a repó általános szabályai, és hogy hol vannak a lenti fájlok |
| `docs/agents/build-and-test.md` | a főág neve, a forrás- és tesztfájlok mintái, a build és a tesztek parancsa |
| `docs/agents/conventions.md` | a commit-, PR- és merge-szokás, és a **hiba-vetületű konvenciók**: a repó saját hibaosztályai, amiket a felderítő briefbe teszel |
| `docs/agents/issue-tracker.md` | hol élnek a ticketek, hogyan olvasod és nyitod őket, a ticket-szokások (cím nyelve, címkék, assignee) |
| `docs/agents/triage-labels.md` | melyik címke jelenti a „döntésre vár"-t |

Ha egyik sincs meg, ne állj meg: derítsd ki a repóból (főág:
`git symbolic-ref --short refs/remotes/origin/HEAD`; nyelvek: `git ls-files | sed -n 's/.*\.//p' | sort | uniq -c | sort -rn | head`;
szokások: az utolsó néhány merge-elt PR és commit), mondd meg a felhasználónak, mit feltételeztél, és
ajánld fel, hogy futtassa a `/kocsiscs-skills:setup-kocsiscs-skills` parancsot (magadtól nem indíthatod), hogy legközelebb ne kelljen újra kitalálni.

A lenti parancsokban a főág `main`, a forrásminta `<forrásminták>` (pl. `'*.cs' '*.razor'` vagy
`'*.ts' '*.tsx'`), a tesztmappák mintája `<tesztminta>` (pl. `'^test/'`): írd be a repó sajátját.

## 1. Fókusz

Ha a felhasználó megadta a fókuszt, ugorj a 2. pontra. Ha nem, **ne kérdezz üresbe** — nézz körül a repóban,
és ajánlj három-négy lehetőséget `AskUserQuestion`-nel, az elsőt „(javasolt)" jelöléssel. A javaslatot
indokold egy félmondattal: a legtöbb nem átnézett változás, a legnagyobb kockázat, vagy a legfrissebb
release.

A négy tipikus tengely, konkrétumokkal feltöltve:

| Tengely | Hogyan derítsd ki |
|---|---|
| **Időszak** | Mikor volt az előző vadászat? Keresd a nyomát: `git log --grep='bug hunt'`, a korábbi riport-artifact, vagy egy fix-commit sűrűsödés. Az utolsó javítása a bázis. |
| **Feature / branch** | `git branch -r --sort=-committerdate \| head`, nyitott PR-ek (`gh pr list`), vagy egy frissen merge-elt epic. |
| **Alrendszer / service** | `git log --since=... --name-only --pretty=format: \| sed -E 's#^(src/[^/]+)/.*#\1#' \| sort \| uniq -c \| sort -rn` — ahol a churn van. |
| **Teljes projekt** | Nincs bázis, a hatókör az egész `origin/main`. Akkor válaszd, ha a felhasználó ezt kéri, vagy ha nincs nyoma korábbi vadászatnak. Drága, és a találatok nagy része pre-existing lesz — a hatókört rétegezni kell, lásd lent. |

Egyéb érvényes fókusz: egy vendor/integráció, egy réteg (elszámolás, cancellation, lokalizáció),
egy visszatérő hibaosztály, vagy egy konkrét incidens környéke. Ha a felhasználó mást mond, az nyer.

## 2. Alapvonal és hatókör

```bash
git fetch origin main
git log --oneline <bázis>..origin/main | wc -l
git diff --shortstat <bázis>..origin/main
git diff --name-only --diff-filter=d <bázis>..origin/main -- <forrásminták> | grep -vE <tesztminta> > prod.txt
```

**Az integrációs ágról vadássz**, ne a lokális `HEAD`-ről — ha az egy feature branch, a főágon
azóta született commitok kimaradnak, és elavult találatokat fogsz jelenteni.
`--diff-filter=d` kihagyja a törölteket, különben olyan fájlokat osztasz ki, amik már nincsenek.

### Ha nincs bázis — teljes projekt

Teljes projektnél nincs diff, amiből a fájllista jön, és egy körben nem fér el a kódbázis. Rétegezd,
és a rétegeket prioritás szerint vedd sorra, különben a kör elfogy, mielőtt a lényeghez érne:

```bash
git ls-files <forrásminták> | grep -vE <tesztminta> | cut -d/ -f1,2 | sort | uniq -c | sort -rn
git log --since='6 months' --name-only --pretty=format: -- <forrásminták> | grep -vE <tesztminta> | sort | uniq -c | sort -rn | head -40
```

Sorrend: elöl, ahol **pénz, mérés vagy külső adat** folyik (elszámolás, scraper, API-kliens), utána a
legnagyobb churn-ű modulok, végül a ritkán változó, stabil kód. A felhasználónak mondd meg, meddig jutottál
és mi maradt ki — a „félig átnézve, de nem tudjuk, meddig" a legrosszabb végállapot.

Két dolog máshogy működik ilyenkor. A 4. pont **3. kapuja (pre-existing) nem szűr**: itt minden találat
pre-existing, a kapu helyére az kerül, hogy a hiba a jelenlegi hívási láncon **ma is kiüt-e** — van-e
élő hívó, amit nem előz meg guard. És a **precedens-érv megfordul**: ha egy minta tucatnyi helyen
ugyanúgy hibás, az nem „a ház szokása", hanem egy repó-szintű találat — egy ticket a mintáról, a
helyszínek listájával, nem tucatnyi külön ticket.

Mondd meg a felhasználónak a számokat (commit, fájl, sor), mielőtt elindítod a kört. Ha a tartomány nagy
részét egy mechanikus refaktor (nuget-migráció, formázás, átnevezés) teszi ki, azt jelezd —
ott kevés hiba lesz, de a néma szemantikaváltás (blob-útvonal, diszkriminátor, serializer) veszélyes.

## 3. Párhuzamos felderítő kör

Oszd a fájlokat **tematikus** csomagokra (nem ábécé szerint), csomagonként 60–120 fájl, és indíts
minden csomagra egy agentet **egy üzenetben**, hogy párhuzamosan fussanak. 5–10 agent a jó sáv.

Írj egy **közös briefet** egy fájlba, és minden agent azt olvassa el először — így a szabályok nem
sodródnak el agentenként. Minta: `references/hunt-brief.md`. A repó hiba-vetületű konvencióit
(`docs/agents/conventions.md`) másold bele a brief „Repó-specifikus kockázatok" pontjába.

Az agent-promptba csomagonként tedd bele azt is, **mi jellemző arra a területre** (a scraper-csomagnál
parse és lapozás, az elszámolásnál dupla/hiányzó mérés, a Blazornál dialógus-életciklus és
guard-mismatch). Ettől lesz a kör célzott, nem általános.

Amíg futnak, csinálj olyan ellenőrzést, ami nem ütközik velük (pl. lokalizációs kulcs-szinkron,
generált fájl / forrás eltérés) — de ne nézd át ugyanazokat a fájlokat.

## 4. Igazolás — ez a szakasz dönti el, mennyit ér a vadászat

Minden találatnak **négy kapun** kell átmennie, mielőtt ticketet vagy riport-sort kap:

1. **Megvan még a főágon?** A tartományon belül egy későbbi commit már javíthatta. Olvasd be a
   jelenlegi fájlt, ne a diffet.
2. **Tényleg hibás viselkedés?** Nevezz meg konkrét inputot és a rossz kimenetet. Ha nem tudod
   megmondani, mikor romlik el, nem találat.
3. **Nem pre-existing?** Ha a bázis előtt is így volt, kívül esik — kivéve, ha a mostani változtatás
   tette hibássá. Külön listába gyűjtsd, ne dobd el.
4. **Nem volt szándékos?** → lásd alább.

### A szándékosság-ellenőrzés

**Ez a legfontosabb lépés, és ezt hagytuk ki a legdrágább hibával.** A kód önmagában nem mondja meg,
hogy egy hiányzó dolog hiba-e vagy döntés. A döntés jellemzően a kódon *kívül* van:

1. A bevezető commit **teljes üzenete** (`git log -1 --format='%B' <sha>`) — ahol a csapat hosszú,
   indokoló commit message-eket ír, ott a „mit hagytunk ki szándékosan és miért" gyakran itt van.
2. A commit `Fixes #N` / `Refs #N` hivatkozásai — a **ticket törzse és a kommentjei is**.
   A törzs elavulhat: a terv korai állapota lehet benne, a döntés egy későbbi kommentben.
3. A merge-elő PR leírása és **review kommentjei** — itt mondja ki a reviewer, hogy szándékos.
4. Kódszintű jelek: a helyszín körüli komment, `// TODO`, `// by design`, `[SuppressMessage]`
   justification, XML doc.
5. **Precedens**: ha ugyanez a minta a repóban tucatnyi helyen megvan és régi, akkor az a ház
   szokása — legfeljebb repó-szintű ügy, nem ennek a commitnak a regressziója.

Verdikt találatonként: **ÉRVÉNYES** (semmi nem utal szándékosságra — írd le, mit néztél meg),
**ELVETENDŐ** (szó szerinti idézet a forrásból), **BIZONYTALAN** (mi a kétely, és mi döntené el).

Ezt is lehet párhuzamos agentekkel. Ha az igazolás kimarad, a riport tele lesz olyan „hibákkal",
amiket a csapat tudatosan vállalt — és a riport hitelét viszi.

## 5. Szűrés és rangsor

0–100 konfidencia. **75 alatt nem kerül a riportba.** Inkább legyen 20 igazolt találat, mint 60
bizonytalan. Súlyosság a *felhasználói hatás* szerint, nem a kód csúnyasága szerint:

- **Kritikus** — működő funkciót tör el, adatot veszít vagy ront, vagy biztonsági hatása van
- **Komoly** — hibás eredmény, elmaradó elszámolás, használhatatlan funkció
- **Közepes** — rossz alapértelmezés, elmaradó hibakezelés, valós hatású konvenciósértés

A **csendben hibázó** hibák a legértékesebbek: nincs kivétel, nincs piros teszt, csak rossz adat.
Ezeket emeld ki, és ahol tudsz, tegyél melléjük konkrét számot („40 / 751 értékelés").

Sorold fel külön, amit **átnéztél és rendben találtál** — ez megakadályozza, hogy valaki újra átnézze.

## 6. Ticketek — a riport **előtt**

Minden **ÉRVÉNYES** és minden **BIZONYTALAN** találat ticketet kap. Az **ELVETENDŐ**-k nem:
azok a riportban maradnak, az indoklással és a forrással, hogy legközelebb ne kerüljenek elő újra.

A kettő között az a különbség, hogy mit kér a ticket:

| Verdikt | A ticket mit tartalmaz | Kap-e javító PR-t |
|---|---|---|
| **ÉRVÉNYES** | a hibát és egy konkrét `## Fix`-et | igen, a `bug-fixing` elvégzi |
| **BIZONYTALAN** | a hibát és egy **eldöntendő kérdést**, `## Decision needed` szakaszban | nem, amíg nincs döntés |

**A `## Decision needed` szakaszcím szó szerint kötelező** a bizonytalan ticketeken. Ez a jel,
amiből a `bug-fixing` felismeri, hogy nem szabad hozzányúlnia. Ne írd körül „Two possible
directions", „Megbeszélendő" vagy „A vagy B" címmel — két ilyen ticket már átcsúszott a szűrőn.
Ha a projektben van rá címke (`needs-info`, `needs-triage`), tedd rá azt is, de a szakaszcím
akkor is kell.

Ugyanez fordítva: **ÉRVÉNYES ticketre ne írj választást.** Ha a javításnak két járható útja van,
válassz egyet, indokold, és a másikat említsd meg egy mondatban — különben a javító skillnek
kellene döntenie, amire nincs felhatalmazása.

A ticket formátuma: `references/issue-template.md`. A lényeg, hogy **egy üres session is tudjon belőle
dolgozni** — ezért kell bele pontos `fájl:sor`, a bizonyíték, a javasolt javítás diffként, és hogy mi
esik kívül a hatókörén.

Mielőtt tömegesen nyitnál ticketet, **írd ki a darabszámot és a címlistát, és kérdezz rá egyszer**.
Ez kifelé ható, nehezen visszavonható lépés. Ha a felhasználó előre azt mondta, hogy nyisd meg mindet,
ugord át a kérdést.

Azért a riport előtt, mert így a riport már a ticketszámokkal együtt születik. Fordítva minden
ticket- és PR-szám utólagos patch a riporton — egy korábbi vadászatnál ez öt külön javítókört jelentett.

## 7. Riport

Artifact, a `references/report-format.md` szerkezete szerint. Töltsd be az `artifact-design` skillt
a megírás előtt. Minden találat kapjon **sorszámot** (`01`–`NN`, a markupban rögzítve, nem futásidőben
számolva) és horgonyt (`#f07`), hogy hivatkozni lehessen rá. Magyarul, a döntéshozónak írva.

A riportban szerepeljen a ticketszám és az állapot találatonként, és egy panel arról, **mit tanultunk
a vadászatról magáról** — hány találat bizonyult tévesnek és miért. Ez teszi mérhetővé a módszert.

## 8. Átadás

A vadászat itt véget ér. Mondd meg a felhasználónak, hogy a javítások a `bug-fixing` skillel mennek,
és add meg neki, amire annak szüksége lesz: a nyitott ticketek számát, a riport URL-jét, és hogy
melyik ticketek várnak döntésre (azokhoz nem nyúl a javító skill).

## Tanulságok az eddigi vadászatokból

- **Szerzőnként máshol van a szándék.** Aki hosszú, indokoló commit message-et ír, annál a message
  és a ticket mondja meg, mit hagyott ki szándékosan. Aki egysoros subjecttel commitol, annál a
  kódkomment (`// intentionally …`, `[SuppressMessage(..., Justification = "…")]`) vagy a precedens —
  vagy sehol. Nézd meg, ki írta a commitot, és ott keresd az okot.

- **A szándékosság-ellenőrzés kihagyása volt a legdrágább hiba.** Egy találat („a Google Play
  letöltésszám-szerkesztőből hiányzik az ország") téves pozitívnak bizonyult: a kihagyás szándékos volt,
  mert a letöltésszám globális szám — és ez le volt írva a ticket törzsében *és* az implementáló commit
  üzenetében is. A review csak a `git diff`-et nézte.
- **Egy reviewer „ez szándékos volt" kommentje nem feltétlenül zárja le a találatot.** Lehet, hogy a
  *mechanizmus* szándékos, de a *tünet* nyitott kérdés. Kérdezz vissza, ne zárj automatikusan.
- **A tartományon belüli javításokat szűrd ki.** Sok találat már javítva van egy későbbi committal;
  ha ezt nem ellenőrzöd a főágon, zajt szállítasz.
- **Az integrációs ágról vadássz, ne egy feature branch csúcsáról.** Egy vadászat a feature branch
  HEAD-jén futott, ami korábbról ágazott le — 30 integrációs commit kimaradt, és két találat ezért lett
  téves: egy szakaszolt feature „bekötetlennek" látszott (a bekötés már bent volt), egy hiányzó mezőt
  pedig a következő napon már pótoltak.
- **A szakaszolt feature nem hiba.** Ha egy UI beállít valamit, amit senki nem olvas, előbb nézd meg,
  van-e terv- vagy ticket-nyom a szakaszolásról („each phase is independently shippable") — lehet,
  hogy a következő fázis már úton van.
- **A mechanikus refaktor kevés hibát ad, de néma szemantikaváltást igen.** Blob-útvonalat adó metódus
  átnevezése, JSON diszkriminátor változása, serializer-csere — ezeket célzottan kell számolni.
- **A legjobb találatok mintái**: elfelejtett mező egy parse-átíráskor (hamis `0` a hiányzó érték
  helyett), nullable lifted összehasonlítás ami mindig false (`>= x?.Y`), enum helyett rekord
  objektumra csoportosítás, UI ami beállít egy értéket amit senki nem olvas, `catch`-szűrő ami
  rossz oldalról szűr (cancellation vs timeout).
- **Agentek önellenőrzése gyenge**: amit „valószínűleg" mondanak, azt nézd meg magad. A kritikus
  találatokat mindig igazold saját szemmel a fájlban, mielőtt ticketet nyitsz róla.

## Referenciák

- `references/hunt-brief.md` — a felderítő agenteknek adandó közös brief sablonja
- `references/issue-template.md` — a ticket alakja, amiből a `bug-fixing` dolgozni tud
- `references/report-format.md` — a riport-artifact szerkezete és vizuális nyelve
- A repó saját tudnivalói: a `docs/agents/` fájlok (lásd a 0. pontot)
