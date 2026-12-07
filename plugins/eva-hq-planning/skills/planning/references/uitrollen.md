# Uitrollen: van sjabloon naar echte taak

Hoort bij stap 2 van `@planning week`. Sjablonen staan in Taken met Soort Terugkerend of Draaiboekstap (ingericht in de les "Wat terugkomt"). Ze zijn zelf nooit een taak die gedaan wordt: ze beschrijven wanneer er een taak moet ontstaan. Deze stap maakt die taken aan voor de gekozen week, en voor draaiboeken over de horizon uit planning.md sectie 3.

## Wat een uitgerolde taak meekrijgt

- Naam: de Naam van het sjabloon (bij een draaiboekstap: de stapnaam plus de titel van het agenda-item, bijvoorbeeld "Bevestiging sturen · Intake Marieke")
- Soort: Los
- Do-datum: de berekende datum (zie hieronder)
- Status: Gepland. De datum volgt uit een regel die de klant zelf heeft vastgelegd, dus hier is geen akkoord voor nodig; in stap 4 kan de taak na akkoord nog binnen de week schuiven
- Duur, Energie: overnemen van het sjabloon
- Deadline: bij een draaiboekstap vooraf de datum van het agenda-item; bij een terugkerende taak geen; een Check-taak krijgt nooit een Deadline
- Sjabloon: relatie naar het sjabloon
- Agenda-item: de link van het agenda-item (alleen draaiboekstappen)
- Naam begint met "Check:" als Loopt automatisch aan staat. Zo'n Check-taak hoeft alleen gezien te worden: de dagstart en de weekreview zetten hem na akkoord op Klaar zodra zijn dag voorbij is, zodat hij nooit als blijver of als niet gedaan terugkomt

## Terugkerende taken

Lees de weergave "Terugkerend en draaiboeken" en pak de sjablonen met Soort Terugkerend. Per sjabloon bepaal je of hij in de gekozen week valt:

Het veld Eerste keer is de datum waarop de taak de eerstvolgende keer valt (ingevuld in de les "Wat terugkomt"). Die datum is het startpunt van het ritme. Een leeg Interval is 1.

| Eenheid | Valt in de week als |
|---|---|
| Dag | elke werkdag van de week, of alleen de aangevinkte Dagen; bij Interval 2 of meer: om de zoveel werkdagen, gerekend vanaf Eerste keer |
| Week | de week ligt een veelvoud van Interval weken na de week van Eerste keer; op de aangevinkte Dagen, anders op de weekdag van Eerste keer, anders op de eerste werkdag |
| Maand | de maand ligt een veelvoud van Interval maanden na de maand van Eerste keer, en de dag van de maand van Eerste keer valt in deze week (Interval 3 = elk kwartaal) |
| Laatste werkdag van de maand | de maand ligt een veelvoud van Interval maanden na de maand van Eerste keer, en de laatste werkdag van die maand valt in deze week |
| Jaar | dag en maand van Eerste keer vallen in deze week, in een jaar dat een veelvoud van Interval jaren na het jaar van Eerste keer ligt |

- Ligt Eerste keer na de gekozen week, rol dan nog niets uit.
- Bestaat de dag van de maand niet (de 31e in een maand van 30 dagen), neem dan de laatste dag van die maand.
- Valt de datum in het weekend of op een dag die in de weekindelingsagenda helemaal Niet werken is, neem dan de werkdag ervoor.
- Is Eerste keer leeg, gebruik dan de Do-datum van de laatst uitgerolde taak van dit sjabloon als startpunt. Is die er ook niet: Dag, Week en Laatste werkdag van de maand met Interval 1 rekenen vanaf deze week, Maand met Interval 1 valt op de eerste werkdag van de maand, en de rest (Maand of Laatste werkdag met een Interval groter dan 1, en Jaar) rol je niet uit. Noem zo'n sjabloon in het overzicht met de vraag wanneer hij de eerstvolgende keer valt, en vul na akkoord Eerste keer in het sjabloon in; dan hoef je het nooit opnieuw te vragen.

