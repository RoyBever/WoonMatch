# AI-sfeerbeelden voor WoonMatch

De app tekent nu elke kaart zelf. Zet je een foto in de map `img`, dan gebruikt de app die foto in plaats van de tekening. Je hoeft daarvoor niets aan de code te veranderen.

## Zo werkt het

1. Maak met je AI-beeldtool een beeld per kaart. De prompts staan hieronder.
2. Geef elk bestand exact de naam uit de lijst, bijvoorbeeld `jpa.jpg`. Kleine letters, geen spaties.
3. Ga op GitHub naar de map `img` van de repository WoonMatch.
4. Kies **Add file** en daarna **Upload files**. Sleep de bestanden erin en klik onderaan op **Commit changes**.
5. Wacht één tot twee minuten. Daarna staan de foto's in de app op https://roybever.github.io/WoonMatch/.

Of stuur de originele downloads naar Claude in de chat. Die controleert ze, snijdt ze bij, geeft ze de juiste naam en zet ze op GitHub, met het origineel in de map `beeldbron` en een regel in het logboek.

Je hoeft niet alle 24 beelden tegelijk te maken. Ontbreekt een foto, dan toont de app de tekening. Begin bijvoorbeeld met twee of drie beelden en kijk of het past.

De foto's werken alleen in de versie op GitHub. De versie in Claude toont altijd de tekeningen.

## Eisen aan de beelden

- Staand formaat 4:5, het liefst 1080 x 1350 pixels.
- JPG, het liefst kleiner dan 500 KB. PNG en WebP werken ook.
- Geen mensen, geen tekst, geen logo's en geen herkenbare merkproducten.
- De ruimte moet kloppen: een kamerkaart toont een woonkamer. Verder mag alles per foto anders zijn: opbouw, camerahoek, meubels en indeling. Wissel juist af.
- De stijl moet in één oogopslag herkenbaar zijn.
- De foto moet passen bij de kenmerken van de kaart (zie **Kenmerken per kaart** onderaan). De app leert daaruit wat jullie mooi vinden. Een Japandi-foto moet dus licht en rustig zijn, een industriële foto mag donker en stoer zijn.
- De **a**- en **b**-foto van één stijl moeten duidelijk van elkaar verschillen, anders swipe je twee keer bijna hetzelfde.
- De prompts hieronder zijn een startpunt. Je mag ze aanpassen of een heel andere woonkamer laten maken, zolang de stijl en de kenmerken kloppen.
- Gebruik bij voorkeur dezelfde tool en hetzelfde model, zodat de kwaliteit gelijk blijft. Nu: Adobe Firefly met het model Firefly Image 3, staand (3:4), contenttype Foto, snelle modus uit.

Over het label: de app zet op elke foto "Sfeerbeeld gemaakt met AI". Dat is verplicht onder de Europese AI-verordening (artikel 50) en voorkomt dat iemand denkt dat het een echte woning of een echt product is. Kijk ook in de voorwaarden van je beeldtool of je de beelden commercieel mag gebruiken.

## Vaste toevoeging voor elke kamerprompt

Plak deze zin achter elke prompt voor een kamer (de bestanden die eindigen op `a` of `b`):

> Photorealistic interior photograph, soft natural daylight, eye-level view, 28mm lens, calm and uncluttered composition, no people, no text, no logos, no recognizable brand products, portrait format 4:5.

En deze achter elke detailprompt (`d1` tot en met `d8`):

> Top-down flat lay photograph of real material samples arranged as a mood board on a plain neutral surface, four round paint swatches in a row below the samples, soft natural daylight, no people, no text, no logos, portrait format 4:5.

## Ronde 1: kamers (16 beelden)

### Japandi

**jpa.jpg**
> Japandi living room. A low sofa in sand-beige linen with sage green and off-white cushions stands against a wall of vertical light oak slats. A large rice paper pendant lamp hangs above a low smoked oak coffee table. Pampas grass in a beige ceramic vase, a minimal round artwork in cream and charcoal, a rectangular cream wool rug and a small wooden stool. Light oak plank floor, window with a dark wood frame. Colour palette: rice paper #EBE4D8, light oak #C2A988, sage #7D8471, charcoal #35302B.

