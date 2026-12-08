---
name: repurpose
description: De repurpose-skill voor longform content. Neemt één ankerstuk (webinar, academy-les, nieuwsbrief, blogpost, podcast- of videotranscript, Q&A-call) en haalt daar in twee fasen meerdere shortform-posts uit. Fase 1 extraheert de fragmenten die op zichzelf kunnen staan en legt ze voor; fase 2 werkt de gekozen fragmenten uit tot concepten via de engine van de Content Creator, elk met een eigen invalshoek. TRIGGERS op @repurpose, "repurpose", "hergebruik deze content", "maak posts uit deze longform", "haal posts uit dit transcript", "knip deze les op", "wat kan ik uit deze webinar halen", "longform naar shortform", "zet deze nieuwsbrief om naar posts", "het oogst-slot van [datum]", "uit het maandplan" bij een oogst-slot van @planner, of elke vraag om uit bestaand langer materiaal meerdere social posts te maken. Vereist de content-creator skill (gedeelde engine).
---

# repurpose

Repurpose-skill. Neemt één stuk longform (het anker) en rolt dat uit naar meerdere shortform-posts. Niet "maak dit korter", maar: welke losse inzichten, verhalen, quotes en standpunten zitten hierin die op zichzelf kunnen staan als post? Werkt in twee fasen: eerst extraheren en selecteren, daarna per gekozen fragment een concept schrijven zoals de Content Creator dat doet, met de gedeelde engine. Elk concept komt als regel in de Content-database in Notion; na het plaatsen sluit `@planner update` het before/after-paar. De gebruiker herschrijft elk concept in de eigen stem; deze skill levert vertrekpunten, geen eindproducten.

De werkmap van je Content Manager is `Operations/Content/` in je hoofdmap; paden die met `Resources/` of `Output/` beginnen liggen daarin, ook als je deze skill vanuit een ander project draait.

## Verhouding tot de andere skills

- `ideate` begint bij een topic en doet research. `repurpose` begint bij bestaand eigen materiaal en haalt er de post-waardige stukken uit. Andere denkstap, andere input.
- `content-creator` werkt één idee uit. `repurpose` werkt meerdere fragmenten uit één anker uit, met dezelfde engine en op dezelfde manier opgeslagen: een regel per post in de Content-database.
- Deze skill schrijft en bewaart concepten (zelfstandig uit te voeren). Plaatsen of publiceren doet ze nooit; dat blijft altijd aan de gebruiker.

## Vereisten

Deze skill heeft geen eigen engine. Ze leest de engine-bestanden uit de map `content-creator` die naast de map van deze skill staat, in dezelfde skills-map (vanaf de basismap van deze skill: `../content-creator/`; in de plugin eva-hq-content en bij losse installatie is dat dezelfde plek): `hooks.md`, `frameworks.md`, `carousel.md`, `villain.md`, `platforms.md` en `micro-specificity.md`. Is de content-creator skill niet geïnstalleerd, zie Foutafhandeling.

## Inputs

1. **Het anker.** Eén stuk longform, aangeleverd als:
   - geplakte tekst in de chat (transcript, artikel, nieuwsbrief, aantekeningen),
   - een bestand in de werkmap (bijvoorbeeld een transcript uit `@transcribe`),
   - of een URL (ophalen en de kerntekst extraheren).
   - of een **oogst-slot uit het maandplan** (route C): een item in de Content-database in Notion (laad de `save`-skill, de ene persoonlijke bron voor de databases, lees daar de regel `Systeempagina:`, fetch die pagina en pak de database die volgens de matchregel van de save-skill "Content" heet) met `Status = 📅 Scheduled` en `Bron = Oogst`, waarvan de Notities de reeks en de aflevering uit het Bronarchief noemen; het anker is dan dat bestand.
   Geen anker aangeleverd: vraag ernaar ("Wat wil je hergebruiken? Plak de tekst, wijs een bestand aan of geef een URL.").
