# WoonMatch

WoonMatch is een app waarmee stellen interieurstijlen swipen, ieder op de eigen telefoon. Daarna krijgen ze allebei een eigen moodboard en, na koppelen met een QR-code, één gezamenlijk moodboard. In een bespreekronde maken ze dat moodboard samen af. Ze krijgen een stijlpaspoort, concrete eerste stappen en echte producten bij webshops.

Dit is een klikbaar prototype om te testen met stellen. Het is één HTML-bestand (`index.html`) zonder server of installatie.

## Zo gebruik je het
- Open de app op https://roybever.github.io/WoonMatch/ of open `index.html` in een browser.
- Kies "Alleen beginnen" of "Ik heb een code".
- Koppelen: op de uitslag staat een QR-code. Je partner scant die met de camera en swipet op de eigen telefoon. Daarna scan jij de QR-code van je partner (of plak de code), en zien jullie allebei het gezamenlijke moodboard.
- Wil je eerst zien hoe de uitslag eruitziet, kies dan "Bekijk eerst een voorbeelduitslag".

## Instellingen
Bovenaan het script in `index.html` staan twee instellingen:
- `APP_URL`: het adres van de app, gebruikt voor de uitnodigingslink.
- `FEEDBACK`: de link naar het Google-formulier voor testfeedback, met per gegeven het entry-nummer. Laat `url` leeg om alleen "Kopieer uitslag" te tonen.

De producten staan in `PRODUCTS` in het script: per stijl een bank, een lamp en een vloerkleed, met naam, winkel, link, prijsindicatie en prijsklasse (1 tot 3). In `EXTRA` staan banken in een andere prijsklasse: bij een hoger budget toont de app de duurdere, bij een lager budget de goedkopere. Het zijn gewone links, geen affiliate-links.

De plekken van bank, lamp en kleed op de AI-foto's staan in `SPOTS` (in procenten van de foto). Voeg je een nieuwe foto toe, vul dan ook die plekken in; anders toont de foto geen klikbare punten.

## AI-sfeerbeelden
Zet foto's in de map `img` met de naam van de kaart, bijvoorbeeld `jpa.jpg`. De app vindt ze zelf en zet er "Sfeerbeeld gemaakt met AI" bij. De prompts en instructies staan in [PROMPTS.md](PROMPTS.md).

De eerste drie foto's staan erin: `jpa`, `ina` en `boa` (Adobe Firefly, Firefly Image 3). De originelen met Content Credentials en het logboek staan in [beeldbron](beeldbron/LOGBOEK.md). De andere kaarten tonen nog de tekening.

## Versies
- **3.4**: bij elke kamer kun je aantikken wat je aanspreekt (kleuren, vormen, strak, materiaal, sfeer); de uitslag laat zien wat je aansprak. In het moodboard tik je op de bank, lamp of het kleed: dat wordt uitgelicht met een passend product, "vind ik leuk" en de link naar de webshop. Het budget kiest nu echt een duurdere of goedkopere bank. Koppelen gaat met een QR-code, in beide richtingen. Nieuw tabblad Moodboards met je eigen moodboards, een vinkje om mee te doen met het gezamenlijke moodboard en bewaarde kopieën. Verandert het gezamenlijke moodboard, dan vraagt de app eerst akkoord en bewaart hij standaard een kopie. Verder: na een cijfer onder de 6 ga je verder met de kamers die je nog niet zag, en je partner ziet ook het cijferblok. De feedbackvraag is nu "Hoe vond je het swipen?".
- **3.3**: samen op één telefoon is vervallen; elke partner heeft een eigen account. Het stopmoment vraagt "naar je moodboard, of verder swipen?". Op het moodboard geef je een cijfer van 1 tot 10; onder de 6 gaan we verder swipen, en "verder swipen" is altijd beschikbaar.
- **3.2**: betere uitlijning. Het startscherm staat nu gecentreerd, het logo lijnt uit met de inhoud, op de telefoon raken de knoppen de rand niet meer, en in de uitslag zijn alle blokken even breed. Productkaarten hebben hun knop altijd onderaan, en het swipescherm past op een laptopscherm.
- **3.1**: nieuwe opmaak "zacht en speels": crèmekleurige achtergrond, zachte pasteltinten (salie, perzik, boter), ronde knoppen, een kaartenstapel en de letters Bricolage Grotesque en DM Sans. Ook beter leesbare knoppen en een donkere modus in dezelfde stijl.
- **3.0**: stijlpaspoort om te printen, op te slaan als PDF of te delen; slimme kaartvolgorde met eerder stoppen als je smaak duidelijk is; kenmerken per kaart (licht, warm, rond, rustig, natuurlijk); bespreekronde met mengvormen van jullie stijlen; vetojoker; moodboard zelf aanpassen; duel tussen producten; echte producten bij webshops zonder gesponsord label; plek voor AI-sfeerbeelden. Codes hebben nu versie 3; oude codes werken nog.
- **2.1**: de app staat online via GitHub Pages; de uitnodigingslink verwijst naar dat adres, zodat testers geen Claude-account nodig hebben.
- **2.0**: korte intake (ruimte, budget, wat blijft staan), uitnodigingslink, uitslag met gedeelde favorieten, "Hier beginnen jullie mee", producten afgestemd op budget, anonieme meting, uitslag bewaard na herladen.
- **1.0**: eerste prototype: swipen door 24 kaarten, eigen en gezamenlijk moodboard, compromisadvies, voorbeeldproducten.
