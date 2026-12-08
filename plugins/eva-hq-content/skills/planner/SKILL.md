---
name: planner
description: De maandplanner voor social content, en de plek waar je geplaatste posts en cijfers in je systeem komen. @planner update haalt geplaatste posts met tekst en cijfers op in de Content-database in Notion (ook als ingeplande taak, ook zonder maandplan). @planner maand kijkt terug en zet het skelet. @planner week vult de slots van de week. Schrijft zelf geen posts; dat doen @content en @repurpose. TRIGGERS op @planner, "@planner update", "@planner update instagram", "@planner update linkedin", "@planner maand", "@planner week", "cijfers bijwerken", "haal mijn posts op", "maak mijn maandplan", "wat post ik deze week", "vul de slots van deze week", "hoe ging de contentmaand", "plan mijn lancering in", of elke vraag om geplaatste posts en cijfers op te halen, content in te plannen of terug te kijken op de contentmaand. Vereist de save-skill; maand en week ook planner.md uit de les 'Je planner-profiel'.
---

# planner

De planner plant, de makers maken. Deze skill onderhoudt de Content-database in Notion: één regel per slot in het maandplan en één regel per geplaatste post. Hij bepaalt wanneer er iets komt, op welk platform, met welke pillar en uit welke bron, en legt per week de opties voor. Het schrijven gebeurt in `@content` (hergebruik, inspiratie, eigen) of `@repurpose` (oogst), die allebei een route "uit het maandplan" hebben.

Daarnaast haalt deze skill met `@planner update` binnen wat er geplaatst is: de link, de definitieve tekst en de cijfers. Dat werkt ook voor wie geen maandplan maakt; het dashboard en `@voice` lezen hieruit.

Waarom alles in Notion: het maandplan, de geplaatste posts en de cijfers zijn het deel van het systeem waar de klant, een VA en het dashboard naar kijken, ook op de telefoon. Dat moet één plek zijn. De klant hoeft zelf niet in Notion te werken; Claude schrijft en leest daar.

## Drie aanroepen

| Aanroep | Wanneer | Wat |
|---|---|---|
| `@planner update` | Wekelijks, als ingeplande taak (kan ook vaker, maandelijks of met de hand; per platform met `@planner update instagram` of `@planner update linkedin`) | Geplaatste posts ophalen, koppelen aan hun regel, cijfers bijwerken, before/after-paren sluiten |
| `@planner maand` | Begin van de maand, met de hand of als ingeplande taak | Terugblik op de vorige maand met een voorstel voor de mix, daarna het skelet voor de nieuwe maand; zonder iemand erbij als voorstel, dat pas na akkoord in Notion komt |
| `@planner week` | Elke week, met de klant erbij | Open vragen afhandelen, dan de Inbox-slots van deze week vullen met een voorselectie |

Zegt de klant alleen `@planner`, kijk dan zelf wat aan de beurt is en zeg dat in één zin: geen skelet voor deze maand, dan maand. Wel een skelet en de huidige week heeft nog Inbox-slots, dan week. Is de laatste update ouder dan een week, stel dan eerst update voor.

## Met of zonder iemand erbij

`@planner update` en `@planner maand` kunnen als ingeplande taak draaien, zonder dat er iemand meekijkt. Merk je dat er niemand is om te antwoorden (de opdracht komt van een ingeplande taak, of er komt geen reactie), stel dan geen vragen en wacht niet op akkoord. Doe wat zonder akkoord mag (staat per aanroep hieronder), zet wat wel akkoord nodig heeft klaar als voorstel, en sluit af met een korte samenvatting. Bij een run met de klant erbij werk je zoals gewoonlijk: voorstel eerst, dan schrijven.

## Wat je leest, en waar

Lees alleen wat de aanroep nodig heeft.