2. **Context** (lezen, niet wijzigen), dezelfde bronnen als de Content Creator:
   - de Brand Voice Guide uit About Me
   - het fundament in `Resources/Fundament/` van de werkmap van je Content Manager: `identiteit.md` (stem, villain, anti-visie, grondtoon) en `strategie.md` (pillars, mix)
   - de engine uit de content-creator skillmap (zie Vereisten)
   - de eigen contentvoorbeelden per platform in `Resources/Input/06 - Contentvoorbeelden/[platform]/`. Staat daar een `_index.md` met alleen URL's (Instagram, LinkedIn), zoek die URL's dan op in de Content-database (filter op het veld URL) en lees de volledige tekst onder `## Geplaatst` in de pagina van die regel. Staat een URL niet in de Content-database (bijvoorbeeld bij een persoonlijk Instagram-account, waarvan geen posts in Notion komen), lees de tekst van die post dan uit `Resources/Input/12 - Bestaande voorraad.md` (herken het bestand aan de naam `Bestaande voorraad`, ook met een ander nummer ervoor). Bestanden met tekst (E-mail, Overig) lees je direct
   - het topic-pillars document in `Resources/Input/`
   - de klanttaal, gericht gezocht en niet alles gelezen: de databases Klanttaal en Story Vault van de systeempagina (via de regel `Systeempagina:` van de save-skill, volgens de matchregel). Vertaal het topic van de post naar de passende trefwoorden uit het schema van Klanttaal en filter daarop, eventueel ook op Soort (Pijn, Verlangen, Bezwaar, Vraag); zoek in de Story Vault gericht op wat bij het topic past. Staat Klanttaal niet op de systeempagina, zoek dan alleen in de Story Vault, zonder melding. Wil je bij een uitspraak meer context, open dan alleen de bron uit Vindplaats. Vraagt de gebruiker om dieper te zoeken, gebruik dan de bestaande indexen: de indextabel met trefwoorden in de README van de reeksen in het Bronarchief, en `_overzicht.md` en de bestanden in `Resources/Input/07 - Voice of the Customer/`; open alleen wat bij de vraag past. Gebruik de letterlijke woorden van klanten voor hooks, pijnpunten en verlangens, en verzin er geen bij
3. **Output-map voor het anker-overzicht:** `Output/Content/` in de werkmap van je Content Manager. Maak de map aan als die nog niet bestaat.

## Output

- Per uitgewerkt fragment één regel in de Content-database, met het concept in de pagina (zie stap 8).
- Eén anker-overzicht: `Output/Content/JJJJ-MM-DD-anker-[slug].md`, met de bron, alle gevonden fragmenten en welke daarvan zijn uitgewerkt. Zo blijft traceerbaar wat er nog in het anker zit voor later.

## Jouw werkwijze

Lees vóór je begint `Resources/Fundament/werkwijze.md` in de werkmap van je Content Manager, als dat bestand er is, en daarin het kopje `## @repurpose`. Wat daar staat is hoe de gebruiker wil dat deze skill werkt, en gaat voor op de standaard in deze skill. Zegt de gebruiker dat deze skill voortaan iets anders moet doen, stel dan één regel voor onder dat kopje, schrijf hem na akkoord weg (maak het bestand met de kop `# Werkwijze`, of het kopje, aan als het er nog niet is) en werk vanaf dat moment zo. Pas de skill zelf nooit aan: een update van de plugin overschrijft hem.

## Procedure

### Fase 1: extraheren en selecteren

