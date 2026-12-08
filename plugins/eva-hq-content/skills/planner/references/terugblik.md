# De terugblik

Lees dit bij stap 2 van `@planner maand`. De terugblik kijkt naar de vorige maand op twee manieren: hoe het plan is uitgevoerd (gepland tegenover geplaatst) en wat er werkte (de cijfers van wat geplaatst is). Daaruit komt één voorstel voor de volgende maand. De cijfers zelf staan in de Content-database en in het dashboard; de terugblik vat ze samen per pillar en per bron, niet per post.

## 1. Ophalen

Query de Content-database op Publicatie binnen de vorige maand. Haal per regel op: Status, Platform, Pillar, Bron, Etalage, Notities, Koppelen, Cijfers en de cijfervelden.

## 2. Wat je telt

Zet dit compact in een tabel per onderdeel.

**Uitvoering per pillar**: gepland (alle slots met een Pillar) tegenover geplaatst (Published) tegenover overgeslagen (Discarded) en nog open (Inbox, Scheduled, Drafting, Review). Zet daarnaast de basismix uit strategie.md sectie 3, zodat zichtbaar is of de geplaatste posts de mix hebben gehaald.

**Uitvoering per bron**: dezelfde telling, naast de bronverdeling uit planner.md sectie 2. Welke bron levert wel en welke niet? Als de oogst-slots elke maand blijven staan, is de verdeling te ambitieus of ontbreekt er materiaal; dat is informatie, geen verwijt.

**Wat werkte, per pillar**: van de Published-regels het gemiddelde per post van bereik (of weergaven waar bereik ontbreekt), opgeslagen en gedeeld, en bij reels de gemiddelde kijktijd en skip rate. Tel elke post mee met zijn cijfers van dit moment. Zijn er posts van de laatste paar dagen bij, zeg dan in één zin dat ze net geplaatst zijn, zodat een laag getal niet verkeerd gelezen wordt. Noem per pillar de beste post (eerste regel en het cijfer waarin hij uitspringt). Is het aantal posts per pillar te klein om iets te zeggen (één of twee), zeg dat in plaats van een conclusie te trekken.

**Buiten het plan**: Published-regels met Bron Eigen zonder slot (door update aangemaakt). Noem het aantal en hun pillars. Posts waarvan update de pillar zelf heeft ingeschat (in Notities `pillar ingeschat door update`): noem ze met eerste regel en pillar, zodat de klant kan corrigeren. Met de klant erbij pas je aan wat hij corrigeert en haal je bij alle genoemde posts de notitie weg; zonder iemand erbij noem je ze in het voorstel. Regels zonder Pillar: vraag met de klant erbij welke pillar het was en zet die; zonder iemand erbij laat je ze leeg en noem je ze in het voorstel.

**Hergeplaatst**: regels met Bron Hergebruik, met naast elkaar de cijfers van de herplaatsing en van het origineel (via Repurposed from).

**Nog open en nog te koppelen**: open regels met een datum in de vorige maand, en regels met iets in `Koppelen`. Noem ze; afhandelen gebeurt in `@planner week`. Zet ze nooit zelf op een status.

**De lanceerperiode**, als er een was: hoeveel Launch-slots gepland en geplaatst, of de vaste lanceerdagen gehaald zijn, welke fase het vaakst is overgeslagen, en hoe de Launch-posts het deden. Verwijs naar de briefing in `Resources/Fundament/Lanceringen/` en noteer daarin onderaan een regel met deze uitkomst.

## 3. Het voorstel

Eén voorstel, drie onderdelen, elk met de reden erbij:

**Mix volgende maand** (strategie.md sectie 3). Verschuif alleen als uitvoering en cijfers daar samen aanleiding toe geven, en met kleine stappen (vijf tot tien procentpunt). Een pillar die structureel beter werkt dan de rest mag omhoog; een pillar die niet gehaald wordt omdat er geen materiaal is, hoort eerder bij de bronverdeling. Launch blijft in de basismix op 0; een lancering komt via de etalage.

**Bronverdeling volgende maand** (planner.md sectie 2). Een bron die twee maanden op rij grotendeels overgeslagen wordt, mag omlaag; de vrijgekomen ruimte gaat naar de bron die het best geplaatst wordt. Zeg erbij wat de klant inlevert: minder oogst betekent minder inhoudelijke diepte uit haar eigen materiaal, minder eigen betekent minder actualiteit.

**Etalage volgende maand** (planner.md sectie 6). Speel terug wat er voor de volgende maand staat en vraag of dat nog klopt.

Ritme en platforms (sectie 1) laat je met rust: die zijn per kwartaal, via de planner-intake. Valt je op dat een platform structureel overgeslagen wordt, benoem het als observatie.

## 4. Vastleggen

**Met de klant erbij**, pas na akkoord:
- strategie.md sectie 3 en planner.md sectie 2 bijwerken met de nieuwe percentages en één regel motivatie per wijziging.
- planner.md sectie 6: de regel van de afgelopen maand mag weg, de volgende drie maanden blijven staan; vul aan wat de klant noemde.
- `laatst_herzien` in de frontmatter van planner.md op vandaag.
- Bij een lancering: de uitkomst als regel onderaan de briefing.

**Zonder iemand erbij**: schrijf alleen onderaan planner.md een sectie `## Voorstel [maand JJJJ]` met de drie onderdelen, de reden per onderdeel en de korte terugblik (de tabellen in een paar regels). Verander verder niets. `@planner week` legt het voor en werkt het na akkoord bij.

Meld in één zin wat er is aangepast of klaargezet, en ga door met het skelet.
