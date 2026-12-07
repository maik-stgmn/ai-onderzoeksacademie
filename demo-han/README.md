# Campus 2030 — HAN-demoles

Een zelfstandige variant van de AI Onderzoeksacademie voor een demonstratie aan het CvB en de medezeggenschapsraad. De bestaande leerroute blijft ongewijzigd.

## Openen

Open `demo-han/index.html` in een moderne browser, of serveer de repository met een statische webserver. Er zijn geen dependencies, buildstap, accounts of API-sleutels nodig. Na publicatie van deze map op de bestaande GitHub Pages-site is het pad `/ai-onderzoeksacademie/demo-han/`. Een branch of pull request maakt dit Pages-pad niet automatisch beschikbaar.

## Les van 60 minuten

| Minuten | Onderdeel | Resultaat |
| --- | --- | --- |
| 0–8 | Fraai AI-advies en klassikale discussie | Eerste oordeel en bewijsbehoefte |
| 8–16 | Theorie en controle | Aannames, bronnen, haalbaarheid, effectiviteit en AI-toetsing |
| 16–21 | Eerst eigen ideeën, dan groepskeuze | Eigen projectvraag en rollen |
| 21–38 | Project, AI-kritiek en budgetwijziging | Gecontroleerde en bijgestelde keuze |
| 38–46 | Advieskaart en peerfeedback | Downloadbaar groepsadvies |
| 46–55 | Individuele toets zonder AI | Downloadbare individuele antwoorden |
| 55–60 | Onderwijsgesprek | Voorstel voor een pilot |

De complete begeleidershandleiding, bronkaarten, rubric en antwoordindicaties staan in de pagina. Bij drie of vier deelnemers per groep: één gedeeld apparaat voor het project, eigen apparaten of papier voor de individuele toets. Kies vooraf een inleverroute via de eigen onderwijsomgeving. De website verzendt geen inzendingen.

## AI en spel

Een toegestane externe AI-tool is optioneel. De pagina genereert een kopieerbare prompt met het eigen voorstel en de fictieve bronkaarten. Er is geen ingebouwde chatbot. De expliciet gelabelde vaste oefenreactie biedt een alternatief zonder AI-toegang. Die reactie bevat bruikbare vragen én een onvoldoende afgewogen suggestie die deelnemers moeten controleren.

Spelmechanismen: een missie met budget en termijn, een eigen projectkeuze, een gebeurteniskaart en drie inhoudelijke zelfcontroles. Geen automatische kwaliteitsbeoordeling of ranglijst op beloofde besparing. Eigen projectideeën zijn welkom; deelnemers markeren onbekende kosten of effecten en formuleren hoe ze die gaan onderzoeken. De rekenbank toetst alleen ingevulde getallen aan casusvoorwaarden.

## Onderbouwing en grenzen

Het ontwerp gebruikt de gelezen War Room-samenvattingen als projectcontext: human in the lead, begeleid projectonderwijs, eigen kennis, AI als ondersteuning en individueel aantoonbare beheersing. De oorspronkelijke documenten en wetenschappelijke bronnen zijn voor deze bouw niet integraal gecontroleerd. De variant claimt geen bewezen leerwinst. De rubric en pilotnorm zijn ontwerpvoorstellen, geen formeel HAN-beoordelingsbeleid.

Alle campusdata en bronkaarten zijn fictief. Het thema is elektriciteitsbesparing; er wordt geen volledige levenscyclusanalyse of CO₂-claim berekend. 34.000 / 200.000 = 17%; bij de individuele nieuwe situatie is 34.000 / 250.000 = 13,6% en het doel 37.500 kWh per jaar. Verwachte jaarbesparing blijft een raming.

## Gegevens en toegankelijkheid

- Geen netwerkverzoeken, externe scripts, tracking of AI-API's vanuit de demopagina.
- Browseropslag onder `han-campus2030-demo-v1`, gescheiden van de bestaande academie. Bij opslagproblemen verschijnt een exportadvies.
- Groepsadvies, individuele antwoorden en terugblik hebben afzonderlijke tekstexports. Printen gebruikt alleen het geselecteerde rapport. Export is geen inzending.
- Gebruik groepsnamen en deelnemerscodes; persoonsgegevens zijn niet nodig. Op een gedeeld apparaat kunnen latere gebruikers de lokale antwoorden zien. Wis demo-antwoorden na export.
- Semantische labels, toetsenbordnavigatie, zichtbare focus, skiplink, verminderde animatie, responsieve tabellen en een pauzeerbare timer. De docent bepaalt tempo en toegankelijke toetsvoorzieningen.
- De pagina kan AI-gebruik niet blokkeren, identiteit niet verifiëren en geen fraude vaststellen. Beoordeling en toezicht blijven bij de docent. Antwoordindicaties zijn beschikbaar als begeleidersmateriaal; deze site is geen beveiligde examenomgeving.

## Controleren

`node tests/campus2030.test.cjs` voert dependencyvrije gedragscontroles uit op de daadwerkelijke inline-appcode met een minimale DOM-testomgeving. De controles omvatten rekenregels, budgetwijziging, opslagherstel, timer, routefallback, quizfeedback, rapportisolatie en tekstveilige uitvoer. Dit is geen vervanging van een echte browsercontrole.

Handmatig: doorloop de fasen; voer een advies in; open de kaart; herlaad; controleer behoud van invoer; download beide rapporttypen; print een rapport; controleer mobiel en toetsenbord. Probeer ook geblokkeerde browseropslag en de handmatige promptkopie.