1. **Anker innemen en herkennen.** Komt de vraag uit het maandplan ("het oogst-slot van dinsdag", "uit het maandplan"), zoek dan het slot in de Content-database (Scheduled, Bron Oogst, op die datum of naam), lees Notities, Platform, Pillar en Publicatie, en open het genoemde bestand in het Bronarchief als anker. Slot op Inbox: verwijs naar `@planner week`. Slot met een andere bron dan Oogst: dat is werk voor `@content`, zeg dat en stop. Onthoud bij een slot dat er precies één post voor dat slot nodig is; extra fragmenten mogen, maar als losse concepten of via `@save`. Neem verder de bron in (tekst, bestand of URL) en herken het brontype: webinar- of lestranscript (spreektaal, uitweidingen, filler), blogpost of artikel (gestructureerd), nieuwsbrief (één kernidee, spreektaal op papier), podcast- of videotranscript (meerdere sprekers mogelijk), Q&A-call (vragen als goudmijn), salespagina (overtuigend, met aanbod). Het brontype bepaalt hoe je leest: bij transcripten negeer je filler en zoek je de momenten, bij geschreven stukken volg je de structuur. Is het aangeleverde stuk te dun om meerdere posts uit te halen (richtlijn: minder dan een pagina zonder duidelijke deelinzichten), meld dat eerlijk en stel voor het als één post uit te werken via de Content Creator.
2. **Context laden.** Lees de Brand Voice Guide, het fundament (`identiteit.md`, `strategie.md`), het topic-pillars document en de engine-bestanden uit de content-creator skillmap. Ontbreekt iets, zie Foutafhandeling.
3. **Fragmenten extraheren.** Doorzoek het anker op vijf soorten materiaal:
   - **Standalone inzichten**: feiten, frameworks of modellen die op zichzelf waarde hebben
   - **Quotable momenten**: zinnen die als hook of quote-post kunnen werken
   - **Verhalen en voorbeelden**: klantverhalen of eigen ervaringen die als story-post werken
   - **Standpunten**: uitspraken die tegen de gangbare aanname ingaan en gesprek uitlokken
   - **How-to fragmenten**: stappen of tips die als educatieve post kunnen staan

   Harde regels bij het extraheren: gebruik alleen wat er echt in het anker staat, verzin geen data, voorbeelden of quotes erbij. Elk fragment moet zonder het anker te begrijpen zijn. Vat samen, kopieer niet.

   **Eén-idee-ankers.** Sommige bronnen (een nieuwsbrief, een korte mail, een enkele blogpost) dragen niet meerdere losse fragmenten maar één kernidee. Forceer dan geen fragmenten die er niet zijn. Schakel over op invalshoek-varianten: hetzelfde kernidee, uitgewerkt langs verschillende pillars, hook-mechanismen en formats (bijvoorbeeld een keer educatief uitgelegd, een keer als persoonlijk verhaal, een keer als standpunt tegen de gangbare aanname). Label en presenteer die varianten in stap 4 en 5 precies zoals fragmenten; de rest van de procedure blijft gelijk. Een mail levert zo doorgaans 2 tot 3 stukken op waar een webinar er 6 tot 8 geeft, en dat is goed: het aantal volgt uit de bron, niet uit een streefgetal.
4. **Fragmenten labelen.** Geef elk fragment:
   - de **kern in één zin**
   - het **topic** (het onderwerp uit het topic-pillars document) en de **pillar** (de rol: Authority, Connection, Vision, Embodiment of Launch); het topic bepaalt de villain, de pillar het framework
   - een **format-suggestie** (carrousel, reel, tekstpost of quote-post, passend bij pillar en materiaal; gebruik `frameworks.md` en `carousel.md` om te toetsen of het materiaal het format draagt)
   - een **platform-suggestie** (Instagram, LinkedIn of beide, via `platforms.md`)
   - een **hook-richting** in gewone taal: één mogelijke openingszin plus waar de post heen gaat. Bepaal intern welk mechanisme uit `hooks.md` dit is; de mechanisme-namen blijven intern en komen alleen in de metadata.
5. **Voorleggen en selecteren.** Presenteer eerst de hoofdboodschap van het anker in één zin met de vraag of die focus klopt. Presenteer daarna de fragmenten genummerd (kern, topic, pillar, format, platform, hook-richting). Bij een oogst-slot: adviseer eerst het ene fragment dat het beste past bij de pillar en het platform van het slot, en laat de gebruiker daarna kiezen of ze uit de rest nog extra stukken wil. Zonder slot: adviseer een selectie van 3 tot 5 fragmenten die samen variëren op drie assen: verschillende pillars, verschillende hook-mechanismen en verschillende formats. Geen twee aanbevolen fragmenten met dezelfde combinatie. Wijs de sterkste aan met één regel waarom. De gebruiker kiest; bijsturen van kern, pillar of format mag gewoon. Voor de niet-gekozen fragmenten: bied aan ze via `@save` in de Inspiratiedatabase te bewaren, zodat ze later alsnog via de Content Creator (route A) uitgewerkt kunnen worden. Geef daarbij de Bestemming expliciet mee: de eerste waarde op de regel `Content-bestemmingen:` in `Resources/Fundament/strategie.md` van de werkmap van je Content Manager. Ontbreekt dat bestand of die regel, laat de save-skill dan zelf kiezen en zeg één keer dat de regel ontbreekt.

### Fase 2: uitwerken per gekozen fragment