1. **De Content-database in Notion.** De `save`-skill is de ene persoonlijke bron voor de Notion-databases: laad die skill, lees daar de regel `Systeempagina:` en fetch die pagina. Pak de database die volgens de matchregel van de save-skill "Content" heet, en fetch die data source voor het schema met de exacte namen van velden en opties. Na de eerste run staat de URL ook in planner.md sectie 7 (regel `Maandplan:`); lees hem daarna van daar, als planner.md er is. De Inspiratiedatabase (voor inspiratie-slots) haal je van dezelfde pagina.
2. `Resources/Fundament/planner.md` in de werkmap van de Content Manager (`Operations/Content/`): ritme en platforms (sectie 1), bronverdeling (2), hergebruik (3), Bronarchief-reeksen (4), werkwijze met opties per slot en plaatsen per platform (5), etalage (6), koppelingen en paden (7). Nodig voor maand en week; update werkt zonder.
3. `Resources/Fundament/strategie.md`: basismix over de vijf intent-pillars (sectie 3) en de topic-pillars (sectie 1).
4. Bij een lancering: de Offer Snapshot van het aanbod in About Me, als die er is, en `Resources/Fundament/Lanceringen/` voor eerdere briefings.
5. Referentiebestanden van deze skill, per aanroep: `references/update.md` (update), `references/terugblik.md` (maand), `references/skelet.md` (maand), `references/lancering.md` (maand, alleen bij een lancering). Lees ze op het moment dat je die stap doet, niet vooraf.

**Zoeken in Notion.** Zoek altijd door de Content-database te bevragen met filters en sortering op velden (de rows-modus van de Notion-koppeling), niet met de zoekfunctie over de hele workspace en niet met SQL: die zijn op een gratis Notion-abonnement beperkt. De optienamen dragen meestal een emoji (`📥 Inbox`, `📸 Instagram`); gebruik ze letterlijk uit het schema.

## Eerste run

Doe dit één keer, en alleen wat nog ontbreekt. Controleer eerst, want de klant kan een stap al hebben gedaan.

1. Heeft de Content-database de velden die het systeem gebruikt? Voeg toe wat ontbreekt met één schema-update. Bestaande velden en regels blijven onaangeroerd.
   - `Pillar` select: Authority, Vision, Connection, Embodiment, Launch
   - `Bron` select: Oogst, Hergebruik, Inspiratie, Eigen
   - `Etalage` text
   - `URL` url (de link van de geplaatste post)
   - `Weergaven`, `Bereik`, `Likes`, `Reacties`, `Opgeslagen`, `Gedeeld` number
   - `Gem. kijktijd (sec)`, `Totale kijktijd (min)`, `Skip rate (%)` number
   - `Cijfers` select: Jong, Afgerond
   - `Bijgewerkt op` date
   - `Niet hergebruiken` checkbox
   - `Koppelen` text (leeg, of de kandidaten als een post nog gekoppeld moet worden)
   - `Repurposed from` relation naar dezelfde database, tweezijdig, met als tegenhanger `Hergeplaatst als`. Bestaat `Repurposed from` al als eenzijdige relatie, kijk dan eerst of er regels zijn waarin hij is ingevuld. Maak hem daarna tweezijdig en controleer welk veld nu de bestaande koppelingen bevat. Staan ze onder `Hergeplaatst als`, wissel dan de namen van de twee velden om, zodat de bestaande koppelingen onder `Repurposed from` blijven staan.
2. Maand en week: bestaat `planner.md`? Nee: stop, verwijs naar de les 'Je planner-profiel'. Update werkt zonder.
3. Staat de URL van de Content-database in planner.md sectie 7 (regel `Maandplan:`)? Nee: schrijf hem erin en zeg dat je dat gedaan hebt.
4. Is er een kalenderweergave op Publicatie? Nee: maak de weergave "Planning kalender" aan (calendar by Publicatie, toon Naam, Platform, Status). Zeg één keer dat de klant de kalender in Notion zelf op "week" kan zetten; dat kan de koppeling niet instellen.

## Statussen

| Status | Betekent |
|---|---|
| Inbox | Leeg slot uit het skelet, nog geen keuze |
| Scheduled | Optie gekozen, nog niet geschreven |
| Drafting | Concept staat in de pagina van de regel (door de maker gezet) |
| Review | Definitieve tekst staat er, Caption gevuld (door de maker gezet) |
| Published | Geplaatst, gekoppeld door `@planner update` |
| Discarded | Overgeslagen of niet meer geplaatst; blijft staan en telt mee in de terugblik |

Een slot dat overgeslagen wordt schuift niet op naar de week erna. Wat niet gehaald is, is informatie voor de terugblik, geen achterstand die meegesleept wordt.

## @planner update

Lees `references/update.md`. In het kort:

1. **Ophalen.** Per gekoppeld platform, of alleen het platform dat de aanroep noemt (`@planner update instagram`, `@planner update linkedin`). Instagram via de Instagram-koppeling: elke run alle posts met hun cijfers. LinkedIn via Apify: de nieuwe posts sinds de laatste update, plus de cijfers van de LinkedIn-regels met `Cijfers = Jong`. Werk alleen regels bij waarin een cijfer veranderde.
2. **Koppelen.** Koppel elke nieuwe post aan een open regel (Drafting, Review of Scheduled) volgens de koppelregels in `update.md`. Duidelijke match: de regel krijgt URL, cijfers, Caption en status Published. Herplaatsing van een eerdere post: nieuwe regel met Bron Hergebruik en Repurposed from. Geen passende open regel: nieuwe regel met Bron Eigen en een pillar volgens de vijf intent-pillars. Twijfel: niet koppelen, kandidaten in `Koppelen`. Update vult een Pillar alleen als het veld leeg is; een ingevulde Pillar verandert hij nooit.
3. **Paren sluiten.** Bij elke gekoppelde regel met een concept in de pagina: schrijf het complete before/after-paar in `About Me/Review/` (zie `update.md`). Dat is de enige plek waar deze skill in About Me schrijft.
4. **Cijfers afronden, alleen LinkedIn.** Een LinkedIn-post gaat vier weken na plaatsing op `Cijfers = Afgerond` en wordt daarna niet meer opgehaald. Instagram-posts rond je nooit af.
5. **Samenvatting.** Hoeveel posts nieuw, gekoppeld, eigen, hergeplaatst, nog te koppelen, en hoeveel paren er klaarliggen voor `@voice` in het project About Me Edits.

Update mag alles zonder akkoord: hij haalt op en registreert wat er al gebeurd is. Hij zet nooit een regel op Discarded en koppelt nooit bij twijfel.

## @planner maand

1. **Update eerst.** Is de laatste update ouder dan een dag, draai dan eerst `@planner update`, zodat de terugblik op actuele cijfers staat.
2. **Terugblik op de vorige maand.** Volgens `references/terugblik.md`: gepland tegenover geplaatst per pillar en per bron, de cijfers per pillar uit de Published-regels, posts buiten het plan, open regels en nog te koppelen posts. Daaruit één voorstel voor de mix (strategie.md sectie 3), de bronverdeling (planner.md sectie 2) en de etalage (sectie 6). Met de klant erbij: voorleggen en na akkoord bijwerken. Zonder iemand erbij: zet het voorstel als nieuwe sectie `## Voorstel [maand]` onderaan planner.md; `@planner week` legt het voor.
3. **Maand bepalen.** Standaard de komende maand als het de laatste week is, anders de huidige. Bestaat er al een skelet voor die maand (regels met een Publicatie-datum in die maand en een gevulde Pillar, of een `## Skelet [maand]` onderaan planner.md), meld dat en vraag of je aanvult of stopt; zonder iemand erbij stop je en zeg je het in de samenvatting. Nooit stilzwijgend een tweede skelet naast het eerste.
4. **Etalage lezen.** Sectie 6 van planner.md voor deze én de volgende maand. Staat er een lancering waarvan het opwarmen in deze maand begint, doe dan eerst de lanceerbriefing uit `references/lancering.md`. Zonder iemand erbij: zet geen Launch-slots op aannames; plan de lanceerperiode als gewone slots en zeg in de samenvatting dat de lanceerbriefing nog met de klant gedaan moet worden.
5. **Skelet afleiden.** Volgens `references/skelet.md`, met de huidige mix en bronverdeling (een nog niet goedgekeurd voorstel geldt nog niet).
6. **Voorleggen.** Met de klant erbij: toon het skelet per week en wacht op akkoord. Zonder iemand erbij: zet het skelet als sectie `## Skelet [maand JJJJ]` onderaan planner.md (de tabel per week en de telling uit `skelet.md` stap 5) en zet niets in Notion. Wat in Notion staat, is altijd met de klant overlegd.
7. **Naar Notion, alleen na akkoord.** Per slot één regel, in één batch (velden in `skelet.md`).
8. **Afsluiten.** Hoeveel slots er staan, hoeveel Launch, wat er klaarstaat voor `@planner week` (voorstel, open regels), en of er paren klaarliggen voor `@voice`.

