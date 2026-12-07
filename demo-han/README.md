# Leren mét AI — HAN-demoles

Een les van 60 minuten voor CvB en medezeggenschapsraad, met behoud van de bestaande visuele vormgeving. Leidend: **Beleidsvoorstel AI in het hbo – advies aan OCW, versie 3.5, 7 december 2026** (studenten minor Circulaire Economie, HAN). Versie 3.2 is niet leidend. Het aangeleverde document is niet als bestand naar deze openbare repository gekopieerd.

## Gebruik

Open `demo-han/index.html` in een moderne browser, of gebruik een statische server. Geen dependencies, buildstap, account of API-sleutel nodig. De bestaande academie blijft onaangeraakt. De variant is bereikbaar onder `/ai-onderzoeksacademie/demo-han/` zodra de branch is samengevoegd en de GitHub Pages-build klaar is; een PR publiceert niet automatisch.

Werk in groepen van 3–4. Nodig: één groepsapparaat, een projectiescherm en individuele apparaten of papier voor de individuele opdracht. Regel vooraf een inleverroute. Een externe instellingsgoedgekeurde AI-tool mag in de bouwfase worden gebruikt; zonder tool is een expliciet gemarkeerde vaste bouwsuggestie beschikbaar.

## Les en beleidsbasis

| Tijd | Ervaring | Aanbeveling versie 3.5 |
| --- | --- | --- |
| 0–8 | Fraai, inhoudelijk voorzichtig AI-duurzaamheidsadvies; discussie over het diploma | §3.1, §3.6, §3.8: beroepshandelen en afzonderlijke product-/bekwaamheidslijn |
| 8–16 | Basis in eigen tempo, antwoordafhankelijke feedback, hint en uitleg aan buur | §3.2–3.3, §3.5: kennis als fundament, begripsvorming en tutor met vangrails |
| 16–21 | Ieder bedenkt een project; groep kiest beroepshandeling en werkveldvaardigheid | §3.1, §3.6: drie vaardigheidslagen, eigen projecten |
| 21–38 | Briefing zonder AI, AI gericht laten ontwerpen, speelbaar prototype bouwen | §3.4, §3.6–3.7, Bijlage B: spel, regie, ontwikkelen en docentcoach |
| 38–46 | Andere groep speelt, makers observeren, product verbeteren | §3.5–3.8, Bijlage B: samenwerking, red team en productvalidatie |
| 46–55 | Zelf een gewijzigde instructie uitvoeren; keuzes en beoordeling verantwoorden | §3.8–3.9, §4.2–4.3: wijzigingsverzoek, gelijke toegang, oefenroutes en AI-controlelaag |
| 55–60 | Pilotbesluit met middelen en evaluatiemoment | §4.2–4.6, hoofdstuk 5: toegang, docenttijd en evalueren vóór opschalen |

Het eindproduct is een **speelbare beroepsgerichte beslissimulatie**, met twee handelingen, een hint en inhoudelijke feedback. Het gaat verder dan een adviesrapport. De bouwer gebruikt de eigen groepsinhoud; het groepsdossier bevat ook briefing, AI-verantwoording, gebruikstest en verbetering. De simulatie is als zelfstandig HTML-bestand te downloaden en zonder account of netwerk te spelen.

De individuele vragen passen aanbevelingen toe op het eigen prototype. Ze vragen om een aangepaste instructie bij beperkte AI-toegang, een concrete oefenstap, regie over AI, bewijs en aannames, de twee beoordelingslijnen en de voorgestelde AI-controlelaag. Geen toets op auteursnamen of reproductie van beleidszinnen.

## Twee beoordelingslijnen

- **Productniveau:** oefent de activiteit de beroepshandeling; klopt de feedback; is het product getest en verbeterd?
- **Eigen beheersing:** kan ieder zelf aanpassen, keuzes uitleggen, aannames herkennen en toetsing verantwoorden?

Een uitstekend product compenseert geen onvoldoende eigen beheersing. Er is geen automatisch compensatiegemiddelde, AI-cijfer of formele slaagbeslissing. De docent combineert product, procesobservaties en individuele uitwerking. Dit uur biedt formatieve aanwijzingen, geen volledig programmatisch toetsprogramma. De handleiding bevat antwoordindicaties.

## Bron en afbakening

De relevante aanbevelingen in hoofdstukken 3–6 en Bijlage B van versie 3.5 zijn gelezen. De oorspronkelijke wetenschappelijke studies zijn voor deze bouw niet opnieuw geverifieerd. De demo parafraseert aanbevelingen als beleidsvoorstellen en herhaalt geen onderzoekspercentages, juridische deadlines of gegarandeerde leerwinsten als vastgestelde feiten. De opbouw, casus en bouwer zijn eigen ontwerpkeuzes voor een pilot.

Versie 3.5 legt extra nadruk op concrete beroepshandelingen en werkveldvaardigheden, actuele AI voor alle studenten, flexibele oefenroutes en zelfstandig aantoonbare beheersing. Die punten zijn verwerkt. Een openbare statische site realiseert geen beveiligde AI-omgeving, publieke modelvoorziening, leermomenten op individueel gekozen toetsdata of gevalideerde AI-controlelaag. De hints en feedback gebruiken vaste regels. Vraag 4 behandelt de controlelaag als voorgesteld systeem, niet als bestaande functionaliteit.

## Gegevens en toegankelijkheid

Geen externe scripts, tracking, AI-API's of netwerkverzoeken vanuit de pagina. Invoer staat uitsluitend in browseropslag onder `han-leren-met-ai-policy35-v1`. Oude demo-antwoorden en de bestaande academie blijven gescheiden. Geef geen persoonsgegevens op; gebruik groepsnamen en deelnemerscodes. Op een gedeeld apparaat kunnen volgende gebruikers de antwoorden zien. Exporteer en wis waar nodig.

Afzonderlijke tekstexports voor groepsdossier, individuele uitwerking en pilotbesluit. De HTML-export bevat alleen de speelkaart, niet de individuele antwoorden. Afdrukken gebruikt alleen het geselecteerde rapport. Downloaden is geen centrale inzending en er is geen live groepssynchronisatie.

Semantische labels, zichtbare focus, skiplink, vrije navigatie, pauzeerbare timer, responsieve tabellen en verminderde animatie zijn behouden. Bied papier en extra oefening waar nodig. De site kan AI-gebruik niet blokkeren, identiteit niet controleren of een examen afschermen.

## Controle

`node --test tests/campus2030.test.cjs`

Dependencyvrije gedragstests op de daadwerkelijke inline-appcode met een minimale DOM-testomgeving: 60 minuten, routefallback, oorspronkelijke CSS, inhoudsvereisten voor het prototype, eerst redeneren dan feedback, opslagherstel en scheiding van versies, tekstveilige weergave en HTML-export, gescheiden rapporten, geblokkeerde opslag, timer, beleidsgebonden prompt en compilatie van het geëxporteerde spel.

De tests zijn geen echte browsercontrole. Handmatig nog controleren: volledige lesdoorloop, mobiel, toetsenbord, download/print en de zelfstandige HTML-kaart met echte deelnemers. Meet in een pilot bruikbaarheid en leerwinst afzonderlijk.
