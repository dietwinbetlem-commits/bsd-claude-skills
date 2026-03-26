---
name: lucidchart
description: >
  Convert written process descriptions into Lucidchart-ready flowcharts. Use this skill whenever
  the user wants to visualize a process, workflow, or procedure — even if they don't explicitly
  say "Lucidchart" or "flowchart". Triggers include phrases like "zet dit proces om naar een diagram",
  "maak een flowchart van", "visualiseer dit proces", "convert this process to a diagram",
  "create a flowchart", "make a flow diagram", or any time the user provides a written procedure
  and wants it drawn out. Also use for ITSM processes (change, incident, problem, request management),
  SIAM governance flows, compliance workflows, onboarding processes, and escalation procedures.
---

# Lucidchart Skill

Converts written process descriptions into Lucidchart diagrams via the Lucid MCP connector,
or as a CSV fallback when MCP is unavailable.

---

## STAP 0 — VERPLICHTE ANALYSE VOOR JE BEGINT

Beantwoord deze vragen VOORDAT je ook maar één shape bouwt:

**1. Is het proces uni- of multi-organisationeel?**
- Proces speelt zich af binnen één org-unit of rol → **geen swimlanes**, gewone flowchart
- Proces overspant meerdere afdelingen, organisaties of providers → **swimlanes verplicht**
- Als de SOP/opdrachtomschrijving dit niet vermeldt: vraag het EERST

**2. Wat is de primaire leesrichting?**
- Altijd: **links naar rechts, boven naar beneden**
- Dit is niet optioneel. Het menselijk brein (westerse oriëntatie) leest zo. Adoptie hangt hiervan af.
- Hoofdflow loopt horizontaal. Swimlanes zijn horizontale rijen. Handoffs zijn korte verticale verbindingen.

**3. Wat is de juiste layout?**
- Enkelvoudig proces (1 org-unit): lineaire flowchart, geen swimlanes
- Multi-org met handoffs: swimlane matrix (zie sectie Swimlane Design Principles)
- Complexe ITSM/SIAM: drie-kolommen matrix (Input | Proces | Output) met swimlane rijen

---

## Swimlane Design Principles

### Doel van swimlanes
Swimlanes illustreren **overdracht van verantwoordelijkheid en demarcatie** tussen actoren.
Ze tonen WIE iets doet, niet WAT er gedaan wordt. Ze zijn geen decoratie.

### Wanneer wel swimlanes
- Multi-organisationeel proces (SIAM: meerdere providers)
- Cross-departementaal binnen één organisatie
- Elk proces waarbij een handoff van verantwoordelijkheid plaatsvindt tussen twee of meer afzonderlijke eenheden

### Wanneer GEEN swimlanes
- Proces volledig binnen één org-unit of rol
- Technische procesbeschrijving zonder rolscheiding
- Eenvoudige lineaire flow met één verantwoordelijke

### Verplichte leesrichting
```
START --> stap --> beslissing --> stap --> stap --> EINDE
(links)                                            (rechts)
```
- Swimlanes zijn **horizontale rijen** (rijen = wie, kolommen = volgorde in tijd)
- `vertical: false` in de JSON spec
- NOOIT een verticale hoofdflow met swimlanes als kolommen

### BSD-standaard matrix voor ITSM/SIAM flows
```
| Input-kolom (~15%)  | Proces-kolom (~70%)                    | Output-kolom (~15%) |
|---------------------|----------------------------------------|---------------------|
| Rol A  | trigger --> | stap --> beslissing --> stap -->       | output A            |
| Rol B  |             |              |              ^         | output B            |
| Rol C  |             | stap --> stap -------------->          | output C            |
```
- **Input-kolom**: triggers, RFC's, aanvragen, input-documenten
- **Proces-kolom**: alle processtappen en beslissingen — hier loopt de flow
- **Output-kolom**: resultaten, rapporten, closed tickets, CMDB-updates

---

## Route Selection: MCP or CSV?

```
IF Lucid MCP tools beschikbaar in sessie  -->  Route A (MCP)
ELSE                                      -->  Route B (CSV)
```

Altijd vermelden welke route gebruikt wordt.

---

## Route A: MCP (Direct naar Lucidchart)

### A1. Bouw de JSON spec

Gebruik `lucid_create_diagram_from_specification` met `use_assisted_layout: false`.
Ga direct naar Lucidchart — geen preview tussenstap.

---

## KRITIEKE GEVALIDEERDE SWIMLANE SPECIFICATIES

Deze waarden zijn bewezen correct via meerdere sessies. Niet afwijken zonder reden.

