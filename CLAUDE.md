# Návod: pridanie receptu

Celá schéma, jednotky, tagy a fotky sú v [README.md](README.md) (sekcia „Adding a recipe“). Toto je skrátený postup, aby sa nemuselo zakaždým hľadať.

## Postup

1. **Vstup**: používateľ zvyčajne pošle text receptu (často skopírovaný z Instagramu, inokedy screenshot alebo URL) a odkaz na zdroj. Instagram sa nedá stiahnuť, takže sa vychádza len z vloženého textu.
2. **Súbor**: `recipes/<slug>.md`, slug malými písmenami bez diakritiky, slová oddelené pomlčkami (`medovniky.md`, `kuracia-ryzova-miska-street-corn.md`). Najprv over, že taký recept ešte neexistuje (`ls recipes | grep …`).
3. **Jazyk**: všetko po slovensky. Český alebo anglický recept prelož. Postup písať v 1. osobe množného čísla („pečieme“, „premiešame“), °C s medzerou (`170 °C`), rozsahy s pomlčkou (`10–15 minút`).
4. **Frontmatter** (vzor nižšie):
   - `title`, `description` (jedna veta, čím je jedlo zaujímavé) a `ingredients` sú povinné. Polia, ktoré schéma nepozná, build zamietne.
   - `servings`, `prepTime`, `cookTime` vyplň, len ak sú v zdroji alebo sa dajú rozumne odhadnúť. Odhad spomeň používateľovi.
   - `source`: URL príspevku, alebo text (`Instagram @autor`, `babka`).
   - Suroviny: `{ qty, unit, item, note }`. Len povolené jednotky: `g, kg, ml, l, ks, lyžica, lyžička, štipka, strúčik, hrnček, hrsť, plechovka, balenie`. Kusové veci = `ks` (vajcia: `qty: 2, unit: ks`, gramáž do `note`). Bez množstva („soľ podľa chuti“) len `item` + `note`. Note s čiarkou alebo dvojbodkou daj do úvodzoviek.
   - Suroviny použité len v postupe (žĺtok na potretie, olej na panvicu) tiež pridaj do zoznamu, kvôli nákupu.
   - Skupiny (`group:`) použi, keď má recept časti (cesto / poleva, marináda / omáčka).
5. **Tagy**: kvôli dlaždiciam na úvodnej stránke treba aspoň jeden z: `hlavné jedlo`, `polievka`, `dezert` alebo `pečenie` (Sladké), `raňajky`. Ďalšie podľa chuti iba z existujúcich: `kuracie, mäso, ryby, cestoviny, vegetariánske, ázijské, tacos, šalát, rýchlovka, slovenské, omáčka, vianoce, zemiaky`. Nové tagy nevymýšľaj bez dôvodu.
6. **Telo**: očíslované kroky (jeden krok = jedna obrazovka v režime varenia), potom `## Poznámky` s tipmi, variantmi, skladovaním a výživovými hodnotami zo zdroja. Osobný príbeh zo zdroja stačí zhrnúť do jednej vety.
7. **TODO**: ak je jedlo v [TODO-RECEPTY.md](TODO-RECEPTY.md), presuň ho do sekcie „Už sú na stránke“ s odkazom na nový súbor.
8. **Kontrola**: `npm run build` musí prejsť (validuje všetky recepty a vypíše súbor a pole s chybou).
9. **Commit a push** rovno na `main` bez pýtania. Správa po anglicky: `Add <názov> recipe` (napr. `Add medovníky (Christmas gingerbread) recipe`), pri viacerých `Add N recipes (…)`. Push spustí deploy na GitHub Pages, ktorý trvá asi minútu.

## Vzor

```markdown
---
title: Medovníky
description: Tradičné vianočné medovníky s perníkovým korením, lesklé od žĺtka a mäkké.
prepTime: 30
cookTime: 15
tags: [dezert, pečenie, vianoce]
source: https://www.instagram.com/p/DgadS7LgbSk/
ingredients:
  - group: Cesto
    items:
      - { qty: 400, unit: g, item: hladká múka }
      - { qty: 2, unit: ks, item: vajce, note: asi 100 g }
      - { qty: 5, unit: lyžička, item: perníkové korenie, note: "škorica, aníz, fenikel" }
  - group: Na potretie
    items:
      - { qty: 1, unit: ks, item: žĺtok }
---

1. Zo všetkých surovín vypracujeme hladké cesto.
2. Pečieme pri 170 °C s ventilátorom 10–15 minút.

## Poznámky
- Tip alebo variant.
```

## Užitočné súbory

- [src/lib/schema.ts](src/lib/schema.ts): zod schéma a zoznam `UNITS`.
- [src/lib/courses.ts](src/lib/courses.ts): dlaždice a chipy na úvodnej stránke (ktoré tagy kam patria).
- [src/lib/ingredientEmoji.ts](src/lib/ingredientEmoji.ts): emoji pri surovinách podľa názvu (neznáme dostanú 🥄).
- [src/components/CategoryIcon.tsx](src/components/CategoryIcon.tsx): ikony a farby tagov.
- Fotky: `public/images/<slug>.webp`, v recepte `image: /images/<slug>.webp`.
