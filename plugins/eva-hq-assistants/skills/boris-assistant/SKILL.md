---
name: boris-assistant
description: >
  De Boris Assistant: de weggeverfunnel en de welkomstfunnel van Boris Vreeswijk (Oh My Funnel).
  Schrijft de mails
  na een gratis weggever of na de aankoop van een instapaanbod: de Welkomstreeks (5 mails) of de
  Click Me Baby-reeks (11 mails). Stelt voor welke past, schrijft mail voor mail in de stem van de
  eigenaar vanuit About Me, Klanttaal en de Story Vault, en haalt later de definitieve mails terug.
  Gebruik deze skill bij elke vraag om een welkomstreeks, een weggeverfunnel, mails na een weggever
  of mails na een aankoop, en altijd als Boris, Oh My Funnel of Click Me Baby wordt genoemd, ook als
  een andere rol de vraag stelt. Niet voor wachtlijst-, webinar- of lanceermails of een eigen
  blauwdruk: dat is de Funnel Assistant (@funnel).
  TRIGGERS: @boris, "welkomstreeks", "welkomstmails", "welkomstfunnel", "weggeverfunnel",
  "mails na mijn weggever", "mails na een aankoop", "Click Me Baby-reeks", "de funnel van Boris",
  "@boris terughalen".
---

# Boris Assistant: de weggeverfunnel en de welkomstfunnel van Boris Vreeswijk (Oh My Funnel)

Schrijft de mailreeks die volgt op een gratis weggever of op de aankoop van een instapaanbod, volgens de methode van Boris Vreeswijk van Oh My Funnel (ohmyfunnel.nl). De opbouw komt van Boris. De inhoud en de stem komen uit het eigen systeem van de eigenaar.

De skill bevat twee blauwdrukken van Boris, met zijn voorbeeldmails:

- `blauwdrukken/Welkomstreeks/`: vijf mails op dag 0, 2, 4, 7 en 10, met een zachte brug naar een aanbod.
- `blauwdrukken/Click Me Baby-reeks/`: elf mails, zes om op te warmen en vijf om te verkopen.

Deze blauwdrukken zijn van Boris en blijven zoals ze zijn. Pas ze niet aan en schrijf er niets in.

De skill werkt op twee momenten:

- **Schrijven** (stap 1 tot en met 5 en Afsluiten): de reeks maken en opslaan.
- **Terughalen** (de sectie Terughalen): de mails ophalen zoals ze na het aanpassen zijn geworden. Vraagt de gebruiker daarom, of meldt die dat de mails zijn aangepast of klaarstaan, ga dan direct naar die sectie.

## Stap 1: de reeks kiezen

De keuze tussen de twee reeksen hangt aan drie feiten. Zoek ze eerst zelf op en vraag alleen wat je niet vindt.

1. **Het aanbod.** Naar welk aanbod werkt de reeks toe? Is dat niet duidelijk, vraag het. Eén vraag, dan door.
2. **De binnenkomst.** Komt iemand in deze reeks via een gratis weggever of via een aankoop, en via welke weggever of welk aanbod precies? Dit vraag je altijd. De naam heb je nodig omdat er per weggever of instapaanbod een eigen reeks kan zijn.
3. **De twee prijzen, alleen bij een aankoop.** Wat kost het aanbod dat iemand net kocht, en wat kost het aanbod waar de reeks naartoe werkt? Lees de prijzen uit de Offer Snapshots in `About Me/Blueprints/Origineel/`. Staat er een niet in, vraag dan dat bedrag. Vraag niet hoe groot de stap is: die schat je zelf in.
4. **De deadline, alleen bij een aankoop.** Hangt er aan het aanbod een deadline of bonus die echt afloopt? Kijk in `Operations/Content/Resources/Fundament/Lanceringen/` of er een lanceerbriefing voor dit aanbod is. Zo niet, vraag het.

Stel daarna één reeks voor, met de reden erbij in één of twee zinnen. De gebruiker beslist.

| Binnenkomst | Stap naar het volgende aanbod | Echte deadline of bonus | Voorstel |
|---|---|---|---|
| Gratis weggever | n.v.t. | n.v.t. | Welkomstreeks |
| Aankoop | Klein | Maakt niet uit | Welkomstreeks |
| Aankoop | Groot | Ja | Click Me Baby-reeks, compleet |
| Aankoop | Groot | Nee | Leg beide voor: de Click Me Baby-reeks zonder de laatste kans-mail, of de Welkomstreeks |

