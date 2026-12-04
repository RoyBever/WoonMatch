# WoonMatch

WoonMatch is een app waarmee stellen samen interieurstijlen swipen. Daarna krijgen ze allebei een eigen moodboard en één gezamenlijk moodboard, met een advies dat hun stijlen combineert en concrete eerste stappen voor de inrichting.

Dit is een klikbaar prototype om te testen met stellen. Het is één HTML-bestand (`index.html`) zonder server of installatie.

## Zo gebruik je het
- Open `index.html` in een browser, of via de website van deze repository (GitHub Pages, zodra die aanstaat).
- Kies "Samen op deze telefoon", "Alleen beginnen" of "Ik heb een code".
- Wil je eerst zien hoe de uitslag eruitziet, kies dan "Bekijk eerst een voorbeelduitslag".

## Instellingen
Bovenaan het script in `index.html` staan twee instellingen:
- `APP_URL`: het adres van de app, gebruikt voor de uitnodigingslink.
- `FEEDBACK`: de link naar het Google-formulier voor testfeedback, met per gegeven het entry-nummer. Laat `url` leeg om alleen "Kopieer uitslag" te tonen.

## Versies
- **2.0**: korte intake (ruimte, budget, wat blijft staan), uitnodigingslink, uitslag met gedeelde favorieten, "Hier beginnen jullie mee", producten afgestemd op budget, anonieme meting, uitslag bewaard na herladen.
- **1.0**: eerste prototype: swipen door 24 kaarten, eigen en gezamenlijk moodboard, compromisadvies, voorbeeldproducten.
