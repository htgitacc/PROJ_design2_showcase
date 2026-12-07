# Weboldal egy ügyfélleírásból, MI-asszisztenssel

*Az első, szinte önállóan lefutott, sikeres próba (2026. december).
A folyamatot még átvizsgáljuk, változhat.*

## Mi ez?

- Eszközkészlet tervezőknek: az ügyfél leírásából **kész weboldal** lesz.
- A munkát MI-asszisztens (Claude Code) végzi, lépésről lépésre.
- A fontos pontokon **megáll és kérdez**: a döntés az emberé.

## A próbaprojekt

- **Zöld Sarok Kertészet** – kitalált vállalkozás, kitalált adatokkal.
- Bemenet: rövid ügyfélleírás és néhány arculati anyag.
- Kimenet: többoldalas, telefonon is jól használható weboldal.
- A képek egyelőre **feliratos próbaképek**.

## A folyamat

| Lépés | Mi történik? | Ember dolga |
|---|---|---|
| 1. Indítás | a leírásból projekt lesz | célközönség, cél megadása |
| 2. Felhasználók megismerése | kik látogatják, mit keresnek | – |
| 3. Műszaki döntés | milyen technológiával készüljön | – |
| 4. Látványterv | színek, betűk, elrendezés | **jóváhagyás** |
| 5. Építés | elkészül az oldal | – |
| 6. Ellenőrzés | automatikus minőségvizsgálat és javítás | átnézés |
| 7. Közzététel | feltöltés az internetre | **engedélyezés** |

## Közzététel (deployment)

- Tárhely: **Cloudflare**, ingyenes keretben.
- Először egy semleges „Hamarosan” oldal került fel.
- Utána az **előnézet**: a valódi oldal, a keresők elől elrejtve.
- Az éles indítás külön megerősítést kér. A próbát az előnézetnél lezártuk.
- Feltöltés után gépi ellenőrzés: elérhető-e, biztonságos-e, jók-e a címek.

## Eredmény

- ✅ A teljes folyamat végigfutott az előnézetig.
- ✅ A minőségvizsgálat sikeres: mobilos megjelenés, olvashatóság,
  akadálymentesség, sebesség, hibás linkek.
- ✅ Az előnézet működik.
- 🔧 Menet közben talált hibákat (például bejelentkezés távoli gépen,
  rossz webcímek az oldalban) kijavítottuk magában az eszközkészletben.

## Amit még nem próbáltunk ki

- Éles indítás.
- Űrlapon küldött üzenet valódi kézbesítése.
- Valódi fotókkal és valódi ügyféllel.

## Felhasznált eszközök

- **Claude Code** – MI-asszisztens
- **Astro** és **Tailwind CSS** – az oldal építése
- **Cloudflare** – tárhely
- **GitHub** – a munka verzióinak tárolása