"Laatst uitgerolde taak" vind je via de relatie Sjabloon: zoek de taken die naar dit sjabloon wijzen en pak de hoogste Do-datum. Staat er al een taak met deze relatie en een Do-datum in de gekozen week, dan is het sjabloon al uitgerold: overslaan en niet melden, behalve in het telwerk aan het eind ("4 terugkerende taken, waarvan 1 stond er al").

Kun je uit Interval, Eenheid, Dagen en Eerste keer niet afleiden wanneer het sjabloon valt (velden tegenstrijdig, of Eenheid leeg), rol hem dan niet uit en noem hem in het overzicht met de vraag wat de bedoeling is. Gokken levert een taak op die niemand herkent.

## Draaiboeken

Pak de sjablonen met Soort Draaiboekstap en groepeer ze op het veld Draaiboek: de naam van het draaiboek (bijvoorbeeld "Klantafspraak", "Workshop"). Hoe je de afspraken van een draaiboek herkent, staat in planning.md sectie 7: per draaiboek de herkenwoorden en eventueel de agenda, bijvoorbeeld "Klantafspraak · herken aan: intake, kennismaking, strategiesessie · agenda: Werk". Lees de werk-agenda's (plannen: ja) over de horizon uit sectie 3, week voor week. Een agenda-item hoort bij een draaiboek als een van de herkenwoorden in de titel staat (hoofdletters tellen niet) en, als de regel een agenda noemt, het item in die agenda staat. Past een item bij twee draaiboeken, rol voor dat item dan niets uit en vraag welk draaiboek het is. Ontbreekt sectie 7 of staat het draaiboek er niet in, gebruik dan de naam uit het veld Draaiboek als herkenwoord.

Per herkend agenda-item en per stap:

- Offset lezen zoals de klant hem schreef: "1 dag vooraf", "2 weken achteraf", "1 uur vooraf". Vooraf telt terug vanaf de datum van het item, achteraf telt vooruit. Een offset in uren valt op de dag van het item zelf.
- Valt de berekende Do-datum op een dag met soort Niet werken (volgens de weekindelingsagenda) of in het weekend, schuif dan naar de dichtstbijzijnde werkdag ervoor (bij vooraf) of erna (bij achteraf).
- Bestaat er al een taak met relatie Sjabloon naar deze stap én Agenda-item naar dit item, dan is hij al uitgerold: overslaan.
- Items die al voorbij zijn op het moment van uitrollen: alleen stappen achteraf die nog in de toekomst of in de gekozen week vallen.

Draaiboekstappen worden uitgerold over de hele horizon, niet alleen voor de gekozen week, zodat een stap "2 weken vooraf" niet pas opduikt als het te laat is. In stap 4 van de weekplanning komen alleen de stappen met een Do-datum in de gekozen week aan bod.

Herken je in de agenda een item dat op een draaiboek lijkt maar niet matcht (zelfde soort afspraak, ander woord in de titel), noem het één keer in het overzicht met de vraag of het draaiboek erbij hoort. Leg dat niet zelf vast; de herkenwoorden zijn van de klant. Zegt de klant ja, stel dan voor het woord aan de regel van dat draaiboek in sectie 7 toe te voegen en schrijf het na akkoord weg.

## Overzicht aan het eind van stap 2

Eén kort blok:
- Terugkerend: n taken uitgerold voor week X (en hoeveel er al stonden)
- Draaiboeken: per draaiboek het aantal herkende agenda-items en het aantal stappen dat is aangemaakt, met de verste datum
- Checks: n (stappen met Loopt automatisch)
- Vragen: sjablonen die je niet kon plaatsen, agenda-items die misschien bij een draaiboek horen

Met de klant erbij wacht je hier niet apart op akkoord: uitrollen is het uitvoeren van afspraken die de klant in de les "Wat terugkomt" al heeft bevestigd. De vragen neem je mee naar het voorstel van stap 4.