### Swimlane bounding box
```json
{
  "type": "swimLanes",
  "boundingBox": {"x": 50, "y": 50, "w": 1400, "h": 750},
  "vertical": false,
  "titleBar": {"height": 50, "verticalText": false}
}
```

### KRITIEKE REKENREGEL voor lane hoogtes
- `vertical: false` = horizontale rijen
- `sum(alle lane "width" waarden)` moet EXACT gelijk zijn aan `boundingBox.h`
- De `titleBar height` telt NIET mee in deze som
- 3 lanes van 250px elk: h=750 (correct)
- 5 lanes van 180px elk: h=900 (correct)
- Fout hier = shapes verschijnen buiten de swimlane of pagina is leeg

### Shape y-positionering per lane

Swimlane begint op y=50, titleBar=50px:

| Lanes | Lane hoogte | Lane 1 y-center | Lane 2 y-center | Lane 3 y-center | Lane 4 y-center | Lane 5 y-center |
|-------|-------------|-----------------|-----------------|-----------------|-----------------|-----------------|
| 3     | 250px       | y=180           | y=430           | y=680           | —               | —               |
| 4     | 250px       | y=180           | y=430           | y=680           | y=930           | —               |
| 5     | 180px       | y=150           | y=330           | y=510           | y=690           | y=870           |

- Process shapes (h=50): `y = lane_center - 25`
- Decision diamonds (h=68): `y = lane_center - 9` (visueel gecentreerd t.o.v. process boxes)
- Terminators (h=50): `y = lane_center - 25`

### Minimum x voor shapes
- Shapes moeten starten op **x=200 minimum**
- Lane header is ~120px breed — shapes op x<150 overlappen de header tekst
- Bewezen werkend startpunt: x=200 voor eerste shape per rij

### Header fill kleuren
Lichte kleuren = leesbare zwarte tekst. Donkere kleuren = onleesbaar.

```
GOED:   #BBBBBB  (Klantorganisatie/neutraal)
        #C4B8F2  (Service Integrator / BSD rol)
        #B8B0E0  (CAB / governance rol)
        #AAAAAA  (Providers / externe partijen)
        #D4CBF5  (licht paars, secundaire rol)

FOUT:   #333333, #7B67D4, #A795EB als header fill (te donker voor zwarte tekst)
```

---

## BSD Huisstijl shape vocabulary (bewezen werkend)

```json
START/END (donker):
{"type": "terminator", "style": {"fill": {"type": "color", "color": "#111111"}, "stroke": {"color": "#111111", "width": 2, "style": "solid"}}}

Hoofdstap (BSD paars):
{"type": "process", "style": {"fill": {"type": "color", "color": "#A795EB"}, "stroke": {"color": "#7C6ABF", "width": 1, "style": "solid"}}}

Uitzondering/terugkoppeling (licht paars):
{"type": "process", "style": {"fill": {"type": "color", "color": "#D4CBF5"}, "stroke": {"color": "#7C6ABF", "width": 1, "style": "solid"}}}

Beslissing (licht, paarse rand):
{"type": "decision", "style": {"fill": {"type": "color", "color": "#F5F3FF"}, "stroke": {"color": "#A795EB", "width": 2, "style": "solid"}}}

Succes/akkoord (groen):
{"type": "process", "style": {"fill": {"type": "color", "color": "#E8F5E9"}, "stroke": {"color": "#2E7D32", "width": 1, "style": "solid"}}}

Afwijzing/fout (rood):
{"type": "process", "style": {"fill": {"type": "color", "color": "#FFEBEE"}, "stroke": {"color": "#C62828", "width": 1, "style": "solid"}}}
```

---

## Lijnen — bewezen werkend patroon

**VERPLICHT: altijd expliciete ankerpunten op BEIDE endpoints.**
Zonder ankerpunten kiest Lucidchart zelf een route — die loopt door shapes heen bij cross-lane verbindingen.

### Horizontale verbinding (links → rechts, zelfde lane)
```json
{
  "id": "l1",
  "lineType": "elbow",
  "endpoint1": {"type": "shapeEndpoint", "style": "none",  "shapeId": "s1", "position": {"x": 1,   "y": 0.5}},
  "endpoint2": {"type": "shapeEndpoint", "style": "arrow", "shapeId": "s2", "position": {"x": 0,   "y": 0.5}},
  "stroke": {"color": "#555555", "width": 2, "style": "solid"},
  "text": [{"text": "Ja", "position": 0.5, "side": "top"}]
}
```
- `{x:1, y:0.5}` = rechter middenrand van bronshape
- `{x:0, y:0.5}` = linker middenrand van doelshape