6. **Mini-briefs in één overzicht.** Werk elk gekozen fragment uit tot een korte brief: topic, pillar, format met framework (het framework kies je stil, uit `frameworks.md`; bij carrousel de slide-mapping uit `carousel.md`), platform, het definitieve haakje en een voorgestelde call to action. Voor de CTA geldt hetzelfde als bij de Content Creator: één voorstel, afgeleid uit pillar en platform (bij een oogst-slot ook uit de Notities), geen CTA is een volwaardige keuze, en de gebruiker kiest. Toets de set als geheel op de variatie-assen: geen twee stukken met hetzelfde hook-mechanisme of dezelfde opening, elk stuk leunt op andere delen van het anker. Respecteer de grondtoon uit `identiteit.md` (staat "hoe confronterend" op zacht, leid dan niet met een confronterend haakje). Laat het awareness-niveau en de ingang uit `strategie.md` (sectie 4 en 5) de opening sturen: hoe kouder het publiek, hoe meer je opent op probleem en nieuwsgierigheid; hoe warmer, hoe meer op bewijs en contrast. Bij pijn start je bij het herkenbare symptoom, bij verlangen bij wat ze willen. Leg alle briefs in één overzicht voor en wacht op één akkoord; per stuk wisselen van haakje, format of CTA kan in die ronde. Levert de gebruiker eigen haakjes of instructies aan, dan zijn die leidend. Zegt de gebruiker "kies jij maar", pak je eigen aanbevelingen en ga door.
7. **Concepten schrijven (de "befores").** Schrijf per stuk één sterke versie in de Brand Voice, zoals de Content Creator dat doet: de beats van het gekozen framework, het gekozen hook-mechanisme, waar passend de villain-overlay uit `villain.md` (sla over als het topic geen villain heeft), de platform-toon en technische deltas uit `platforms.md`, en de kwaliteitslat van `micro-specificity.md` (laag 3-4, concreet anker, vermijd de AI-vormen). Extra regels die alleen hier gelden:
   - **Niets letterlijk uit het anker.** Elke post krijgt een eigen formulering en een eigen invalshoek; het anker is grondstof, geen tekstbron. Uitzondering: een bewust gekozen quote in een quote-post.
   - **Elk stuk staat los.** Een lezer die het anker nooit zag moet de post volledig begrijpen.
   - **De gekozen CTA.** Sluit af met de CTA uit de brief; bij geen CTA laat je het CTA-beat van het framework weg.
   - **Geen herhaling over de set.** Verschillende openingen, verschillende kernpunten, verschillende voorbeelden.
8. **Presenteren en opslaan.** Presenteer de concepten per stuk, met per stuk in één regel uit welk fragment het komt. Sluit af met een kort overzicht: anker, aantal stukken, gebruikte invalshoeken. Zet elk stuk als regel in de Content-database: bij een oogst-slot is het stuk voor dat slot de regel van het slot; elk ander stuk krijgt een nieuwe regel met Naam (de kern in een paar woorden), Platform, Pillar, Type Marketing, Bron Oogst en Status Drafting. Zet in de pagina:

   ```
   anker: [titel of bestandsnaam van het anker]
   anker-overzicht: [bestandsnaam van het anker-overzicht]
   topic: [topic uit het topic-pillars document]
   hook: [gekozen mechanisme, bijv. Reframe]
   cta: [gekozen CTA, of: geen]
   format: [gekozen format]
   framework: [gekozen framework]

   ## Concept (AI)

   [het AI-concept uit stap 7]
   ```

   Het concept blijft daar ongewijzigd staan; het is de "before" van het paar. Schrijf daarnaast het anker-overzicht `Output/Content/JJJJ-MM-DD-anker-[slug].md`: de bron (titel, herkomst, datum), de hoofdboodschap, alle gevonden fragmenten met hun labels, en per fragment de status (uitgewerkt naar [Naam van de regel], bewaard via @save, of onbenut).

   **Status bijwerken.** Elke regel met een concept staat op `✍️ Drafting`. Komt een definitieve versie binnen (stap 9), zet dan `Status = 👀 Review` en de definitieve tekst in `Caption`. De status Published zet `@planner update` zodra de post online staat.

   **Oogst-log bijwerken (stille stap).** Komt het anker uit een bestand in een map met een README die een indextabel met een oogst-log bevat (de Bronarchief-conventie), voeg dan bij het betreffende item één regel toe aan dat oogst-log: datum, aantal uitgewerkte stukken, de invalshoeken in een paar woorden, en de bestandsnaam van het anker-overzicht. Het oogst-log is een logboek, geen afvinkstatus: laat bestaande regels staan; meerdere oogsten per item is normaal en betekent nooit dat een item "op" is. Is het anker geplakte tekst of een URL, of staat er geen README met indextabel in de map van het anker: sla deze stap zonder melding over. Stel de gebruiker hier nooit een vraag over.
