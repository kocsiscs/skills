# A ticket alakja

A ticket a vadászat tartós terméke. A mérce nem az, hogy egy ember megértse — az, hogy
**egy üres session végre tudja hajtani** belőle a javítást, a vadászat kontextusa nélkül.
A `bug-fixing` skill ebből a szerkezetből dolgozik.

Ez az alap. Ami a repó szokása (a cím nyelve, a címkék, az assignee, hogyan nyitod a ticketet), az a
repó `docs/agents/issue-tracker.md` fájljában van, és az nyer.

## Szerkezet

Angolul (vagy ahogy a repó szokása), állító címmel, ami a hibát mondja ki, nem a tünetet kérdezi:

> `Organization limit check is bypassed because the override is nullable`
> `A time series source with no editor fails silently: the proxy logs a warning and renders nothing`

```markdown
Egy-két mondat: mit csinál a rendszer, és miért rossz az.

`path/to/file.ext:NNN`

```<nyelv>
a hibás kódrészlet, pontosan annyi sor, amennyiből látszik a baj
```

Miért rossz: a mechanizmus egy bekezdésben. Mikor üt ki: konkrét input, konkrét rossz kimenet.
Ha a hibához egy nem nyilvánvaló lépés kell (pl. egy feature flag), azt mondd ki.

## Fix

```diff
-a rossz sor
+a jó sor
```

Egy mondat, miért ez a helyes alak — ha van a repóban precedens, nevezd meg a fájlját.

## Found by

Finding NN of the <időszak> bug hunt. Introduced by `<sha>` (#PR).
```

## Kötelező elemek

| Elem | Miért |
|---|---|
| **`fájl:sor`** | a javító skill ezzel találja meg a helyet; sor nélkül keresnie kell |
| **kódrészlet** | ha a sorszám közben elcsúszik, a részlet még azonosítja a helyet |
| **`## Fix` diffként** | enélkül a javító skill újratervez, és mást csinál, mint amit a review gondolt |
| **a bevezető commit** | ebből tudja a javító ellenőrizni, hogy a premissza még áll-e |
| **precedens vagy analóg hely** | a javítás így a ház mintáját követi, nem újat talál ki |

## Amit külön ki kell mondani

**Ami kívül esik.** Ha a javítás környékén van másik defektus, amit nem ez a ticket fed, írd le —
különben a javító skill vagy belecsúszik, vagy kihagyja és senki nem tud róla.

**Ha lappangó.** Ha a hibának ma még nincs hívója (félkész modell, nem bekötött osztály), mondd ki.
Ettől még javítandó, de a sürgősségét ez adja meg.

**Ha a hatókör tágabb a megtalált helynél.** Ha ugyanaz a hiba a fájl négy metódusában megvan,
a ticket a fájlról szóljon, ne egy metódusról.

## Döntést igénylő ticket

A **BIZONYTALAN** verdiktű találat is ticketet kap, de `## Fix` helyett:

```markdown
## Decision needed

A konkrét, eldöntendő kérdés egy mondatban.

Ami mellette szól: … (idézettel, forrással)
Ami ellene szól: … (idézettel, forrással)

Mi dönti el: a konkrét információ, ami hiányzik, és hol lehet megszerezni.
```

Ezekre a `bug-fixing` **nem nyit PR-t**. Jelöld meg őket úgy, hogy a javító skill felismerje —
a `## Decision needed` szakasz jelenléte elég jelzés, de ha a repóban van rá címke
(`needs-info`, `needs-triage`), tedd rá azt is.

## Amire nem nyitunk ticketet

- **ELVETENDŐ** találat (szándékos, precedens, vagy már javítva) — ez a riportban marad,
  az indoklással és a forrással, hogy legközelebb ne kerüljön elő újra.
- Pre-existing hiba, ami kívül esik a vadászat tartományán — külön listában a riportban,
  és ha érdemes, külön ticketben, de nem a vadászat terméke.
