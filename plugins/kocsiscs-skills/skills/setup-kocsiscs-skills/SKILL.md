---
name: setup-kocsiscs-skills
description: Egy repó beállítása a kocsiscs-skills skilljeihez — megírja a repó docs/agents/build-and-test.md és conventions.md fájlját, kiegészíti az issue-tracker.md-t a ticket-szokásokkal, és mutatót tesz a CLAUDE.md-be. Egy repón egyszer kell futtatni, a bug-hunting és a bug-fixing első használata előtt.
disable-model-invocation: true
---

# A kocsiscs-skills beállítása egy repón

A `bug-hunting` és a `bug-fixing` bármely repón fut, de ami csak az adott repóra igaz, azt a repóból
olvassák: a `docs/agents/` fájlokból. Ez a skill írja meg őket. Nem szkript: nézz körül, mutasd meg,
mit találtál, kérdezd meg, amit nem lehet kitalálni, és csak jóváhagyás után írj.

| Fájl | Ki írja | Mit olvasnak belőle a skillek |
|---|---|---|
| `docs/agents/build-and-test.md` | ez a skill | főág, forrás- és tesztminták, build, teszt, sorvégek |
| `docs/agents/conventions.md` | ez a skill | commit-, PR- és merge-szokás, review-kezelés, a repó saját hibaosztályai |
| `docs/agents/issue-tracker.md` | Matt `setup-matt-pocock-skills`-e; ez a skill egy szakaszt tesz hozzá | hol vannak a ticketek, és a ticket-szokások |
| `docs/agents/triage-labels.md` | Matt setupja | melyik címke jelenti a „döntésre vár"-t |

## 1. Körülnézés

Olvasd be, ami megvan, ne feltételezz:

- `git remote -v`, és a főág: `git symbolic-ref --short refs/remotes/origin/HEAD`.
- `CLAUDE.md` / `AGENTS.md`: van-e már `## Agent skills` szakasz; mire mutat.
- `docs/agents/`: megvan-e már ennek a skillnek vagy Matt setupjának a kimenete.
- **Ahol a repó már leírja a szabályait** (`.claude/rules/`, `CONTRIBUTING.md`, `docs/`, a README
  build-része): ezekre **mutatni** fogsz, nem lemásolni őket — egy szabály egy helyen éljen.
- Nyelvek és fájlok: `git ls-files | sed -n 's/.*\.//p' | sort | uniq -c | sort -rn | head`; hol vannak a
  tesztek; generált fájlok (`*.g.cs`, `generated/`, `dist/`).
- Build és teszt: a build-fájlok (`*.sln`/`*.slnx`, `package.json`, `pyproject.toml`, `Makefile`, …) és a
  CI (`.github/workflows/`) — a CI parancsai a legmegbízhatóbbak.
- Sorvégek: `.gitattributes`, `git config core.autocrlf`, és hogy a fájlok vegyesen CRLF/LF-esek-e.
- Szokások a történetből: `git log -30 --format='%an | %s'` (subject-minta, szerzők), és ha GitHub,
  `gh pr list --state merged -L 10 --json number,title,mergedAt` és `gh api repos/{owner}/{repo} -q '{squash: .allow_squash_merge, rebase: .allow_rebase_merge, merge: .allow_merge_commit}'`.
- **Megy-e commit PR nélkül a főágra?** A főág utolsó ~30 commitjára nézd meg, melyik jött PR-ből:
  `gh api repos/{owner}/{repo}/commits/<sha>/pulls -q '.[].number'` (üres = közvetlen push). Ha van
  ilyen, a „minden PR-en megy" szabály hamis; kérdezd meg, ki és mikor commitol közvetlenül.
- Ticket-szokások: `gh label list`, az utolsó néhány issue címe, assignee-je és szerkezete; és hogy
  működik-e `gh issue view <n> --comments` (ha a token scope-ja kevés, elhasal — ezt fel kell jegyezni).

## 2. Amit találtál, és amit kérdezni kell

**Kezdd azzal, mire jó az egész**, mert a felhasználó lehet, hogy nem emlékszik, mit indított el:
két-három mondatban, hogy a `bug-hunting` és a `bug-fixing` bármely repón fut, és hogy most azt
rögzítjük, ami csak erre a repóra igaz, a `docs/agents/` négy fájljába (a fenti táblázat), hogy a
skilleknek ne kelljen minden futáskor kitalálniuk. Mondd meg, hány szakasz jön (A–D). Utána foglald
össze röviden, mit találtál és mi hiányzik.

Utána szakaszonként haladj, **egy szakasz, egy válasz**. **Minden szakasz elején mondd ki** egy-két
mondatban: melyik fájlba kerül, melyik skill olvassa, és mi romlik el, ha rossz — a kérdés csak ezután
jön. Utána a javaslat, hogy egy szóval el lehessen fogadni; ami a körülnézésből egyértelmű, azt ne
kérdezd, csak mondd ki. Ha egy javaslat eltér a skillek alapértelmezésétől, mondd meg, mitől tér el.

