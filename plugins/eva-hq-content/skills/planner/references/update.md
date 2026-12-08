# @planner update

Lees dit bij `@planner update`. Update registreert wat er al geplaatst is: welke post, met welke tekst en welke cijfers, en bij welke regel in de Content-database hij hoort. Hij beslist niets over de planning en stelt geen vragen; twijfel zet hij klaar voor `@planner week` of de Content Creator.

## 1. Ophalen

**Welk platform.** `@planner update instagram` haalt alleen Instagram op, `@planner update linkedin` alleen LinkedIn. Zonder toevoeging haal je elk gekoppeld platform op. Zo kan de klant Instagram vaak laten bijwerken en LinkedIn, dat tegoed kost, minder vaak, met een eigen ingeplande taak per platform.

**Welke periode.**
- Instagram: elke run alle posts die de koppeling teruggeeft. Ophalen kost niets, en zo blijven ook de cijfers van oudere posts actueel.
- LinkedIn: nieuwe posts vanaf de datum in `Bijgewerkt op` van de meest recente LinkedIn-regel met een URL tot vandaag; de eerste keer de hele geschiedenis die de scraper teruggeeft. Ververs daarnaast de cijfers van de LinkedIn-regels met `Cijfers = Jong`.

**Instagram** (de Instagram-koppeling, alleen zakelijke en creator-accounts). Haal de media van het account op met in de velden de link, de caption, het type en de cijfers, tot 100 per aanroep, en blader door tot de periode gedekt is:
- per post: views, reach, likes, comments, saved, shares
- bij een reel daarnaast: `ig_reels_avg_watch_time` en `ig_reels_video_view_total_time` (beide in milliseconden)
- de skip rate (`reels_skip_rate`) komt niet mee in die aanroep; vraag hem per reel apart op bij de insights van die post, alleen bij een nieuwe reel of als de weergaven hoger zijn dan in de regel
Bij een carrousel haal je ook de slidetekst op als die er is (de tekst op de afbeeldingen komt niet mee in de API; laat dat veld dan leeg). Een reel heeft geen transcript in de API; vraag er niet om.

**LinkedIn** (Apify, alleen als de klant LinkedIn in planner.md sectie 1 heeft, als er LinkedIn-regels in de database staan, of als de aanroep zelf `linkedin` noemt). Gebruik een scraper voor de posts van het eigen profiel of de eigen bedrijfspagina, met de link uit planner.md sectie 7 of uit de Notities van een bestaande LinkedIn-regel (regel `Profiel: [url]`). Is er nergens een link en is er iemand bij, vraag dan één keer de URL van het LinkedIn-profiel of de bedrijfspagina. Zet die link daarna in de Notities van elke nieuwe LinkedIn-regel als `Profiel: [url]`, en in planner.md sectie 7 als planner.md er is. Zonder iemand erbij en zonder link: sla LinkedIn over en zeg dat in de samenvatting. Neem over wat de scraper teruggeeft aan tekst en cijfers; velden die LinkedIn niet heeft (bereik, opgeslagen, kijktijd) blijven leeg. Een run kost Apify-tegoed: haal alleen de periode op, niet de hele geschiedenis, behalve de eerste keer.

**Omrekenen.** Kijktijd van milliseconden naar seconden (gemiddeld) en minuten (totaal), afgerond op hele getallen. Datum van plaatsing in Publicatie, zonder tijd.

**Wegschrijven.** Werk een bestaande regel alleen bij als er een cijfer is veranderd, en zet dan `Bijgewerkt op` op vandaag. Een regel waarin niets veranderde, laat je met rust; zo blijft een run kort, ook bij honderden posts.

## 2. Koppelen

Voor elke opgehaalde post die nog geen regel heeft (geen regel met dezelfde URL):

1. **Kandidaten zoeken.** Open regels in de Content-database: Status Drafting, Review of Scheduled, hetzelfde platform, aangemaakt vóór de plaatsingsdatum van de post. Een post kan niet geplaatst zijn voordat het concept bestond; dat is de grens, geen aantal dagen.
2. **Vergelijken.** Vergelijk de caption van de post met de Caption van de regel (bij Review) of met het concept in de pagina van de regel (bij Drafting en Scheduled). Kijk ook naar de Publicatie-datum van het slot.
3. **Beslissen.**
   - **Precies één kandidaat die duidelijk overeenkomt** (dezelfde kern, grotendeels dezelfde tekst): koppel. De regel krijgt URL, Publicatie (de echte plaatsingsdatum), Caption (de tekst zoals geplaatst), de cijfers, bij LinkedIn `Cijfers = Jong`, `Bijgewerkt op` vandaag en Status Published. Ga daarna naar stap 4 (paar sluiten).
   - **Een caption die bijna gelijk is aan een post die al Published is**: een herplaatsing. Maak een nieuwe regel met Bron Hergebruik, Repurposed from naar de oorspronkelijke regel, Pillar overgenomen van het origineel, en verder als hieronder bij een eigen post.
   - **Geen enkele open regel die past**: een eigen post. Maak een nieuwe regel: Naam = de eerste regel van de caption in een paar woorden, Status Published, Platform, Type Marketing, Publicatie, URL, Caption, de cijfers, Bron Eigen, bij LinkedIn `Cijfers = Jong`, `Bijgewerkt op` vandaag. Pillar: bepaal die volgens stap 3 (Pillar bepalen) en zet in Notities `pillar ingeschat door update`.
   - **Wel passende open regels, maar geen duidelijke match** (de caption lijkt op niets, of op meer dan één): koppel niet. Maak een nieuwe regel voor de post zoals bij een eigen post, maar zet in `Koppelen` de namen van de kandidaat-regels, en zet in `Koppelen` van elke kandidaat-regel de naam en datum van de post. `@planner week` of de Content Creator legt het voor.

