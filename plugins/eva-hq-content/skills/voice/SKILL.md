---
name: voice
description: Leert van wat je zelf verandert aan wat Claude voor je schrijft. Leest de before/after-paren in About Me/Review/ (concepten van posts en mails naast de versie die jij plaatste of verstuurde), zoekt wat je steeds op dezelfde manier verandert, en stelt per patroon één aanpassing van je AI Brand Voice Guide voor. Schrijft pas na akkoord. Draait in het project About Me Edits. TRIGGERS op @voice, "verwerk mijn paren", "leer van mijn herschrijvingen", "wat verander ik steeds", "werk mijn Brand Voice Guide bij met mijn paren", "review mijn paren", of elke vraag om de Brand Voice Guide bij te werken op basis van wat de gebruiker zelf aan concepten heeft veranderd.
---

# voice

Deze skill leert de Brand Voice Guide van wat de eigenaar zelf verandert. Elke keer dat Claude een concept schrijft en de eigenaar het herschrijft voor het geplaatst of verstuurd wordt, ontstaat een paar: het concept en de eigen versie. Eén paar zegt weinig; wat over meerdere paren terugkomt, is stem. Dat stelt deze skill voor als aanpassing van de AI Brand Voice Guide, en pas na akkoord schrijft hij het erin.

Draai deze skill in het project About Me Edits: dat is het enige project dat in About Me mag schrijven, en de Brand Voice Guide staat in About Me.

## Waar de paren vandaan komen

- **Posts**: `@planner update` zet een paar in `About Me/Review/` zodra een geplaatste post gekoppeld is aan het concept van `@content` of `@repurpose`. Bestandsnaam `Post - JJJJ-MM-DD - [slug].md`, met `## Concept (AI)` en `## Definitief (eigen stem)`. Een postpaar is altijd compleet.
- **Mails**: de Funnel Assistant en de Boris Assistant zetten per mailreeks één bestand in `About Me/Review/` (`Mailreeks - ...md`), met per mail `### Concept (AI)` en `### Definitief (eigen stem)`. Een mail is compleet zodra er bij Definitief iets anders staat dan "nog op te halen".

## Wat je leest

1. **De AI Brand Voice Guide.** In `About Me/Blueprints/Origineel/` het bestand met "Brand Voice" in de naam. Niet gevonden: zoek in heel About Me op die naam. Nog steeds niet: stop en zeg dat de guide ontbreekt (de les over de AI Brand Voice Guide uit AI Brand Blueprint).
2. **Nieuwe paren**: alle bestanden direct in `About Me/Review/`. Lees per bestand alleen de complete paren. Een mail die nog op "nog op te halen" staat sla je over.
3. **De geschiedenis**: de bestanden in `About Me/Review/Verwerkt/`. Die lees je om patronen te zien die over langere tijd terugkomen, niet om er opnieuw voorstellen uit te doen.

`About Me/Review/` is nooit een voorbeeld van de stem voor andere skills; dat geldt ook hier. Je leest de paren om verschillen te zien, niet om de concepten als voorbeeld te gebruiken.

## Procedure

