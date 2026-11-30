---
name: bug-fixing
description: Precíziós javítás nyitott hiba-ticketekből — ticketenként egy ág, egy commit és egy PR, build és teszt után. A `bug-hunting` által nyitott ticketekre készült, de bármilyen jól megírt hiba-ticketből dolgozik, üres sessionben is. Használd, ha a felhasználó "javítsd a ticketeket", "fixáld a hibavadászat találatait", "nyiss PR-t a #NNNN-re", "dolgozd le a nyitott hibákat" jellegű kérést ad.
---

# Precíziós javítás ticketekből

Ez a skill **végrehajt, nem review-zik**. A ticketben benne van, mi a hiba és mi a javítás —
a te dolgod ellenőrizni, hogy a premissza még áll, elvégezni pontosan azt, és szállítani.

A legfontosabb képességed itt a **nemet mondás**: ha a ticket premisszája már nem igaz,
állj meg és jelentsd. Egy felesleges PR drágább, mint egy kihagyott.

## 0. A repó tudnivalói

Ez a skill bármely repón fut; ami csak az adott repóra igaz, az a repóban van. Az első ticket előtt
olvasd be, ami megvan: `CLAUDE.md` / `AGENTS.md`, és a `docs/agents/` alól a `build-and-test.md`
(főág, build, tesztek), a `conventions.md` (commit-, PR- és merge-szokás, review-kezelés), az
`issue-tracker.md` (hogyan olvasod és kommenteled a ticketet) és a `triage-labels.md` (melyik címke
jelenti a „döntésre vár"-t). **Ahol ezek mást mondanak, mint a lenti alapértelmezés, azok nyernek.**

Ha hiányoznak, nézd meg az utolsó néhány merge-elt PR-t és commitot, hogy a formát eltaláld, mondd
meg a felhasználónak, mit feltételeztél, és ajánld fel, hogy futtassa a `/kocsiscs-skills:setup-kocsiscs-skills` parancsot (magadtól nem indíthatod).

## 1. Mit javítasz — a hatókör kötelezően explicit

**Soha ne a „minden nyitott, nekem osztott ticket" halmazzal dolgozz.** Egy élő repóban ez
hatvan-százféle dolgot jelent: régi tickete(ke)t, más emberek munkáját, specifikációkat,
döntésre váró kérdéseket. Egy éles példában `gh issue list --assignee <user> --state open`
**63 találatot** adott, amiből 13 tartozott az aktuális körhöz.

A hatókör az alábbiak egyike, ebben a sorrendben:

1. **Konkrét ticketszámok**, amiket a felhasználó megadott — ez a legtisztább.
2. **Egy riport ticketlistája** — a `bug-hunting` riportja felsorolja a ticketszámokat
   találatonként; vedd onnan. Ha a felhasználó riport URL-t adott, olvasd be és szedd ki a számokat.
3. **Egy címke vagy egy számtartomány**, ha a projektben van ilyen konvenció
   (pl. egy vadászat ticketjei egymás után kaptak számot).

Ha egyik sincs meg, **kérdezd meg**, ne találgass és ne globbolj. Egy rossz hatókörű futás
tucatnyi felesleges PR-t nyit idegen tickete(k)re.

Amikor megvan a lista, szűrd tovább — ez a **második** védvonal, nem az első:

- **`## Decision needed`** szakasz a törzsben, vagy `needs-info` / `needs-triage` címke →
  döntésre vár, nem javításra. Hagyd ki.
- A törzs döntést kínál fel („two possible directions", „A vagy B", „megbeszélendő") explicit
  `## Decision needed` szakasz nélkül → **akkor is hagyd ki**, és jelezd a felhasználónak, hogy a
  ticket formája félrevezető. A marker hiánya nem jelenti, hogy el van döntve.
- Van már **nyitott PR** rá (`gh pr list --search "<szám> in:body"`) → hagyd ki.
- A ticketben nincs `## Fix` vagy azzal egyenértékű, konkrét javaslat → ez nem végrehajtható
  ticket; kérdezz rá, ne tervezd meg helyette.

Végül írd ki, mit fogsz csinálni: hány ticket, milyen sorrendben, és mit hagytál ki miért.
Súlyosság szerint haladj, és ha több ticket **ugyanazt a fájlt** érinti, azokat egymás után
vedd, hogy ne ütközzenek az ágak.

## 2. Ticketenként: premissza-ellenőrzés

**Mielőtt bármit szerkesztenél.** A ticket lehet napokkal korábbi; azóta javíthatták.

Olvasd be a ticket törzsét **és a kommentjeit** az `issue-tracker.md` szerint, és frissítsd a főágat.
GitHubon például:

```bash
gh api repos/<owner>/<repo>/issues/<n> -q .body
gh api repos/<owner>/<repo>/issues/<n>/comments -q '.[] | "--- \(.user.login)\n\(.body)"'
git fetch origin main
```

Ellenőrizd a főágon, nem a lokális munkamásolaton:

1. **A hibás kód ott van még?** Olvasd be a ticketben megnevezett fájlt. Ha a sorszám elcsúszott,
   a kódrészlet alapján keresd meg. Ha a hibás alak már nincs meg — **állj meg**.
2. **A javaslat még értelmes?** Ha a környező kód átalakult, és a ticket `## Fix`-e nem illeszkedik,
   ne improvizálj nagyot: jelezd a felhasználónak, mi változott, és kérdezd meg, hogy a ticket szándéka
   szerint mi a helyes javítás.
3. **Nincs-e azóta komment**, ami felülírja a ticketet? Ez gyakori: a szerző jelzi, hogy szándékos
   volt, vagy hogy máshogy kéri.

Ha megállsz, **kommenteld a ticketre, mit találtál**, és javasold a lezárást — ne hagyd nyitva
anélkül, hogy a következő ember ugyanezt kiderítse újra.

## 3. Ág, javítás, commit

Ticketenként **külön ág a főágról**, külön PR. Ne kötegelj: egy reviewer-kifogás így egyetlen
javítást tart vissza, nem hármat.

```bash
git fetch origin main
git switch -c fix/<rövid-beszédes-név> origin/main
```

A javítás **precíziós**: csak azok a sorok, amik a hibát hordozzák. Amit nem szabad:

- „menet közben" rendet rakni a fájlban, átnevezni, formázni;
- a hibával szomszédos másik defektust **csendben** belejavítani — ha indokolt, javítsd, de
  **mondd ki a PR leírásában** egy külön szakaszban;
- a ticketben leírt javítástól eltérni anélkül, hogy leírnád, miért.

Illeszkedj a repó mintájához: ha a ticket megnevez analóg helyet, nézd meg, és ugyanúgy csináld.

## 4. Build és teszt

Mindig fordítsd le az érintett projektet, és futtasd a kapcsolódó teszteket, a `build-and-test.md`
parancsaival (ha nincs, a repó README-je, CI-konfigja vagy build-fájljai alapján). Ha nincs teszt az
érintett helyen, mondd ki a PR-ben, hogy nincs — ne hallgass róla.

Ha a javításhoz **ésszerű tesztet lehet írni** (tiszta logika, modell, parser), írd meg.
UI-ra, hálózati hívásra, élő adatra épülő viselkedésnél ne erőltesd; ott írd le, mi lenne a
kézi ellenőrzés.

## 5. Commit és PR

Commit: a repó subject-konvenciója szerint (`conventions.md`), utána indokoló törzs, és a ticket hivatkozása
(`Fixes #NNNN`). **Ticketenként egy commit.** A session attribúciós trailerét tedd rá.

PR-leírás szerkezete:

```markdown
Closes #NNNN

Egy bekezdés: mit csinált rosszul, mi a következménye.

```diff
a javítás
```

Miért ez a helyes alak; ha van precedens a repóban, nevezd meg.

## Verification
Mi futott le (build, tesztek) és mi nem, és miért nem.
```

Ha a `gh pr edit` vagy a `gh issue view --comments` jogosultság hiányában elhasal (pl. a tokenből
hiányzik a `read:project` scope), használj `gh api`-t; ha a repó `issue-tracker.md`-je leírja a
kerülőutat, azt.

## 6. Review-visszajelzés

Ha a PR-re változtatást kérnek (az alapértelmezés; ha a `conventions.md` mást mond, az nyer):

- **revert commit, ne force-push** — így a reviewer kommentje a helyén marad, és látszik, hogy
  reagáltál rá;
- ha a kifogás arra megy, hogy a hiba nem is hiba, azt **ne vitasd** — állítsd vissza, és a
  ticketben rögzítsd, mi hangzott el. Ha a kifogás csak a mechanizmusra vonatkozik, de a tünetre
  nem válaszol, azt mondd ki, és kérdezz vissza a PR-en;
- approved PR-en ne változtass érdemben; új igény = új ticket.

## 7. Zárás

Merge után — vagy ha a felhasználó merge-öl — ellenőrizd, hogy a ticket lezárult-e, és **vezesd át a
riportban** a státuszt, ha van riport. Három állapotot külön kezelj: *PR-en*, *merge-elve*,
*visszavonva/elvetve*. Nem ugyanaz, és a riport olvasója ebből tudja, mi van kint élesben.

A végén adj egy rövid összesítést: hány ticket, mi ment PR-be, mi akadt el és miért.

## Tanulságok

- **A hatókör a legveszélyesebb pont.** Egy repóban 63 nyitott ticket volt a felhasználóra osztva,
  miközben az aktuális kör 13-ból állt. Hatókör nélkül futtatva a skill idegen ticketekre,
  specifikációkra és döntésre váró kérdésekre nyitott volna PR-t.
- **A döntést igénylő ticket nem mindig van megjelölve.** Két ilyen ticket „## Two possible
  directions" és „## Relation to #NNNN" szakasszal íródott, `## Decision needed` nélkül — a
  szűrő nem fogta volna meg őket. Ha a törzs választást kínál, az döntés, akármi a szakasz címe.
- **Kétszer is előfordult, hogy a ticket premisszája már nem állt**: az egyik hibát a szerző a
  következő napon javította, a másik egy szakaszolt feature pillanatfelvétele volt, aminek a
  bekötése időközben landolt. Mindkettőre felesleges PR született volna premissza-ellenőrzés nélkül.
- **A kötegelt PR drága.** Három javítás egy PR-ben: a reviewer egyre kért változtatást, és ez
  mindhármat visszatartotta. Külön PR-ekkel a többi azonnal mehetett volna.
- **A „szomszédos defektust is megjavítom" csapda.** Egy javítás mellé becsúszott egy második,
  logikailag összetartozó változtatás — a reviewer azt kérte vissza, és ettől az egész PR állt.
  Ha belejavítasz, külön commit és külön szakasz a leírásban.
- **Build hibátlan ≠ kész.** Ha nincs teszt a javított helyen, írd le. Egy vadászat során a
  javítások nagyobb részét semmilyen teszt nem fedte, és ezt a PR-ekben ki kellett mondani.

## Referenciák

- `../bug-hunting/references/issue-template.md` (e skill mappája mellett, ugyanebben a pluginban) —
  a ticketek alakja, amiből dolgozol
- A repó saját tudnivalói: a `docs/agents/` fájlok (lásd a 0. pontot)