### Verticale verbinding (boven → beneden, naar volgende lane)
```json
"endpoint1": {"type": "shapeEndpoint", "style": "none",  "shapeId": "s4", "position": {"x": 0.5, "y": 1}},
"endpoint2": {"type": "shapeEndpoint", "style": "arrow", "shapeId": "s5", "position": {"x": 0.5, "y": 0}}
```
- `{x:0.5, y:1}` = onderkant midden van bronshape
- `{x:0.5, y:0}` = bovenkant midden van doelshape

### Terugkoppeling (rechts → links, bijv. retry loop)
```json
"endpoint1": {"type": "shapeEndpoint", "style": "none",  "shapeId": "s8", "position": {"x": 0, "y": 0.5}},
"endpoint2": {"type": "shapeEndpoint", "style": "arrow", "shapeId": "s6", "position": {"x": 0, "y": 0.5}}
```

**Overige regels:**
- `endpoint1.style: "none"` (bron), `endpoint2.style: "arrow"` (doel)
- `lineType: "elbow"` voor rechte hoeken (standaard voor process flows)
- Lijnlabels `side` accepteert ALLEEN: `"top"`, `"middle"`, `"bottom"` — NOOIT `"right"` of `"left"`
- Groene lijn (Ja/succes): stroke color `#2E7D32`
- Rode lijn (Nee/fout): stroke color `#C62828`
- Oranje lijn (spoed/uitzondering): stroke color `#E65100`
- Standaard lijn: stroke color `#555555`
- **Één connector per stap** — nooit één lijn door meerdere shapes. Elke shape-naar-shape verbinding is een aparte lijn.

---

## Bekende lijnrouting beperking (API — gedocumenteerd door Lucid)

De Lucidchart Standard Import API heeft geen automatische obstacle-avoidance.
Lijnen kunnen door shapes lopen bij complexe cross-lane topologie.
Dit is een bevestigde beperking, geen bug die opgelost wordt door meer JSON-pogingen.

**Voorkomen:**
- Gebruik ALTIJD expliciete ankerpunten op beide endpoints (zie sectie Lijnen)
- Houd shapes ruim uit elkaar (min. 80-100px tussen shapes)
- Ontwerp zodat verbindingen naar direct aangrenzende shapes gaan
- Outputs direct naast de bronshape plaatsen — nooit ver rechts met shapes tussenin
- `use_assisted_layout: false` — NOOIT op `true` zetten bij swimlane flows (haalt shapes uit lanes)

**Na aanmaken:**
Fijnafstelling van lijnrouting is altijd handmatig in Lucidchart:
selecteer een lijn en sleep ankerpunten naar de gewenste positie op de shape-rand.
Er bestaat geen menu-optie of API-call die dit automatisch oplost.
Verzin geen niet-bestaande menu-opties ("Reroute Lines" bestaat niet).

---

## Output shapes — plaatsingsregel (KRITIEK)

Outputs (resultaten, rapporten, closed tickets) worden ALTIJD geplaatst:
- **Direct rechts** van de shape die ze voedt — op dezelfde Y-hoogte
- **Nooit gestapeld** in een aparte output-kolom op andere Y-hoogtes dan de bronshape
- **Elk output apart** op eigen Y-hoogte, direct naast zijn bron

**GOED:**
```
[Sluiten & documenteren] ---> [Opgelost incident]     (zelfde Y)
                          ---> [Incident rapport]      (iets lager, maar direct naast)
                          ---> [Problem record]        (iets lager, maar direct naast)
```

**FOUT:**
```
[Sluiten & documenteren]                    [Opgelost incident]   <- output ver rechts
       |                                    [Incident rapport]    <- op andere Y
       +--> [vervolgstap] --> [nog een stap] [Problem record]     <- lijn springt erover heen
```

De regel: **een output mag nooit bereikt worden door een lijn die over latere processtappen heen springt.**
Verbindingen lopen altijd naar de direct aangrenzende shape rechts of direct eronder. Nooit over shapes heen.

---

## Verboden in shape tekst

- **GEEN emoji** — renderen als zwarte blokken in Lucidchart
- Gebruik `\n` voor regeleinden binnen shape tekst

---

### A2. Na aanmaken — verplichte output

1. Exporteer direct een PNG via `lucid_export_image` om te verifiëren dat het resultaat klopt
2. Geef beide links terug:
   - **Edit link**: `https://lucid.app/lucidchart/[UUID]/edit`
   - **View link**: `https://lucid.app/lucidchart/[UUID]/view`

### A3. Foutafhandeling

