# Mijn financiële planner

Persoonlijke planner: eerst jezelf betalen, vier potjes, één weekgetal en een jaarlijkse reservering voor rekeningen van overheid, verzekeraars en zorg.

- `index.html`: de planner (één bestand, geen installatie)

Gegevens blijven in de browser (localStorage). Er staan geen persoonlijke gegevens in deze repository.

## Online zetten met GitHub Pages
1. Maak een nieuwe repository op github.com (naam: `financiele-planner`).
2. Kies "Add file" > "Upload files" en sleep alle bestanden uit deze map erin. Kies "Commit changes".
3. Ga naar Settings > Pages. Kies bij Source: "Deploy from a branch", branch `main`, map `/ (root)`. Opslaan.
4. Na ongeveer een minuut staat de app op `https://JOUWNAAM.github.io/financiele-planner/`.

## Volgorde van bouwen
1. Basisplanner met jaarlijkse reservering (klaar)
2. Bankkoppeling voor automatische uitgaven
3. Boodschappenplanner (klaar, zit in index.html)

## Wekelijks aanbiedingen verversen
De planner leest `aanbiedingen.json`. Elke donderdag om 18:00 herinnert je telefoon je eraan.
1. Stuur Claude: "ververs de aanbiedingen". Claude geeft een nieuw `aanbiedingen.json`.
2. Open in GitHub het bestand `aanbiedingen.json`, klik op het potlood, plak de nieuwe tekst en kies "Commit changes".
3. Na ongeveer een minuut is de planner bijgewerkt. Een groene of rode melding bovenaan de boodschappenplanner toont tot wanneer de aanbiedingen gelden.

Formaat: `{"geldig_van":"2026-12-03","geldig_tot":"2026-12-09","bron":"...","aanbiedingen":[{"product":"Melk","winkel":"Aldi","prijs":3.5}]}`
`product` is een deel van de productnaam in de planner, `prijs` is de prijs voor de weekhoeveelheid.

## Icoon op je startscherm
Open de GitHub Pages-link op je telefoon. iPhone: Deel > "Zet op beginscherm". Android: menu > "App installeren" of "Toevoegen aan startscherm". Upload ook `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` en `manifest.webmanifest`.

## Back-up
Onderaan de planner staat een back-upsectie. Download of kopieer je gegevens regelmatig (bijvoorbeeld elke maand) en bewaar ze privé. Zet het back-upbestand niet in GitHub: het bevat al je cijfers.