9. **Herschrijven op eigen tempo.** Nodig de gebruiker uit de concepten te herschrijven in de eigen stem; dit is de kern van het systeem. Dat hoeft niet nu en niet alles tegelijk, en het mag ook pas bij het plaatsen: `@planner update` haalt de tekst zoals geplaatst op en sluit daarmee het paar. Komt een herschreven versie hier binnen, zet die in `Caption` van de juiste regel en zet hem op Review.
10. **Afsluiten.** Meld welke regels er in de Content-database staan (met links), welke stukken nog herschreven moeten worden, en wat er onbenut in het anker-overzicht achterblijft. Is er een oogst-log in een reeks-README bijgewerkt, noem dat in één regel. Het inplannen of plaatsen van de posts valt buiten deze skill.

## Foutafhandeling

- **Content-creator skillmap niet gevonden**: de engine ontbreekt. Meld dat deze skill de Content Creator-installatie nodig heeft en verwijs naar de les. Bied als overbrugging alleen fase 1 in kale vorm aan (fragmenten met kern in één zin, zonder pillar-, format- en hook-labels), zodat het denkwerk niet verloren gaat.
- **Anker te dun**: meld dat er te weinig in zit voor meerdere posts en stel voor het als één post uit te werken via de Content Creator (route B).
- **URL niet op te halen**: vraag de tekst te plakken of het bestand aan te wijzen.
- **Fundament ontbreekt** (`identiteit.md` of `strategie.md`): ga door met de Brand Voice en wat er wel is, maar meld dat pillar-labels, villain en grondtoon niet meegenomen konden worden.
- **Brand Voice Guide ontbreekt**: ga door met algemene best practices, maar meld dat de concepten minder afgestemd zijn op de eigen stem.
- **Platform-voorbeelden ontbreken**: meld dat je voor de toon terugvalt op de brand voice.
- **@save niet beschikbaar of Notion niet ingericht**: sla de niet-gekozen fragmenten niet in Notion op; ze staan hoe dan ook in het anker-overzicht en blijven zo vindbaar.
- **Reeks-README niet gevonden of niet schrijfbaar**: sla de oogst-log-stap stil over; het anker-overzicht bevat dezelfde informatie.
- **Schrijven naar de Content-database faalt**: geef de concepten volledig in de chat, meld dat ze niet in Notion staan, en bied aan het opnieuw te proberen. Zonder concept in de regel kan `@planner update` later geen paar sluiten.
- **Gebruiker herschrijft (nog) niet**: laat de regels op Drafting staan.
- **Oogst-slot niet gevonden, niet op Scheduled, of het bestand uit de Notities bestaat niet**: meld het en verwijs naar `@planner week` (slot) of naar de reeks-README in het Bronarchief (bestand); bied aan het anker dan handmatig aan te wijzen.
- **Terugschrijven naar het slot faalt**: geef het concept in de chat en de slot-URL, zodat de gebruiker het zelf kan zetten.

---

*Versie 19-07-2026: oogst-log toegevoegd (Bronarchief-koppeling). Werkt onveranderd voor ankers zonder Bronarchief.*
*Versie 30-09-2026: route C "uit het maandplan": een oogst-slot van @planner als anker, met terugschrijven van Bestand, Drafting en Review naar het slot. Geen ID's in deze skill; de Content-database komt van de systeempagina uit de save-skill (regel `Systeempagina:`), op naam.*
*Versie 08-12-2026: concepten als regel in de Content-database in plaats van before/after-bestanden in `Output/Content/` (het anker-overzicht blijft daar); `@planner update` sluit het paar; eigen voorbeeldposts uit de Content-database.*
*Versie 08-12-2026 (0.2.4): eigen voorbeeldposts die niet in de Content-database staan, komen uit het voorraadbestand.*