1. **Inventaris.** Zeg in één zin hoeveel nieuwe complete paren er zijn (posts en mails apart) en hoeveel in de geschiedenis. Geen nieuwe complete paren: zeg dat er niets te verwerken is en stop.
2. **Verschillen per paar.** Vergelijk per paar het concept met de eigen versie en noteer voor jezelf wat er veranderd is, in categorieën die over paren heen te vergelijken zijn:
   - opening (wat de eerste zin doet, hoe snel er iets gebeurt)
   - lengte en ritme (zinslengte, alinea's, witregels)
   - woorden die eruit gaan of erin komen (steeds hetzelfde woord vervangen, een type woord weghalen)
   - toon (formeler, directer, meer humor, minder uitroeptekens)
   - opbouw (een stap eruit, een voorbeeld erbij, de volgorde anders)
   - afsluiting en call to action (een vraag weg, een andere CTA-vorm)
   - feiten (iets klopte niet of was niet van de eigenaar)
   Verschillen in feiten zijn geen stem. Die neem je nooit op in een voorstel.
3. **Patronen.** Een patroon is een verandering die terugkomt in minstens drie paren, nieuwe en oude samen, waarvan minstens één nieuw. Alleen patronen met een nieuw paar erin worden voorgesteld; zo komt een patroon dat al eerder is besproken niet elke ronde terug. Kijk ook of een patroon alleen bij posts of alleen bij mails voorkomt, of bij één platform; dat hoort dan in het voorstel.
4. **Toetsen aan de guide.** Staat het patroon al in de Brand Voice Guide? Dan is het geen nieuw voorstel, maar een teken dat Claude de guide niet goed toepast: noem het apart, als signaal, zonder de guide aan te passen. Staat het er niet in, of staat er iets dat ermee botst, dan is het een voorstel.
5. **Voorleggen.** Per patroon:
   - wat de eigenaar steeds verandert, in gewone taal
   - in hoeveel paren, met twee korte voorbeelden (een stukje concept tegenover een stukje eigen versie, letterlijk)
   - de voorgestelde aanpassing in de guide: in welke sectie, en de letterlijke tekst die erbij komt of die vervangt wordt
   Geen patronen gevonden: zeg dat eerlijk en noem wat er losse keren veranderde, zonder voorstel.
6. **Na akkoord schrijven.** Werk per goedgekeurd patroon de Brand Voice Guide bij in `About Me/Blueprints/Origineel/`, alleen op de plek die je voorstelde. Wijs je een patroon af of past de eigenaar het aan, volg dan haar versie. Bestaan er afgeleide versies van de guide (bijvoorbeeld in `Blueprints/Coach/` of `Blueprints/Writer/`), zeg dan dat die nog moeten volgen; bijwerken gebeurt volgens de afspraken van About Me Edits, niet in deze skill.
7. **Verplaatsen.** Verplaats alle bestanden die je in deze ronde hebt bekeken en die compleet zijn naar `About Me/Review/Verwerkt/` (maak de map aan als die er niet is), ook de paren waar geen patroon uit kwam: verwerkt betekent "bekeken", niet "er is iets mee gedaan". Een mailreeks met nog mails op "nog op te halen" blijft in `About Me/Review/` staan tot hij compleet is. Een lege `About Me/Review/` betekent: alles is bekeken.
8. **Afsluiten.** Zeg in een paar regels wat er in de guide is veranderd, hoeveel paren naar Verwerkt zijn gegaan, en wat er nog openstaat (mailreeksen die niet compleet zijn).

## Ritme

Eén keer per maand is een goed moment, rond de maandplanning. Of de eigenaar dit voor of na `@planner maand` doet, maakt niet uit. Wie weinig post, kan het per kwartaal doen. Omdat de geschiedenis meetelt, levert ook een klein aantal paren na verloop van tijd patronen op. Liggen er nog geen drie complete paren in totaal, zeg dat dan en dat het vanzelf komt; dat is geen fout.

## Regels

- Alleen voorstellen, schrijven na akkoord. Ook bij "doe maar alles": noem eerst wat je gaat veranderen en wacht op één ja.
- Alleen patronen, nooit een losse correctie in de guide.
- Feiten zijn geen stem.
- In About Me schrijf je alleen in de Brand Voice Guide en verplaats je paren van `Review/` naar `Review/Verwerkt/`. Verder niets.

## Foutafhandeling

- Gedraaid buiten het project About Me Edits: zeg dat deze skill daar hoort te draaien, omdat alleen dat project in About Me schrijft, en stop.
- `About Me/Review/` bestaat niet: er zijn nog geen paren. Zeg dat ze vanzelf komen zodra `@planner update` geplaatste posts koppelt of een assistent mails terughaalt.
- Een paarbestand is onleesbaar of mist een van de twee delen: sla het over, laat het in `Review/` staan en noem het in de afsluiting.

*Versie 08-12-2026: eerste versie.*
*Versie 08-12-2026 (0.2.5): ritme zonder vaste volgorde met `@planner maand`.*
