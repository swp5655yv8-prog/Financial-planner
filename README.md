# Mijn financiële planner

Persoonlijke planner: eerst jezelf betalen, vier potjes, één weekgetal en een jaarlijkse reservering voor rekeningen van overheid, verzekeraars en zorg.

- `index.html`: de planner (één bestand, geen installatie)
- `boodschappenplanner.html`: prototype boodschappenplanner (komt als laatste in de planner)

Gegevens blijven in de browser (localStorage). Er staan geen persoonlijke gegevens in deze repository.

## Online zetten met GitHub Pages
1. Maak een nieuwe repository op github.com (naam: `financiele-planner`).
2. Kies "Add file" > "Upload files" en sleep alle bestanden uit deze map erin. Kies "Commit changes".
3. Ga naar Settings > Pages. Kies bij Source: "Deploy from a branch", branch `main`, map `/ (root)`. Opslaan.
4. Na ongeveer een minuut staat de app op `https://JOUWNAAM.github.io/financiele-planner/`.

## Volgorde van bouwen
1. Basisplanner met jaarlijkse reservering (klaar)
2. Bankkoppeling voor automatische uitgaven
3. Boodschappenplanner geïntegreerd (laatste)