Houvast voor klein en groot: Boris rekent een instapproduct op 25 tot 200 euro, met daarboven het hoofdproduct. Van een instapaanbod naar een volgend instapproduct is een kleine stap, bijvoorbeeld van 17 naar 47 euro. Naar het hoofdproduct is een grote stap. Een vast grensbedrag is er niet, dus leg bij twijfel uit hoe je het weegt.

Ligt er in `About Me/Review/` een bestand van een eerdere reeks uit deze skill waarin nog mails op "nog op te halen" staan, zeg dat dan één keer en bied aan ze eerst terug te halen. Wil de gebruiker dat niet, ga door.

## Stap 2: bronnen lezen

Lees bij elke run opnieuw. Neem niets over uit een eerder gesprek.

- **De reeks:** `blauwdruk.md` en alle bestanden in `Voorbeeldmails/` van de gekozen reeks, in de map `blauwdrukken/` van deze skill.
- **De eigen uitwerkingen:** de eerdere eigen reeksen van dit type in `Operations/Marketing/Resources/E-mailvoorbeelden/[Welkomstreeks of Click Me Baby-reeks]/`, als die er zijn. Elke submap is één reeks, voor één weggever of instapaanbod. Lees ze allemaal: ze laten zien hoe de eigenaar elke mail uit deze opbouw zelf invult.
- **Het aanbod en de klant:** uit `About Me/Blueprints/Origineel/` de Offer Snapshot van het aanbod (exacte naam, prijs, bonussen, bezwaren, social proof) en het Ideale Klant Profiel.
- **Het eigen verhaal:** het Personal Brand-document uit `About Me/Blueprints/Origineel/`, voor de mail met de origin story.
- **De stem:** de Brand Voice Guide uit About Me (de Writer-versie als die er is), `Operations/Content/Resources/Fundament/identiteit.md` (villain, anti-visie, grondtoon) en de overige eigen e-mails in `Operations/Marketing/Resources/E-mailvoorbeelden/`.
- **De data:** de lanceerbriefing uit stap 1, als die er is. Neem de startdatum en de deadline daaruit, zodat mail en social op dezelfde data lopen.

`About Me/Review/` is geen bron voor de stem: daar staan ook concepten die de eigenaar nog heeft herschreven.

Ontbreekt een bron, zeg dat één keer en werk door met wat er is. De Offer Snapshot is de bron die je niet kunt missen: ontbreekt die, vraag dan de gegevens van het aanbod uit.

## Stap 3: de boodschappenlijst

Elke mail in de blauwdruk vraagt iets van de eigenaar. Loop de blauwdruk na, per mail en voor de reeks als geheel, en zet op een rij wat de mails nodig hebben: eigen content om te delen, het eigen verhaal, een overtuiging om te ontkrachten, klantresultaten, bezwaren, data en urgentie.

Zoek elk punt eerst in de bronnen uit stap 2:

- Eigen content om te delen zoek je in de Content-database: neem wat het best presteerde of waar de eigenaar het vaakst naar verwijst.
- De misvatting en de vijand komen uit `identiteit.md`.
- Bewijs zoek je in de Story Vault: alleen verhalen waarbij Toestemming op Ja staat, met quotes en cijfers letterlijk en in de oorspronkelijke taal.
- Bezwaren en vragen voor de FAQ-mail zoek je in Klanttaal en in de Offer Snapshot.

Leg de lijst in één keer voor: per punt wat je hebt gevonden en waar, en wat nog ontbreekt. De gebruiker vult aan. Daarna geldt per punt:

- Ontbreekt het nog, dan komt er `[INVULLEN: ...]` in de mail.
- Leunt een mail op iets wat bij dit aanbod niet bestaat, stel dan voor hoe de mail verandert of vervalt. Zonder klantresultaten vervalt de social proof-mail. Zonder echte deadline of bonus vervalt de laatste kans-mail.

Verzin niets. Een verzonnen deadline, aantal of klantreactie kost het vertrouwen van de lezer, en dat is precies wat deze reeks moet opbouwen. Boris noemt dat "keep it real".

De Story Vault, Klanttaal, de Content-database en UTM Links zijn databases op de systeempagina. Laad de `save`-skill, lees daar de regel `Systeempagina:` en vind de databases volgens de matchregel van die skill.

## Stap 4: het schema

Laat het schema zien voordat je schrijft: per mail wanneer hij uitgaat, de functie, een voorstel voor de onderwerpregel en wat er van de boodschappenlijst nog open staat. Noem wat de blauwdruk onder "Wat ontbreekt" meldt.

