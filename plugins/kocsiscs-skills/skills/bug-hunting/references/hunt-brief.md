# Felderítő brief — sablon

Írd ki egy fájlba, és minden felderítő agent **ezt olvassa el először**. Így a szabályok nem
sodródnak el agentenként. A `<...>` helyeket töltsd ki.

---

# Hibavadászat – közös brief

Repo: `<útvonal>`. Bázis commit: `<sha>` (`<dátum>`). Cél: `<HEAD vagy sha>`.
Az ezt megelőző időszakot egy korábbi vadászat már átnézte — CSAK a `<bázis>..<cél>` tartományban
keletkezett/módosult kódot vizsgáld.

## Feladat

A rád bízott fájllistán keress **egyértelmű, bizonyítható hibákat**. Nem stílus-review.
Prioritás sorrendben:

1. **Korrektség** — null reference, off-by-one, rossz feltétel (`&&`/`||`, fordított reláció),
   copy-paste hiba (rossz változó), hiányzó edge case (üres lista/string), rossz mértékegység vagy
   konverzió, elfelejtett `break`/`return`, rossz default érték, **hiányzó mező egy parse-átíráskor**
   (különösen, ha `?? 0` fedi el a hiányt).
2. **Async / megszakítás** — el nem várt (fire-and-forget) aszinkron hívás, szinkron várakozás
   aszinkron műveletre, a megszakítás jelének továbbadása hiányzik, a megszakítás lenyelése vagy
   fordítva: olyan hibakezelés, ami a hívó saját megszakítása helyett a kivétel *típusára* szűr, és
   így a timeoutot is megszakításnak veszi. (.NET-ben pl. `async void`, `.Result`, hiányzó
   `cancellationToken`, `OperationCanceledException`-szűrő.)
3. **Erőforrás / állapot** — le nem zárt erőforrás, kérésenként új HTTP-kliens, nem szálbiztos
   kollekció, memóriacache több példányos környezetben, statikus módosítható állapot.
4. **Security** — hiányzó auth / IDOR, injection, path traversal, SSRF, titok logba,
   LLM prompt injection (user adat system message-ben), LLM outputból jövő lista elemszám-korlát hiánya.
5. **Néma szemantikaváltás** — perzisztált alak megváltozása migráció nélkül: JSON diszkriminátor,
   tárolási útvonalat adó metódus átnevezése, serializer-csere, enum átszámozása, új kötelező mező.
6. **Repó-specifikus kockázatok** — `<a docs/agents/conventions.md hiba-vetületű konvenciói, pl.
   elszámolás/mérés, lokalizációs fájlok szinkronja; ha nincs ilyen fájl, töröld ezt a pontot>`

## Módszer

- Fájlonként `git diff <bázis>..<cél> -- <fájl>`; a legnagyobb churn-ű fájlokkal kezdd.
- **Minden találatot ellenőrizz a jelenlegi tartalmon** (olvasd be a fájlt) — egy későbbi commit már
  javíthatta. Ami javítva van, azt NE jelentsd.
- Ha egy hívott metódus szemantikája dönti el, hogy hiba-e, nézz rá a definíciójára. Ne tippelj.
- Ha a hiba nevezhető konkrét inputtal és konkrét rossz kimenettel, az találat. Ha nem, dobd el.

## Szűrés

- 0–49: hamis pozitív / pre-existing / nitpick / fordító megfogja → kihagyandó
- 50–74: csak ha a kódból egyértelműen igazolható
- 75–100: valós, igazolható hiba → jelentendő

Pre-existing kódot NE jelents, kivéve ha a mostani változtatás tette hibássá — de gyűjtsd külön listába.

## Kimenet

Magyarul, tömören, legfeljebb 8 találat, súlyosság szerint csökkenő sorrendben:

```
### [Súlyosság: Kritikus|Komoly|Közepes] Rövid cím
**Fájl:** `path/to/file.ext:NNN`
**Commit:** <rövid hash>
**Probléma:** 1-2 mondat — mikor, milyen inputra, mi a rossz kimenet.
**Javítás:** 1 mondat / rövid kódrészlet.
**Konfidencia:** NN
```

A végén sorold fel, **mit néztél meg és találtál rendben** — hogy ne nézze át újra senki.
Ha nincs 75+ találat, írd: „Nincs érdemi találat." Ez elfogadható válasz; ne tölts fel a riportot zajjal.