Volledige tekst in de pagina. Zet in de pagina van elke nieuwe of gekoppelde regel onder een kop `## Geplaatst` de volledige caption, en als die er is de slidetekst. Bestaat de kop al, laat de pagina dan met rust.

## 3. Pillar bepalen

Update vult de Pillar alleen als het veld leeg is: bij een nieuwe regel voor een post die niet uit een slot komt. Een pillar die al is ingevuld (door het skelet, de klant, de overzetstap of een eerdere update) verander je nooit. Zo wordt elke post precies één keer ingedeeld.

Bepaal de pillar op de caption, en op de slidetekst als die er is, met de vijf intent-pillars. Kies er altijd precies één. Filtervraag bij elke post: wie of wat staat centraal?

1. Authority, wat je weet: een les, methode, framework, of klantverhaal als bewijs. De klant of de lezer staat centraal. Eindigt met iets om mee te nemen.
2. Connection, wie je bent: persoonlijk, hobby's, leven naast werk, humor, een eerlijke fout. Geen les. Jij als mens centraal.
3. Vision, wat je gelooft: standpunten, tegen de gangbare aanname in, mic-drop momenten. Jij als leider centraal. Eindigt met een standpunt, niet met een les.
4. Embodiment, wat je laat zien: eigen resultaten, eigen workflow, eigen experimenten of mijlpalen. Jij als bewijs centraal. Geen les, geen mening.
5. Launch, wat je verkoopt: pitcht actief een betaald aanbod, met prijs, deadline of harde call-to-action.

Klant centraal is Authority, jij centraal is Embodiment. Bij twijfel tussen die twee beslist die vraag. Nooit een zesde categorie.

## 4. Paar sluiten

Alleen bij een koppeling aan een regel met een concept in de pagina (een kop `## Concept (AI)`, gezet door `@content` of `@repurpose`). Schrijf één bestand in `About Me/Review/`, met als naam `Post - JJJJ-MM-DD - [korte slug].md` (de plaatsingsdatum):

```
---
soort: post
platform: [platform]
pillar: [pillar]
geplaatst: JJJJ-MM-DD
regel: [URL van de regel in de Content-database]
post: [URL van de geplaatste post]
---

## Concept (AI)

[het concept uit de pagina van de regel, letterlijk]

## Definitief (eigen stem)

[de caption zoals geplaatst, letterlijk]
```

Zet daarna in de pagina van de regel onder het concept de regel `Paar: About Me/Review/[bestandsnaam]`, zodat update het paar nooit twee keer schrijft. Is de geplaatste tekst gelijk aan het concept (niets herschreven), schrijf het paar dan toch: ook dat zegt iets.

Is `About Me/Review/` niet bereikbaar, sla deze stap over en laat de regel zonder `Paar:`-regel; de volgende run met toegang pakt hem op.

## 5. Cijfers afronden (alleen LinkedIn)

Instagram-posts rond je nooit af. Elke run haalt hun cijfers op, ook van oude posts; een post die na maanden weer gaat lopen, zie je zo terug. Het veld `Cijfers` gebruik je bij Instagram niet: staat er bij een Instagram-regel iets in, laat het staan en haal de cijfers toch op.

Bij LinkedIn kost elke run Apify-tegoed, ook als er niets veranderd is. Een LinkedIn-post staat op `Cijfers = Jong` tot vier weken na plaatsing; daarna zet je hem op `Afgerond` en haal je hem niet meer op.

## 6. Samenvatting

Kort, in deze volgorde:
- aantal nieuwe posts per platform
- daarvan gekoppeld aan een concept, eigen, hergeplaatst
- hoeveel pillars update zelf heeft ingeschat, met de verdeling in één regel
- nog te koppelen (met de namen)
- aantal paren in `About Me/Review/` dat klaarligt voor `@voice` in het project About Me Edits
- wat er niet lukte (een platform niet gekoppeld, Apify zonder tegoed, map niet bereikbaar)

Bij een ingeplande taak is dit de samenvatting van de taak. Stel geen vragen; wat aandacht vraagt staat in Notion en komt terug in `@planner week`.