**jpb.jpg**
> Japandi living room corner. A soft sage-grey plastered wall with a low slatted oak sideboard holding handmade ceramics. To the left a low lounge chair in muted sage green. A small olive tree in a clay pot, a large minimal abstract artwork in cream and charcoal above the sideboard, a jute rug and a warm oak floor. Colour palette: rice paper #EBE4D8, light oak #C2A988, sage #7D8471, charcoal #35302B.

### Scandinavisch

**sca.jpg**
> Scandinavian living room. White walls, a light grey sofa on light wooden legs with dusty blue and soft peach cushions, a round light oak coffee table, a tripod floor lamp with a linen shade, a fiddle leaf fig in a white pot, a small gallery wall of simple posters, a black and white striped rug and a woven basket. Light birch plank floor and a large white window. Colour palette: off-white #F5F4F0, light grey #D9D6CF, birch #E3C79C, dusty blue #8FA9BF.

**scb.jpg**
> Scandinavian living room corner. Pale mint-grey wall, a low white sideboard, to the left a boxy armchair in dusty blue, a monstera plant, a small gallery wall of posters and a light birch floor with lots of daylight. Colour palette: off-white #F5F4F0, light grey #D9D6CF, birch #E3C79C, dusty blue #8FA9BF.

### Industrieel

**ina.jpg**
> Industrial loft living room. An exposed red brick wall, a cognac leather sofa with dark grey and stone coloured cushions, a coffee table of black steel and dark wood, a black metal cage pendant lamp, a cactus in a black pot, a large black and white framed print, a faded rust-red vintage rug and a polished concrete floor. Black steel-framed grid window. Colour palette: black steel #2B2B2D, brick #9A5B3C, concrete #A7A39B, cognac #B06A35.

**inb.jpg**
> Industrial living room corner. Dark grey plastered wall, a black metal sideboard, to the left a cognac leather armchair, a black arc floor lamp, a monstera in a grey concrete pot and a concrete floor. Colour palette: black steel #2B2B2D, brick #9A5B3C, concrete #A7A39B, cognac #B06A35.

### Organisch modern

**ora.jpg**
> Organic modern living room. Warm limewash walls with an arched niche, a curved cream bouclé sofa with caramel and sand cushions, a chunky travertine block coffee table, an opal glass globe floor lamp, an olive tree in a natural stone pot, a round sand-coloured rug, a round caramel pouf and a wall shelf with ceramics. Herringbone oak floor and an arched window. Colour palette: chalk #EFE6DA, sand #D8C3A5, travertine #C7B49A, caramel #9C6A43.

**orb.jpg**
> Organic modern living room corner. Warm sand plastered wall, a low warm oak sideboard, to the left a rounded caramel bouclé lounge chair, an arched mirror with a warm wood frame, a paper lantern pendant, pampas grass and a herringbone oak floor. Colour palette: chalk #EFE6DA, sand #D8C3A5, travertine #C7B49A, caramel #9C6A43.

### Boho

**boa.jpg**
> Boho living room. Cream walls with a painted terracotta arch, a rattan daybed with layered cushions in terracotta, mustard, olive and cream, a rattan coffee table, a rattan pendant lamp, a monstera in a terracotta pot, a macramé wall hanging, a cream rug with a terracotta diamond pattern and a mustard pouf. Terracotta tile floor and an arched window. Colour palette: cream #F3E9DC, terracotta #C7663F, mustard #D8A23A, olive #5F6E47.

**bob.jpg**
> Boho living room corner. Warm terracotta-pink wall, a sideboard with woven cane doors, to the left a rattan daybed seat with cushions, a gallery of colourful prints in olive, mustard and terracotta, a fiddle leaf fig in a cream pot and a light wood floor. Colour palette: cream #F3E9DC, terracotta #C7663F, mustard #D8A23A, olive #5F6E47.