- "No approval received" fout: retry met identieke JSON, lost zichzelf op
- Lege pagina na aanmaken: controleer of `boundingBox.h` exact gelijk is aan som van lane widths
- Shapes buiten swimlane: controleer y-coördinaten tegen de tabel hierboven
- Shapes overlappen header: verhoog x naar minimaal 200

---

## Route B: CSV (Fallback)

Gebruik wanneer MCP niet beschikbaar is.

### CSV format — exacte kolomvolgorde (Lucidchart is strikt)
```
Id,Name,Shape Library,Page ID,Contained By,Line Source,Line Destination,Source Arrow,Destination Arrow,Status,Comment
```

Shape rijen:
```
1,Start,Flowchart,1,,,,,,,
2,Dien RFC in,Flowchart,1,,,,,,,
```

Connector rijen:
```
,,,1,,1,2,none,arrow,,
,,,1,,2,3,none,arrow,,Ja
,,,1,,3,4,none,arrow,,Nee
```

Swimlane rijen:
```
100,Change Proces,Swimlane Pool,1,,,,,,,
101,Aanvrager,Swimlane Lane,1,100,,,,,,
102,Change Office,Swimlane Lane,1,100,,,,,,
```

### Quality checks
- [ ] Elke shape heeft een uniek numeriek ID
- [ ] Elke connector heeft zowel Line Source als Line Destination
- [ ] Beslissingen hebben minimaal 2 uitgaande connectoren met Ja/Nee labels
- [ ] Flow begint en eindigt met een Terminator
- [ ] Geen orphaned shapes
- [ ] CSV headers exact correct

Sla op als `/mnt/user-data/outputs/[procesnaam]-lucidchart.csv`, dan `present_files`.

---

## Analyse stap — shape lijst voor aanvang

Bouw altijd eerst een mentale shape-lijst voordat je JSON schrijft:

```
ID  | Type        | Label                | Lane/Rij        | Van  | Naar
----|-------------|----------------------|-----------------|------|------
1   | Terminator  | Start                | Aanvrager        |      | 2
2   | Process     | Dien RFC in          | Aanvrager        | 1    | 3
3   | Decision    | RFC volledig?        | Change Office    | 2    | 4,5
4   | Process     | Aanvulling vragen    | Change Office    | 3(N) | 2
5   | Process     | Bepaal change type   | Change Office    | 3(J) | 6
```

---

## SOP/WOW analogie — verplicht principe

Wanneer een flow gemaakt wordt bij een bestaande SOP of WOW:
- Elk genummerd processtap in de SOP (bijv. 1.1, 2.3) moet een corresponderende shape hebben
- Elk beslispunt (bijv. B1, B2) moet een corresponderende decision diamond hebben
- Nummering moet in beide documenten overeenkomen
- Lucidchart edit/view URL moet opgenomen worden in de SOP infotabel en footer
- SOP documentnummer moet in de Lucidchart diagramtitel staan

---

## ITSM-specifieke patronen (BSD Advies context)

**Change Enablement (ITIL 4) / Change Management (ITIL v3):**
- Swimlanes: Aanvrager | Change Office | CAB | Implementatieteam | Verificatie
- Beslissingen: RFC volledig? | Change type (Standaard/Normaal/Spoed)? | CAB goedkeuring? | Implementatie succesvol?
- Input: RFC, Projectaanvraag | Output: Closure, Change Report, Updated CMDB

**Incident Management:**
- Swimlanes: Gebruiker/Klant | Service Desk | 2nd Line | 3rd Line/Leverancier
- Beslissingen: Oplosbaar L1? | Prioriteit (P1/P2/P3)? | Incident opgelost?

**Problem Management:**
- Swimlanes: Service Desk | Problem Manager | Technisch Expert | Change Management
- Beslissingen: Workaround mogelijk? | Root cause gevonden? | Change vereist?

**Request Fulfillment:**
- Swimlanes: Aanvrager | Service Desk | Approver | Fulfillment team
- Beslissingen: Goedkeuring vereist? | Goedgekeurd? | Geleverd succesvol?

**SIAM (multi-provider) — altijd swimlanes:**
- Swimlanes: Klantorganisatie | Service Integrator (BSD) | Provider(s)
- Bewezen werkende header fills: #BBBBBB (Klant), #C4B8F2 (SI/BSD), #AAAAAA (Provider)

---

## Omgaan met ambigue input

- Vraag ALTIJD eerst: uni- of multi-organisationeel?
- Maak daarna redelijke aannames, annoteer ze, bouw dan
- Stel maximaal 1 validatievraag voordat je bouwt
- Houd labels in het Nederlands tenzij anders gevraagd
- Herbouw liever dan patchen — als een flow fundamenteel fout is, start opnieuw