## @planner week

1. **Open vragen eerst, kort.** Voor je de week vult, in deze volgorde en alleen als ze er zijn, elk in één zin als vraag:
   - Staat er een `## Voorstel [maand]` onderaan planner.md: leg het voor. Na akkoord werk je strategie.md sectie 3, planner.md sectie 2 en 6 bij, zet je `laatst_herzien` op vandaag en haal je de voorstel-sectie weg. Bij nee: haal de sectie weg en laat alles staan.
   - Staat er een `## Skelet [maand]` onderaan planner.md: leg het per week voor. Is de mix of bronverdeling net gewijzigd, reken het skelet dan eerst opnieuw uit volgens `references/skelet.md`. Na akkoord (met eventuele schuifjes) zet je het in Notion zoals bij `@planner maand` stap 7 en haal je de sectie weg. Zonder akkoord blijft het staan en vul je deze week niets.
   - Regels met iets in `Koppelen`: "Deze post van [datum] (eerste regel), hoort die bij [concept], of is het een eigen post?" Na het antwoord koppel je zoals update dat doet (inclusief het paar) of maak je hem eigen.
   - Open regels (Scheduled, Drafting of Review) met een Publicatie-datum vóór deze week: "Nog plaatsen of weg?" Weg wordt Discarded; nooit zelf op Discarded zetten.
   Wil de klant de vragen nu overslaan, ga dan door; ze komen de volgende keer terug.
2. **Slots ophalen.** Query de Content-database op Status Inbox, een gevulde Pillar en Publicatie binnen deze week (maandag tot en met zondag; vraag welke week als de klant een andere bedoelt). Geen Inbox-slots: zeg dat de week al gevuld is of dat er geen skelet is, en stel de passende aanroep voor.
3. **Per slot een voorselectie.** Werk slot voor slot, één slot per bericht, tenzij de klant alles in één keer wil. Het aantal opties staat in planner.md sectie 5, altijd met één aanrader en één regel waarom. De bron bepaalt waar de opties vandaan komen:
   - **Oogst**: afleveringen uit de Bronarchief-reeksen in sectie 4. Kijk in de REEKS.md of de indextabel van die reeks naar onderwerpen die bij de pillar passen, en lees in de kolom Oogst-log van die aflevering wat er al uit geoogst is. Een aflevering met een Oogst-log stel je alleen voor met een invalshoek die daar nog niet in staat, en dat zeg je erbij. Noem reeks en aflevering. Alleen geanonimiseerd materiaal uit gesprekken met klanten of coachees. Een geschreven reeks (nieuwsbrief, blog) telt als oogst zoals een call.
   - **Hergebruik**: Published-regels uit de Content-database, ouder dan de hergebruiktermijn uit sectie 3, met `Niet hergebruiken` uit, passend bij de pillar. Kijk via `Hergeplaatst als` wanneer een post voor het laatst opnieuw geplaatst is; ook die datum moet buiten de termijn vallen. Sorteer op de cijfers (opgeslagen en gedeeld eerst) en noem datum, eerste regel en één cijfer.
   - **Inspiratie**: Inbox-items uit de Inspiratiedatabase die bij de pillar en het platform passen. Noem titel en de kern uit de Notities.
   - **Eigen**: geen opties uit een bron; vraag waar de klant deze post over wil hebben en stel op basis van de topic-pillars twee invalshoeken voor.
   - **Launch**: de opties volgen uit de fase in Notities en de briefing; zie `references/lancering.md` onder "Opties per fase".
   Staat "Claude kiest bij twijfel: ja" in sectie 5, kies dan de aanrader zodra de klant "kies jij maar" zegt.
4. **Vastleggen.** Na de keuze: Naam wordt de gekozen optie in een paar woorden (de datum blijft in Publicatie), Status Scheduled, de keuze en de herkomst in Notities (reeks en aflevering, of de kern van het idee), bij een inspiratie-item de relatie Inspired by, bij hergebruik de relatie Repurposed from naar de oorspronkelijke post. Pillar, Bron en Etalage blijven zoals het skelet ze zette; een bewuste afwijking noteer je in Notities.
5. **Doorgeven.** Zeg per gevuld slot welke skill het maakt: oogst naar `@repurpose`, de rest naar `@content`, allebei met "uit het maandplan" en de naam van het slot. De planner schrijft zelf geen post, ook niet als de klant erom vraagt; verwijs dan naar de maker, want daar zit de before/after-stap die de eigen stem bewaakt.

