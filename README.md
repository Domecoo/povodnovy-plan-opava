# Povodňový plán Opava – webová mapa

Webová mapová aplikácia k cvičeniu KGI/GIKRI 4: scenáre povodne na Opave a Moravici
(hladina +2 / +3 / +4 m nad úrovňou toku). Obsahuje zaplavené budovy a komunikácie s hĺbkou vody, stav mostov,
evakuačné trasy, obchádzky a evakuačné miesta.

Autori: František BRANDEJS, Dominik FILÍPEK, Antonín SKÁCEL · KGI/GIKRI, 2026

## Zverejnenie cez GitHub Pages

1. Na GitHube vytvorte nový verejný repozitár (napr. `povodnovy-plan-opava`).
2. Nahrajte doň **obsah** tohto priečinka (súbor `index.html` a priečinky `data`, `img`, `basemap`, aj súbor `.nojekyll`)
   – napr. cez *Add file → Upload files* (presuňte súbory myšou) alebo cez `git push`.
3. V repozitári otvorte *Settings → Pages*, v časti *Build and deployment* zvoľte *Deploy from a branch*,
   vetvu `main` a priečinok `/ (root)` a uložte.
4. Po 1–2 minútach bude mapa na adrese `https://<váš-účet>.github.io/povodnovy-plan-opava/`.

Odkaz na konkrétny scenár: pridajte na koniec adresy `#h2`, `#h3` alebo `#h4`.

## Podkladové mapy

- Na GitHub Pages sa automaticky zapne **Esri Light Gray Canvas** (online dlaždice). V paneli sa dá prepnúť na
  zosivené OpenStreetMap alebo pribalenú sivú mapu; navrch sa dá zapnúť jemné tieňovanie reliéfu DMR 4G.
- **Mapy.cz**: vyžadujú vlastný bezplatný API kľúč z https://developer.mapy.com. Kľúč vložte v `index.html`
  do riadku `const MAPYCZ_API_KEY = "";` (medzi úvodzovky) a v ponuke pribudne možnosť „Mapy.cz“.
  Pri zverejnení podmienky Mapy.cz vyžadujú aj ich logo na mape.
- Pribalená sivá mapa (priečinok `basemap`) je vykreslená z dát OpenStreetMap a funguje aj bez internetu.

## Zdroje dát

ČÚZK – DMR 4G; VÚV TGM – záplavové územia Q20, Q100 a aktívna zóna (DIBAVOD/ISVS);
© prispievatelia OpenStreetMap (ODbL); online podklady © Esri, © OpenStreetMap.
