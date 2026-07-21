# Realni Svet — Voxel Survival

Single-player voxel sandbox igra v brskalniku. Igralna mehanika je enaka Minecraftu
(gradnja, rudarjenje, crafting, dan/noč, inventar), a vsi bloki/materiali so teksturirani
proceduralno tako, da posnemajo videz **realnih materialov** (prst, kamen, les, ruda, voda)
namesto kartoonskega pixel-art stila.

Igra teče kot **ena sama HTML datoteka** (`index.html`) — brez build koraka, brez strežnika,
brez zunanjih slikovnih datotek (vse teksture se generirajo v brskalniku). Uporablja
[Three.js](https://threejs.org/) naložen prek CDN.

## Igraj lokalno

Ker igra uporablja ES module (`import * as THREE from 'three'`), je brskalniki iz varnostnih
razlogov ne bodo pognali direktno iz `file://`. Zaženi lahko lokalni strežnik:

```bash
# Python (že nameščen na večini sistemov)
python3 -m http.server 8000
# nato odpri http://localhost:8000
```

ali z Node:

```bash
npx serve .
```

## Igraj online prek GitHub Pages (brezplačno gostovanje)

1. Ustvari nov **javni** repozitorij na GitHubu (npr. `realni-svet`).
2. Naloži vanj `index.html` (in ta `README.md`) — na primer:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Realni Svet — voxel survival game"
   git branch -M main
   git remote add origin https://github.com/<tvoj-username>/realni-svet.git
   git push -u origin main
   ```
3. V repozitoriju pojdi na **Settings → Pages**.
4. Pod "Build and deployment" izberi **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, klikni **Save**.
5. Po ~1 minuti bo igra dostopna na:
   `https://<tvoj-username>.github.io/realni-svet/`

Ni potrebnega build koraka, Jekyll konfiguracije ali strežnika — `index.html` v root mapi zadostuje.

## Kontrole

| Tipka / Miška | Akcija |
|---|---|
| WASD | Premikanje |
| Miška | Gledanje okoli |
| Presledek | Skok (/ plavanje navzgor v vodi) |
| Shift | Tek |
| Levi klik | Podiranje bloka |
| Desni klik | Postavljanje izbranega bloka |
| 1–9 | Izbira predmeta v hotbaru |
| E | Odpri/zapri izdelovanje (crafting) |

## Kaj je implementirano

- Proceduralno generiran svet (96×48×96 blokov) z višinami, biomi (travniki/puščava/plaža),
  vodo, drevesi in rudo (premog/železo/zlato) glede na globino
- Prvoosebni pogled, gravitacija, kolizija, plezanje/skakanje, plavanje
- Podiranje in postavljanje blokov z inventarjem (9-slotni hotbar)
- En osnoven crafting recept (les → deske) kot demonstracija sistema
- Dan/noč cikel (~3 min krog) z dinamično osvetlitvijo in nebom
- Ambientne živali, ki se naključno sprehajajo po svetu
- Padec s previsoke višine povzroči poškodbe (health bar)
- Samodejno shranjevanje (vsakih 20s + ob zapiranju strani) v `localStorage`,
  gumb za ročno shranjevanje in za nov svet

## Znane omejitve / ideje za nadgradnjo

- Ni sovražnih bitij ali borbe — živali so zgolj ambientalne
- Samo en crafting recept (lahko dodaš poljubno v `RECIPES` array v kodi)
- Ni orodij z durability/hitrostjo rudarjenja — vsi bloki se podrejo takoj
- Trava nima ločene teksture zgoraj/ob straneh (poenostavljeno zaradi enotnega
  materiala na blok tip)
- Svet je fiksne velikosti (96×96), ne neskončen kot v pravem Minecraftu
- Shranjevanje je vezano na brskalnik (localStorage) — ne deli se med napravami

Vse zgornje je enostavno razširiti v `index.html` — koda je razdeljena na jasne sekcije
(noise / world data / meshing / player / UI / save-load / main loop).