### Mid-century

**mca.jpg**
> Mid-century modern living room. A wall with walnut slat panelling, an ochre yellow sofa on tapered wooden legs with petrol blue cushions, an oval walnut coffee table, a brass arc floor lamp, a fiddle leaf fig in a petrol blue pot, an abstract geometric artwork in ochre, petrol and rust, a geometric cream and petrol rug and a herringbone walnut floor. Colour palette: sand #E9DCC6, walnut #6B4428, ochre #D39B2B, petrol #2F6466.

**mcb.jpg**
> Mid-century modern living room corner. Deep petrol blue wall, a walnut sideboard with slatted doors, to the left a rust-orange lounge chair on tapered legs, a brass globe floor lamp, a monstera in a sand-coloured pot and a warm wooden floor. Colour palette: sand #E9DCC6, walnut #6B4428, ochre #D39B2B, petrol #2F6466.

### Landelijk modern

**laa.jpg**
> Modern farmhouse living room. Greige walls with exposed oak ceiling beams, an off-white linen slipcover sofa with olive green and taupe cushions, a rustic oak coffee table, a black tripod floor lamp, an olive tree in a terracotta pot, a large mirror with a thin black frame, a jute rug, a woven basket, wide oak floorboards, a black steel grid window and linen curtains. Colour palette: greige #E3DDD2, rough oak #B8946A, olive #7B7F5C, black #2A2A28.

**lab.jpg**
> Modern farmhouse living room corner. Soft green-grey wall, a rustic oak sideboard, to the left an armchair with an olive linen slipcover, a black cage pendant lamp, a small gallery of prints in olive, taupe and black and wide oak floorboards. Colour palette: greige #E3DDD2, rough oak #B8946A, olive #7B7F5C, black #2A2A28.

### Modern klassiek

**kla.jpg**
> Modern classic living room. Warm white walls with classic wall panelling, a bottle green velvet sofa with old rose and brass coloured cushions, a white marble coffee table with a brass base, a brass floor lamp with a glass globe, a fiddle leaf fig in a white pot, a classic painting in a gilded frame, a Persian-style rug in deep red and cream, herringbone parquet and a tall window with old rose curtains. Colour palette: chalk white #E8E0D6, bottle green #2F4A3C, brass #B8954A, old rose #D7A08A.

**klb.jpg**
> Modern classic living room corner. Deep bottle green panelled wall, a cream panelled sideboard with brass knobs, to the left an old rose velvet armchair, an arched mirror with a brass frame, an olive tree in a cream pot and herringbone parquet. Colour palette: chalk white #E8E0D6, bottle green #2F4A3C, brass #B8954A, old rose #D7A08A.

## Ronde 2: details (8 beelden)

**d1.jpg**
> Material samples: light oak wood, natural linen fabric and handmade rice paper. Paint swatches: rice paper #EBE4D8, light oak #C2A988, sage #7D8471, charcoal #35302B. Background warm off-white.

**d2.jpg**
> Material samples: black steel plate, cognac leather and raw concrete. Paint swatches: black #2B2B2D, cognac #B06A35, concrete grey #A7A39B, brick #9A5B3C. Background light grey.

**d3.jpg**
> Material samples: cream bouclé fabric, travertine stone and limewash plaster. Paint swatches: chalk #EFE6DA, sand #D8C3A5, travertine #C7B49A, caramel #9C6A43. Background warm sand.

**d4.jpg**
> Material samples: woven rattan, macramé cord and terracotta tile. Paint swatches: cream #F3E9DC, terracotta #C7663F, mustard #D8A23A, olive #5F6E47. Background warm cream.

**d5.jpg**
> Material samples: walnut wood, brushed brass and petrol blue velvet. Paint swatches: sand #E9DCC6, walnut #6B4428, ochre #D39B2B, petrol #2F6466. Background warm beige.