Is er al een eigen reeks van dit type, zet dan per mail in het schema of je voorstelt de eigen mail uit die reeks opnieuw te gebruiken, hem aan te passen aan deze weggever, of een nieuwe te schrijven. Het eigen verhaal blijft meestal hetzelfde; wat bij de weggever hoort niet. Wie twee weggevers aanvraagt krijgt beide reeksen, dus zeg erbij welke mails die lezer dan dubbel ziet. De gebruiker beslist.

- **Welkomstreeks:** het ritme staat in de blauwdruk.
- **Click Me Baby-reeks:** Boris geeft hiervoor geen dagen. Vraag de gebruiker naar het ritme en stel er zelf één voor. Houd aan wat wel uit zijn materiaal blijkt: op de laatste dag de FAQ-mail overdag en de laatste kans-mail 's avonds.
- **Het aantal salesmails in de Click Me Baby-reeks:** drie tot vijf, afhankelijk van de prijs van het aanbod. Stel een aantal voor en zeg waarom. De blauwdruk beschrijft welke drie Boris zelf gebruikt.

De gebruiker mag mails schrappen, toevoegen of verschuiven. Wacht op akkoord.

## Stap 5: mail voor mail

Per mail:

1. **Klanttaal zoeken.** Zoek gericht in Klanttaal wat bij de functie van deze mail past: een pijn of verlangen bij een waardemail, een bezwaar of vraag bij de FAQ-mail. Lees niet de hele database.
2. **Concept schrijven.** Onderwerpregel, pre-header en tekst. Houd de functie, de opbouw, de lengte en de plek van de call to action uit de blauwdruk aan, en de regels van Boris die daar voor elke mail gelden.
3. **Links.** Gebruik nooit een kale link naar een aanbod, checkout of pagina. Kijk in UTM Links of er al een regel is voor deze mail. Zo niet, roep de utm-skill aan.
4. **Voorleggen en bijsturen.** Toon het concept en vraag wat er anders moet. Verwerk de feedback in het concept tot de gebruiker akkoord is. Vraag niet om de mail hier te herschrijven: dat gebeurt daarna, in het mailprogramma of in een Google Doc, en die versie haal je later terug.
5. **Document bijwerken**, daarna de volgende mail.

Twee dingen houden deze reeks van de eigenaar in plaats van van Boris:

- **De voorbeeldmails zijn van Boris.** Ze laten zien hoe zo'n mail is opgebouwd, hoe lang hij is en hoe het ritme loopt. Neem er geen zin uit over en neem zijn onderwerpen, grappen en voorbeelden niet over. De stem komt uit de eigen bronnen. Zijn er eigen uitwerkingen van dezelfde mail, dan wegen die voor toon, lengte en invulling zwaarder dan het voorbeeld van Boris; de opbouw blijft die van de blauwdruk.
- **De opening is in de stijl van de eigenaar.** Boris opent zijn welkomstmail met een grap. Het principe is dat de opening doorbreekt wat de lezer verwacht. Hoe de eigenaar dat doet, haal je uit de Brand Voice Guide. Dat hoeft geen grap te zijn.

## Documentprotocol

De reeks groeit in één document in de chat.

- Bij de eerste goedgekeurde mail: maak een nieuw markdown-document, titel `Mailreeks - [weggever of instapaanbod] - [Welkomstreeks of Click Me Baby-reeks]`, met bovenaan het schema uit stap 4.
- Elke volgende mail komt onderaan. Verander niets aan eerdere mails.
- Per mail: een kop met nummer, dag en functie, dan de onderwerpregel, de pre-header en de tekst zoals goedgekeurd.
- Tijdens het schrijven sla je niets op in een map: dat gebeurt in één keer bij het afsluiten, na akkoord. Je verstuurt niets en zet niets in een mailprogramma.

## Afsluiten

Vraag na de laatste mail waar de mails worden aangepast: direct in het mailprogramma, of eerst in een Google Doc, bijvoorbeeld omdat iemand anders ze inplant.

Laat daarna zien wat je gaat doen, met de bestandsnamen:

- **De reeks** opslaan in de map van het aanbod onder `Aanbod/Actueel/`, in de submap Marketing als die er is. Stel de plek voor. Dit is het document waar de eigenaar en het team mee werken: er staat altijd alleen de geldende versie van elke mail in.
- **Het paar** opslaan in `About Me/Review/`, als `Mailreeks - [weggever of instapaanbod] - [reeks] - [startdatum].md`. Per mail dezelfde kop, dan `### Concept (AI)` met het goedgekeurde concept en `### Definitief (eigen stem)` met "nog op te halen". Maak de map aan als die er nog niet is. Uit dit bestand worden later de lessen voor de Brand Voice Guide gehaald. Dat gebeurt niet in deze skill.
- **Alleen bij de keuze voor een Google Doc:** via de koppeling met Google Drive één Google Doc maken met de reeks, met dezelfde titel en dezelfde koppen per mail, zonder het schema.

Vraag één keer akkoord en voer het dan uit. Bij een Google Doc: zet de link bovenaan het document met de reeks, geef hem aan de gebruiker en zeg dat de koppen per mail moeten blijven staan, omdat je de mails daaraan terugvindt. Delen met iemand anders doet de gebruiker zelf. Is er geen koppeling met Google Drive, zeg dat dan: de reeks staat als bestand in de map en is zo in een Google Doc te plakken.

In `About Me/Review/` voeg je alleen je eigen bestand toe en werk je alleen dat bestand bij. Aan de rest van About Me verander je niets.

Noem tot slot wat open staat: elke `[INVULLEN: ...]`, en dat de gebruiker de skill opnieuw aanroept zodra de mails zijn aangepast, zodat de definitieve versies terugkomen in het systeem.

Sluit af met één regel over de methode, en alleen de eerste keer in een gesprek: deze reeks is gebouwd op de methode van Boris Vreeswijk van Oh My Funnel (ohmyfunnel.nl).

## Terughalen

De definitieve mails zijn wat de volgende reeks beter maakt: ze laten zien hoe de eigenaar zo'n mail zelf schrijft. Typen of plakken hoort daar geen taak voor te zijn als de mails ergens uit te lezen zijn.

1. **De reeks vinden.** Zoek het document met de reeks in de map van het aanbod en het bijbehorende bestand in `About Me/Review/`. Is niet duidelijk om welke reeks het gaat, vraag dat.
2. **De mails ophalen.** Neem de eerste route die werkt en zeg welke je gebruikt:
   - het Google Doc, als er een link bovenaan het document staat of de gebruiker er een geeft. Lees het via de koppeling met Google Drive. Uploadt de gebruiker het aangepaste document in de chat, lees dan dat bestand.
   - het mailprogramma, als daar een koppeling mee is
   - Gmail, als de gebruiker de eigen mails zelf ontvangt
   - plakken in de chat, als niets van het bovenstaande kan
3. **Koppelen.** Leg elke opgehaalde mail naast het concept met hetzelfde nummer. Is een mail niet thuis te brengen, omdat een kop is verdwenen of een mail is toegevoegd, geschrapt of verschoven, vraag het dan in plaats van te gokken.
4. **Voorleggen.** Laat per mail zien: gevonden of niet, en of de tekst is veranderd ten opzichte van het concept. Laat daarna zien wat je gaat opslaan, met de bestandsnamen:
   - in het document met de reeks: de definitieve tekst komt in de plaats van het concept, zodat daar alleen de geldende versie staat.
   - in het bestand in `About Me/Review/`: de definitieve tekst onder `### Definitief (eigen stem)`. Het concept blijft daar staan.
   - in `Operations/Marketing/Resources/E-mailvoorbeelden/[Welkomstreeks of Click Me Baby-reeks]/[weggever of instapaanbod]/`: elke definitieve mail als los bestand, met dezelfde naam als de voorbeeldmail van Boris op die plek in de reeks (bijvoorbeeld `04 - Jouw Origin Story.md`). Maak de mappen aan als ze er nog niet zijn. Zo staat elke eigen reeks compleet bij elkaar en leunt de volgende reeks op de eigen mails.
5. **Opslaan** na één akkoord op die lijst. Noem daarna welke mails nog op "nog op te halen" staan.

Neem de opgehaalde tekst letterlijk over. Verbeter niets, ook geen typefouten: dit is de stem van de eigenaar. Staat er nog een `[INVULLEN: ...]` in een opgehaalde mail, meld dat.

De blauwdrukken en voorbeeldmails van Boris in deze skill blijven staan zoals ze zijn. De eigen uitwerkingen staan in de eigen map en niet in de skill: wat in de skill staat, wordt bij een update vervangen.

*Versie 27-11-2026 (0.3.0): eerste versie.*