- **A. Build és teszt** → `build-and-test.md`. A `bug-hunting` ebből tudja, melyik ágról és mely
  fájlokon vadásszon; a `bug-fixing` ezzel fordít és tesztel minden javítás után. Ha rossz, a vadászat
  rossz fájllistán fut, vagy a javítás teszteletlenül megy PR-be. Kérdés: a főág, a forrás- és
  tesztminták, a build- és tesztparancs (a leggyorsabb forma, ami még elkapja a hibát), ismert,
  figyelmen kívül hagyható warningok, sorvégek.
- **B. Munka-szokások** → `conventions.md`. A `bug-fixing` ebből tudja, hogyan commitoljon, hány
  ticket mehet egy PR-be, és mit tegyen, ha a review változtatást kér. Ha rossz, a PR-ek nem a repó
  szokása szerint néznek ki. (A skill alapértelmezése: ticketenként egy commit és egy PR, review-ra
  revert commit.) Kérdés: commit subject és törzs, egy commit / ticket, PR kötelező-e, merge-mód,
  review-visszajelzésre revert, új commit vagy force-push.
- **C. A repó saját hibaosztályai** → `conventions.md`. A `bug-hunting` ezeket teszi a felderítő
  agentek briefjébe, hogy célzottan keressék őket. Ezt nem lehet a kódból kitalálni, ezt **kérdezd
  meg**: „Milyen szabály megszegése hiba ebben a repóban, ami máshol nem lenne az?" Ajánlj jelölteket
  abból, amit láttál (`.claude/rules/`, review-kommentek, visszatérő fix-commitok), de a felhasználó dönt.
- **D. Ticket-szokások** → az `issue-tracker.md` `## Ticket habits` szakasza. A `bug-hunting` ezek
  szerint nyitja a ticketeket, a `bug-fixing` ezek szerint olvassa és kommenteli őket. Kérdés: a cím
  nyelve és formája, assignee, a használt címkék, és a `gh` kerülőutak, ha a körülnézésben valami
  elhasalt.

Ha nincs `docs/agents/issue-tracker.md`, javasold, hogy előbb fusson Matt setupja
(`/mattpocock-skills:setup-matt-pocock-skills`), mert az ő skilljei is abból dolgoznak; ha a
felhasználó nem kéri, a D szakaszt írd egy új `issue-tracker.md`-be.

## 3. Vázlat és jóváhagyás

Mutasd meg a megírandó fájlok tartalmát, és engedd szerkeszteni, mielőtt írsz:

- `docs/agents/build-and-test.md` — kiindulás: [build-and-test.md](./build-and-test.md)
- `docs/agents/conventions.md` — kiindulás: [conventions.md](./conventions.md)
- a `## Ticket habits` szakasz, amely az `issue-tracker.md` végére kerül (vagy a meglévő helyére)
- a `CLAUDE.md` / `AGENTS.md` `## Agent skills` szakaszába kerülő két alpont

A repóba kerülő fájlok **angolul** íródnak, hacsak a repó többi dokumentuma nem más nyelvű. A
sablonok `<…>` helyeit mind töltsd ki vagy töröld; ami a repóban már le van írva, oda mutass
(„Build and test commands: see `.claude/rules/csharp.md`").

## 4. Írás

- **Melyik fájlt szerkeszted**: ha van `CLAUDE.md`, azt; különben ha van `AGENTS.md`, azt; ha egyik
  sincs, kérdezd meg, melyik legyen. Soha ne hozd létre a másikat, ha az egyik már megvan.
- A `## Agent skills` szakaszt, ha már van (Matt setupja is ide ír), **helyben egészítsd ki**, ne
  duplikáld. **Új fejléc előtt nézd meg, van-e már hasonló nevű** (pl. `### Conventions and recipes`
  vagy `### Build`): ha igen, a mutatót abba írd egy mondatként, ne tegyél mellé egy majdnem
  ugyanolyan nevűt — két hasonló fejléc közül az agent bármelyiket olvashatja. A két alpont, ha
  nincs ilyen:

  ```markdown
  ### Build and test

  [egy sor: a build és a teszt lényege]. See `docs/agents/build-and-test.md`.

  ### Conventions

  [egy sor: a merge-mód és a legfontosabb szokás]. See `docs/agents/conventions.md`.
  ```

- Az `issue-tracker.md`-ben a meglévő tartalmat ne írd át; a `## Ticket habits` szakaszt tedd a
  végére, vagy cseréld, ha már van.
- **Ne commitolj** magadtól: mutasd meg a `git status`-t és a diffet, és kérdezd meg, mehet-e — egy
  idegen repóban ez a felhasználó döntése (lehet, hogy PR kell hozzá).

## 5. Kész

Mondd meg, mi íródott hova, és hogy a `bug-hunting` és a `bug-fixing` mostantól ezekből dolgozik. A
fájlok kézzel is szerkeszthetők; a skillt újra futtatni csak akkor kell, ha elölről kezdenéd.