**d6.jpg**
> Material samples: bottle green velvet, white marble and polished brass. Paint swatches: chalk white #E8E0D6, bottle green #2F4A3C, brass #B8954A, old rose #D7A08A. Background soft warm grey.

**d7.jpg**
> Material samples: chunky knitted wool, matte white paint and dusty blue paint. Paint swatches: off-white #F5F4F0, light grey #D9D6CF, birch #E3C79C, dusty blue #8FA9BF. Background very light blue-grey.

**d8.jpg**
> Material samples: rough sawn oak, jute weave and olive green paint. Paint swatches: greige #E3DDD2, rough oak #B8946A, olive #7B7F5C, black #2A2A28. Background light greige.

## Checklist

| Bestand | Kaart | Klaar |
|---|---|---|
| jpa.jpg, jpb.jpg | Japandi | jpa |
| sca.jpg, scb.jpg | Scandinavisch | |
| ina.jpg, inb.jpg | Industrieel | ina |
| ora.jpg, orb.jpg | Organisch modern | |
| boa.jpg, bob.jpg | Boho | boa |
| mca.jpg, mcb.jpg | Mid-century | |
| laa.jpg, lab.jpg | Landelijk modern | |
| kla.jpg, klb.jpg | Modern klassiek | |
| d1.jpg tot en met d8.jpg | Materialen en kleuren | |

Welke foto waar vandaan komt, staat in `beeldbron/LOGBOEK.md`.

De mengvormen in de bespreekronde blijven altijd tekeningen. Die maakt de app zelf uit twee stijlen.

## Kenmerken per kaart

De app beoordeelt elke kaart op vijf kenmerken. De foto moet daarbij passen. "Midden" betekent: maakt niet zoveel uit.

| Kaart | Stijl | Licht of donker | Warm of koel | Rond of strak | Rustig of uitgesproken | Natuurlijk of bewerkt |
|---|---|---|---|---|---|---|
| jpa | Japandi | licht | midden | strak | rustig | natuurlijk |
| jpb | Japandi | licht | midden | midden | rustig | natuurlijk |
| sca | Scandinavisch | licht | midden | midden | rustig | natuurlijk |
| scb | Scandinavisch | licht | midden | midden | rustig | natuurlijk |
| ina | Industrieel | donker | midden | strak | midden | bewerkt |
| inb | Industrieel | donker | koel | strak | midden | bewerkt |
| ora | Organisch modern | licht | warm | rond en zacht | rustig | natuurlijk |
| orb | Organisch modern | licht | warm | rond en zacht | rustig | natuurlijk |
| boa | Boho | licht | warm | midden | uitgesproken | natuurlijk |
| bob | Boho | midden | warm | midden | uitgesproken | natuurlijk |
| mca | Mid-century | midden | warm | midden | midden | midden |
| mcb | Mid-century | donker | midden | midden | midden | midden |
| laa | Landelijk modern | licht | warm | strak | rustig | natuurlijk |
| lab | Landelijk modern | licht | midden | strak | rustig | natuurlijk |
| kla | Modern klassiek | midden | midden | midden | rustig | bewerkt |
| klb | Modern klassiek | donker | midden | midden | midden | bewerkt |
| d1 | Materialen | licht | midden | midden | rustig | natuurlijk |
| d2 | Materialen | donker | midden | strak | midden | bewerkt |
| d3 | Materialen | licht | warm | rond en zacht | rustig | natuurlijk |
| d4 | Materialen | licht | warm | midden | uitgesproken | natuurlijk |
| d5 | Materialen | donker | warm | midden | midden | midden |
| d6 | Materialen | midden | midden | midden | midden | bewerkt |
| d7 | Materialen | licht | koel | midden | rustig | midden |
| d8 | Materialen | midden | midden | strak | rustig | natuurlijk |

Deze waarden staan in `index.html` bij `ATTR` en `DATTR`. Past een foto echt anders, pas dan de waarde aan in plaats van de foto te forceren.