## Regels

- Alleen feedposts. Stories, mails en ads vallen buiten deze skill; het aftellen in stories tijdens een lancering loopt naast de feedslots, dat zeg je één keer bij de lanceerbriefing.
- Het maandplan en de geplaatste posts leven alleen in Notion. Geen lokale spiegel en geen voorraadbestand; wat in Notion staat is de waarheid.
- Getallen en voorkeuren komen uit planner.md en strategie.md. Verzin geen ritme, geen verdeling en geen termijn; ontbreekt iets, zeg dat en vraag het, of stuur terug naar de les 'Je planner-profiel'.
- Vraag nooit iets dat je zelf kunt nakijken: of het skelet er al staat, of een veld bestaat, of de vorige lancering een briefing heeft.
- Met de klant erbij: voorstel eerst, dan pas schrijven. Zonder iemand erbij geldt wat per aanroep hierboven staat.
- In About Me schrijft deze skill alleen het complete paar in `About Me/Review/`. Verder niets in About Me.

## Foutafhandeling

- `planner.md` ontbreekt bij maand of week: stop, verwijs naar de les 'Je planner-profiel'. Update werkt wel.
- Save-skill niet geïnstalleerd, geen link op de regel `Systeempagina:`, of geen database "Content" op die pagina: zeg wat er ontbreekt, verwijs naar de lessen 'Notion-templates installeren en personaliseren' en 'Skill inrichten: Save All (@save)' van Inspiration & Ideas en stop.
- Schema-update of aanmaken van de weergave faalt: meld het en geef de velden en de weergave-instelling zodat de klant ze zelf in Notion kan aanmaken.
- Een platform is niet gekoppeld (geen Instagram-koppeling, geen Apify): sla dat platform over en zeg het één keer in de samenvatting, met de les 'Je eigen posts ophalen' als verwijzing.
- `About Me/Review/` niet bereikbaar (bijvoorbeeld een ingeplande taak zonder toegang tot de map): koppel wel in Notion, laat het paar staan en zet in de samenvatting dat de paren bij de volgende run met toegang worden geschreven. Update herkent dat aan regels die Published zijn, een concept hebben en nog geen paar.
- Geen Bronarchief (sectie 4 op nee) terwijl de bronverdeling oogst bevat: meld de tegenstrijdigheid en stel voor de oogst-slots deze maand als hergebruik of eigen te plannen, of het profiel bij te werken.
- Inspiratiedatabase leeg: zeg dat de inspiratie-slots deze week open staan en stel voor eerst `@ideate`, `@briefing` of `@inspire` te draaien, of het slot als eigen te vullen.
- Een lancering in de etalage zonder datum of aanbod: doe de briefing niet op aannames, vraag de vier feiten en plan pas daarna.

*Versie 08-12-2026: @planner update (geplaatste posts, cijfers en paren in Notion en About Me/Review/) vervangt @planner review; de terugblik zit in @planner maand; update en maand kunnen als ingeplande taak draaien; hergebruik uit de Content-database in plaats van het voorraadbestand; oogst kijkt naar de Oogst-log; zoeken via filters op velden.*

*Versie 08-12-2026 (0.2.1): bij het tweezijdig maken van Repurposed from blijven bestaande koppelingen onder Repurposed from staan.*

*Versie 08-12-2026 (0.2.2): update deelt nieuwe posts in bij de vijf intent-pillars, alleen als de Pillar leeg is; de terugblik noemt ingeschatte pillars ter controle.*

*Versie 08-12-2026 (0.2.3): update per platform aan te roepen; Instagram rondt nooit af en werkt alleen veranderde regels bij; alleen LinkedIn rondt af, na vier weken; de terugblik telt elke post met zijn cijfers van dat moment.*

*Versie 08-12-2026 (0.2.4): `@planner update linkedin` werkt ook zonder planner.md en zonder bestaande LinkedIn-regels; de profiel-URL wordt één keer gevraagd en in de Notities van de LinkedIn-regels bewaard.*
