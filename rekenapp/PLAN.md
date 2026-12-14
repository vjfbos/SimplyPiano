# Rekenbij: plan (stap 1, ter goedkeuring)

Een rekenoefen-app voor Jolie (10 jaar, groep 7) op de iPad. Werktitel: **Rekenbij**. "Bij" is
tegelijk het bijtje en "erbij", en het past bij de huisstijl.

Dit document bevat:
- (a) de curriculumkaart: bouwstenen, volgorde en voorkennis
- (b) de sessiestructuur en spelvormen, met Jolies bijenspel
- (c) de stijlgids met moodboard en twee voorbeeldthema's
- (d) een korte technische opzet en de bouwvolgorde

Alle sommen worden met code gegenereerd. Er wordt niets van Junior Einstein of andere methodes
overgenomen. De inhoud volgt de SLO-kerndoelen en de gangbare leerlijn voor groep 7.

---

## (a) Curriculumkaart

### Hoe een bouwsteen werkt

Elke bouwsteen doorloopt vier fasen:

| Fase | Wat Jolie doet | Wanneer klaar |
|---|---|---|
| 1. **Begrijpen** | Korte interactieve uitleg in drie lagen: **concreet** (donuts, bijtjes, geld), **schematisch** (getallenlijn, rechthoek, strook, verhoudingstabel) en **abstract** (de kale som) | Uitleg doorlopen en 3 controlevragen goed |
| 2. **Begeleid oefenen** | Sommen met het model zichtbaar en een hint op verzoek. Bij kolomrekenen wijst de app per stap aan waar je bent | 8 van de 10 goed |
| 3. **Zelfstandig oefenen** | Kale sommen en verhaalsommen in wisselende spelvormen. De moeilijkheid past zich aan | **≥ 85 % goed** over de laatste 20 opgaven, verspreid over **minstens 2 sessies op verschillende dagen** |
| 4. **Onderhoud** | De bouwsteen is beheerst (sticker!) en komt terug in warming-up en mix volgens spaced repetition (na 1, 3, 7, 14 en 30 dagen) | Zakt de score in het onderhoud onder 70 %, dan gaat de bouwsteen terug naar fase 3 |

Bij **automatiseringsbouwstenen** (tafels, deeltafels) telt ook de snelheid: een antwoord binnen ±4 seconden
telt als "vlot". Beheerst betekent ≥ 85 % goed **en** het grootste deel vlot. Snelheid weegt nooit mee in
beloningen, alleen in de beslissing of een tafel al geautomatiseerd is.

**Adaptief binnen een bouwsteen:** elke generator heeft 5 niveaus. Na 3 goede antwoorden op rij gaat het
niveau een stap omhoog, na 2 fouten binnen 5 opgaven een stap omlaag. Ook sommen die eerder fout gingen komen
terug: "nog even" na 3 opgaven en later in de sessie nog een keer.

### Alle bouwstenen

Code, naam, voorkennis. Een ★ betekent dat de bouwsteen in de MVP zit.

**O: Optellen en aftrekken (fundament)**
| Code | Bouwsteen | Voorkennis |
|---|---|---|
| O1 | Hoofdrekenen + en − tot 1000 (splitsen, rijgen, compenseren) | instaptoets |
| O2 | Kolomsgewijs optellen en aftrekken (tot 1.000.000, met lenen) | O1, G1 |

**T: Tafels**
| Code | Bouwsteen | Voorkennis |
|---|---|---|
| T1 ★ | Tafels van 1, 2, 5 en 10 (groepjes en rijen) | instaptoets |
| T2 ★ | Tafels van 3 en 4 (via 2× en dubbelen) | T1 |
| T3 ★ | Tafels van 6, 7, 8 en 9 (strategieën: 5× + 1×, 10× − 1×, dubbelen) | T2 |
| T4 ★ | Alle tafels door elkaar, geautomatiseerd | T3 |
| T5 | Deeltafels (omgekeerde keersom: 56 : 8) | T4 |

**V: Vermenigvuldigen**
| Code | Bouwsteen | Voorkennis |
|---|---|---|
| V1 | ×10, ×100, ×1000 en rekenen met nullen (30 × 40) | T4, G1 |
| V2 | 2-cijferig × 1-cijferig (splitsen: 7 × 48 = 7 × 40 + 7 × 8) | V1 |
| V3 | 2-cijferig × 2-cijferig (rechthoekmodel) | V2 |
| V4 | Kolomsgewijs vermenigvuldigen (3 × 1-cijferig, daarna × 2-cijferig) | V3, O2 |

**D: Delen**
| Code | Bouwsteen | Voorkennis |
|---|---|---|
| D1 | Delen met rest (37 : 5 = 7 rest 2) | T5 |
| D2 | :10, :100 en delen met nullen (2400 : 6) | T5, V1 |
| D3 | Groter getal : 1-cijferig (splitsen en "happen") | D1, D2 |
| D4 | Staartdeling (happen, ook met een 2-cijferige deler) | D3, V2 |
| D5 | De rest betekenis geven in verhaalsommen (naar boven of naar beneden afronden) | D3 |

**G: Getallen en schatten**
| Code | Bouwsteen | Voorkennis |
|---|---|---|
| G1 | Getallen tot 1.000.000: lezen, schrijven en plaatswaarde | instaptoets |
| G2 | Getallenlijn: plaatsen, ordenen en vergelijken | G1 |
| G3 | Afronden op 10, 100, 1000 en 10.000 | G2 |
| G4 | Schatten van uitkomsten ("ongeveer") | G3, V1 |

**B: Breuken**
| Code | Bouwsteen | Voorkennis |
|---|---|---|
| B1 | Breukbegrip: deel van een geheel, teller en noemer (donutmodel) | T1 |
| B2 | Breuken op de getallenlijn, vergelijken, gemengde getallen | B1 |
| B3 | Gelijkwaardige breuken (2/4 = 1/2) | B2, T4 |
| B4 | Vereenvoudigen | B3, T5 |
| B5 | Gelijknamig maken | B3 |
| B6 | Gelijknamige breuken optellen en aftrekken | B2 |
| B7 | Ongelijknamige breuken optellen en aftrekken | B5, B6 |
| B8 | Breuk van een hoeveelheid (3/4 van 24) | B1, T5 |

**K: Kommagetallen**
| Code | Bouwsteen | Voorkennis |
|---|---|---|
| K1 | Tienden en honderdsten: plaatswaarde (geld, meter) | G1, B1 |
| K2 | Kommagetallen vergelijken, ordenen en op de getallenlijn | K1 |
| K3 | Kommagetallen optellen en aftrekken | K2, O1 |
| K4 | Kommagetallen ×10, ×100, :10, :100 | K1, V1 |
| K5 | Kommagetal × heel getal (0,4 × 6) | K4, T4 |
| K6 | Breuk ↔ kommagetal (1/2, 1/4, 3/4, 1/5, 1/10) | K1, B3 |

**P: Procenten**
| Code | Bouwsteen | Voorkennis |
|---|---|---|
| P1 | Procentbegrip met het honderdveld (100 %, 50 %, 25 %, 10 %) | B1, K1 |
| P2 | Procent ↔ breuk ↔ kommagetal | P1, K6 |
| P3 | Percentage van een hoeveelheid (10 % → 30 %, 25 %, 75 %) | P2, B8 |
| P4 | Korting en prijzen in verhaalsommen | P3, TG4 |

**R: Verhoudingen**
| Code | Bouwsteen | Voorkennis |
|---|---|---|
| R1 | Verhoudingstabel: verdubbelen, halveren, ×10 | T4 |
| R2 | Verhoudingstabel als rekenhulp (recepten, prijzen, snelheid) | R1, D3 |
| R3 | Schaal en kaart (1 : 100 / 1 cm is 5 km) | R2, M1 |

**M: Meten en omrekenen**
| Code | Bouwsteen | Voorkennis |
|---|---|---|
| M1 | Lengte: km, hm, dam, m, dm, cm, mm (het metriek trapje) | V1, K1 |
| M2 | Gewicht: ton, kg, hg, dag, g (en mg) | M1 |
| M3 | Inhoud: l, dl, cl, ml en 1 dm³ = 1 l | M1 |
| M4 | Omtrek en oppervlakte van een rechthoek (cm², m²) | M1, V2 |

**TG: Tijd en geld**
| Code | Bouwsteen | Voorkennis |
|---|---|---|
| TG1 | Klokkijken: analoog en digitaal, 24-uursnotatie | instaptoets |
| TG2 | Tijdsduur berekenen (van 9:45 tot 11:20) | TG1, O1 |
| TG3 | Tijdseenheden omrekenen (uur, minuut, seconde, dag, week, jaar) | TG1, T4 |
| TG4 | Geld: rekenen met euro's en centen, wisselgeld, afronden op 5 cent | K3 |

**VS: Verhaalsommen**
Verhaalsommen zijn geen aparte bouwsteen. **Elke generator heeft contextvarianten** (bakkerij, imkerij,
schoolreis, sport, winkel). Die komen in fase 3 vanzelf mee. Daarnaast is er één eindbouwsteen:

| Code | Bouwsteen | Voorkennis |
|---|---|---|
| VS1 | Meerstappige verhaalsommen (plan maken: wat weet ik, wat vraag ik, welke som) | V2, D3, B8, K3 |

### Voorkennisgraaf

```mermaid
graph LR
  start((instaptoets)) --> T1 --> T2 --> T3 --> T4 --> T5
  start --> G1 --> G2 --> G3 --> G4
  start --> O1 --> O2
  G1 --> O2
  start --> TG1 --> TG2
  TG1 --> TG3
  T4 --> V1 --> V2 --> V3 --> V4
  G1 --> V1
  O2 --> V4
  T4 --> TG3
  T5 --> D1 --> D3 --> D4
  T5 --> D2 --> D3
  V1 --> D2
  V2 --> D4
  D3 --> D5
  V1 --> G4
  T1 --> B1 --> B2 --> B3 --> B4
  T4 --> B3
  T5 --> B4
  B3 --> B5 --> B7
  B2 --> B6 --> B7
  B1 --> B8
  T5 --> B8
  B1 --> K1 --> K2 --> K3
  G1 --> K1
  K1 --> K4 --> K5
  V1 --> K4
  K1 --> K6
  B3 --> K6
  K1 --> P1 --> P2 --> P3 --> P4
  B1 --> P1
  K6 --> P2
  B8 --> P3
  T4 --> R1 --> R2 --> R3
  D3 --> R2
  V1 --> M1 --> M2
  K1 --> M1
  M1 --> M3
  M1 --> M4
  V2 --> M4
  M1 --> R3
  K3 --> TG4 --> P4
  V2 --> VS1
  D3 --> VS1
  B8 --> VS1
  K3 --> VS1
```

### Starten en kiezen

- **Instaptoets (eenmalig, ±10 min, als spel):** een paar opgaven per domein. Bouwstenen die ze aantoonbaar al
  beheerst gaan direct naar "onderhoud". Zo hoeft ze niet opnieuw met de tafel van 2 te beginnen als ze die al kent.
- **Welke bouwsteen vandaag:** de lopende bouwsteen gaat voor. Anders kiest de app een nieuwe bouwsteen waarvan
  alle voorkennis beheerst is. Maximaal 2 bouwstenen tegelijk "lopend", zodat het overzichtelijk blijft.
  Bij de keuze wisselt de app af tussen domeinen.
- **Focusmodus (ouder):** als ouder vink je domeinen aan, bijvoorbeeld breuken en delen. Nieuwe bouwstenen
  komen dan alleen uit die domeinen. Ontbreekt er voorkennis, dan plant de app eerst die bouwsteen in en laat hij
  in het ouderportaal zien waarom ("eerst T5 deeltafels, nodig voor B4").

### Foutpatronen

Elke opgave krijgt labels mee, zoals `feit:7x8`, `tafel:7`, `vaardigheid:lenen` of `breuk:ongelijknamig`.
Een fout antwoord wordt ook vergeleken met de antwoorden die een bekende misvatting zou geven. Voorbeelden:

| Patroon | Herkenning |
|---|---|
| Moeite met een tafel (bijv. ×7) | foutpercentage per `tafel:n` en per tafelfeit |
| Buurfeit (7 × 8 → 48 of 63) | antwoord is een tafelfeit ernaast |
| + in plaats van × | antwoord = a + b |
| Teller en noemer omgedraaid | antwoord = omgekeerde breuk |
| Noemers opgeteld (1/2 + 1/3 = 2/5) | antwoord = (a + c)/(b + d) |
| Komma op de verkeerde plek | antwoord wijkt een factor 10, 100 of 1000 af |
| Rest vergeten of verkeerd | quotiënt goed, rest fout of weggelaten |
| Verkeerde stap op het metriek trapje | antwoord wijkt een factor 10 af |
| Kleinste van groot getrokken (kolom aftrekken) | per kolom het absolute verschil |
| Verkeerd afgerond | naar de verkeerde kant afgerond, of op de verkeerde positie |
| Tijd met 100 in plaats van 60 | tijdsduur gerekend alsof een uur 100 minuten heeft |

**Wat de app daarmee doet:** komt een patroon minstens 3 keer voor in 2 sessies, dan volgt er een **mini-les
van 1 minuut** over precies die denkstap. Daarna krijgt ze een paar extra opgaven op dat punt. De ouder ziet het
patroon in gewone taal: "Moeite met ×7 en ×8", "Verwart teller en noemer".

### Feedback bij een fout (nooit een rood kruis)

1. **Eerste keer fout:** de bij kijkt nieuwsgierig, het vak kleurt zacht oranje en er komt een korte hint.
   Bijvoorbeeld: "Bijna! 7 × 8 is één keer 8 meer dan 6 × 8." Ze mag het opnieuw proberen.
2. **Tweede keer fout:** een **visuele uitleg van de denkstap**, bijvoorbeeld de rechthoek van 7 × 8 gesplitst
   in 5 × 8 en 2 × 8, of de donut die in vieren wordt gesneden. Daarna typt ze zelf het antwoord over.
3. Een vergelijkbare som komt later in de sessie terug: "Deze komt straks nog even terug. Dan weet je hem!"

**Groeimindset-taal** (een greep): "Je brein groeit als het moeite kost." "Nog niet, maar je bent er dichtbij."
"Wat slim dat je de hint gebruikte!" "Goed dat je doorzette." Ze krijgt complimenten voor aanpak en inzet,
niet voor slim zijn.

---

## (b) Sessiestructuur en spelvormen

### De dagelijkse sessie (instelbaar, standaard 30 min)

```
┌──────────────────────────── Les ±25 min ────────────────────────────┐┌ Beloning ±5 min ┐
│ Start │ Warming-up │ Bouwsteen van vandaag  │ Oefenen     │ Mix      ││ Beloningsspel    │
│ 0:30  │ 3–4 min    │ uitleg 3–6 min         │ 8–10 min    │ 5 min    ││ 5 min            │
└───────────────────────────────────────────────────────────────────────┘└──────────────────┘
```

1. **Start:** Zoem (de hoofdbij) begroet Jolie. Ze ziet haar streak en het pad van vandaag als vijf
   honingraatjes die zich één voor één vullen.
2. **Warming-up:** snelle herhaling. Bouwstenen die volgens spaced repetition aan de beurt zijn, plus
   tafelfeiten die nog niet vlot gaan. Korte, makkelijke opgaven, zodat ze lekker begint.
3. **Bouwsteen van vandaag:** bij een nieuwe bouwsteen de interactieve uitleg (concreet → schematisch →
   abstract). Bij een lopende bouwsteen een "weet je nog?" van 30 seconden.
4. **Oefenen:** begeleid, daarna zelfstandig, in 2 tot 3 verschillende spelvormen.
5. **Mix:** door elkaar uit beheerste bouwstenen (onderhoud) en, als dat aan staat, de focusdomeinen.
6. **Afsluiting:** donut verdiend, korte terugblik ("Vandaag: 42 sommen, tafel van 7 ging steeds beter!").
7. **Beloningsspel:** 5 minuten met de stof van vandaag.

**Timer en pauze**
- De timer is een **honingpot** rechtsboven die langzaam volloopt. Er is geen aftellende klok.
- Als de tijd van een onderdeel op is, wordt **de lopende som altijd eerst afgemaakt**.
- De **pauzeknop** zet alles stil, timer inbegrepen, en toont een rustig scherm met een slapende bij.
- Na 2 minuten zonder aanraken gaat de app vanzelf op pauze. Die tijd telt niet mee.
- Gaat de app naar de achtergrond (iPad dicht), dan gaat hij ook op pauze. De sessie gaat verder waar ze was.

### Spelvormen

Elke opgave wordt beschreven als *wat er gevraagd wordt* (generator) en *hoe ze antwoordt* (spelvorm).
Daardoor werkt elke spelvorm met elk domein waar dat zinvol is.

| Spelvorm | Interactie | Geschikt voor |
|---|---|---|
| **Bijenvlucht** (Jolies idee) | slepen | tafels, delen, breuken, kommagetallen, procenten |
| **Honingraat-tikken** | tikken: kies het juiste raatje uit 4–6 | alles, vooral begrip en "welke klopt?" |
| **Donutbakkerij** | bouwen: donuts snijden, stukjes slepen, toppings tellen | breuken, procenten, verhoudingen |
| **Getallenlijn-landing** | slepen: laat de bij op de juiste plek landen | getallen, afronden, breuken, kommagetallen |
| **Kolomwerkplaats** | intikken per cijfer met onthoudcijfertjes | kolomsgewijs +, −, ×, staartdeling |
| **Meet-trapje** | slepen langs het metriek trapje | lengte, gewicht, inhoud |
| **Klokwerk** | wijzers draaien of tijd intikken | tijd |
| **Verhaalstrip** | lezen en antwoord intikken, met een "wat weet ik?"-kladblok | verhaalsommen |
| **Zoemrace** (optioneel) | tegen de klok, alleen tegen je eigen record | tafels, deeltafels |

**Invoer:** de app gebruikt altijd een **eigen groot cijfertoetsenbord** (toetsen van 64 px, met komma,
breukstreep en "rest"), nooit het iPad-toetsenbord. Zo blijft het beeld rustig en is invoer met één hand
makkelijk.

### Jolies spel: **Bijenvlucht** (uitgewerkt)

**Basis:** bovenin vliegen 3 tot 6 bijtjes in rustige, golvende banen. Elk bijtje heeft een naamlabel,
**"bij 1", "bij 2", "bij 3"…**, en draagt een bordje met een som. Onderin staan bloemen (of korfjes) met de
uitkomsten. Jolie pakt een bijtje (zodra ze het aanraakt, stopt het met vliegen) en sleept het naar de juiste
bloem.

- **Goed:** de bij landt, er komt een stuifmeelwolkje en een vrolijk "zoem!", en de bloem krijgt een smiley.
  Het honingpotje vult zich. Op de bloem staat daarna "bij 3 woont hier".
- **Fout:** de bij vliegt vriendelijk terug ("Zoem… deze bloem past niet. Kijk nog eens!"). Bij de tweede keer
  toont de bij het model, bijvoorbeeld 7 rijtjes van 8 honingdruppels.
- **Toegankelijk:** slepen kan ook als tik-tik (eerst de bij aantikken, dan de bloem). Met reduced motion
  vliegen de bijtjes niet rond, maar zweven ze zacht op hun plek.

**Het meegroeien (zelfde spel, steeds andere stof):**

| Niveau | Bij draagt | Bloem/korf toont | Bouwsteen |
|---|---|---|---|
| 1 | 6 × 7 | 42 | tafels |
| 2 | 42 | 6 × 7 *(omgekeerd: zoek de som bij de uitkomst)* | tafels |
| 3 | 56 : 8 | 7 | deeltafels |
| 4 | 38 : 5 | 7 rest 3 (korfje met 3 losse druppels) | delen met rest |
| 5 | 6/8 | 3/4 *(gelijkwaardig)* | breuken |
| 6 | 3/4 van 20 | 15 | breuk van een hoeveelheid |
| 7 | 0,25 | 25 % en 1/4 *(twee bijen naar één bloem)* | kommagetallen en procenten |
| 8 | 4 m | 400 cm | meten |

**Woordgrap "erbij": de Erbij-variant.** Hier is het label van de bij zelf de som:
**"bij 3" betekent "+3"**. Op een bloem staat 5, en Jolie moet de bij kiezen die de bloem op 12 brengt:
5 erbij 7, dus "bij 7". Bij de tafels wordt het een **zwerm**: "Een zwerm van 7 bijtjes, en dat 8 keer
erbij. Hoeveel bijtjes?" Later kan het ook met breuken ("bij ¼": wat moet erbij om een hele donut te
krijgen?). Zoem heeft er een vast grapje bij: "Ik ben altijd van de partij, want ik ben er altijd **bij**!"

**Koninginnenronde:** na 3 rondes komt de koningin-bij met een moeilijkere som. Lukt die, dan levert dat
een zeldzaam bijtje op voor de verzameling. Dat gaat altijd vast, er zit geen kans of loting in.

### Beloningsspel (±5 min, met de stof van vandaag)

Na de les kiest Jolie uit (eerst één, later meer):
1. **Bijenvlucht Arcade** (MVP): de snelle versie met combo's en zwermen die steeds groter worden. Hij gebruikt
   de sommen waar ze vandaag mee bezig was.
2. **Donutkraam:** klanten bestellen ("3/4 van de 12 donuts met roze glazuur", "25 % korting"). Zij schept
   op en rekent af.
3. **Bloementuin:** elke goede som laat een bloem groeien in haar eigen tuin, die blijft bestaan en steeds
   mooier wordt.

### Beloningen (eerlijk, niet manipulatief)

- **Donuts:** 1 per afgeronde sessie, plus 1 extra voor doorzetten (bijvoorbeeld moeilijke sommen toch
  afgemaakt of een hint goed gebruikt). Donuts versier je in de **donutbakkerij** met toppings die je vrijspeelt.
- **Bijenverzameling:** 40+ bijtjes, waaronder zeldzame (de seizoensbij van elke maand, de koningin, de
  breuken-bij). Je krijgt ze door vaste mijlpalen. Er zijn **geen loot boxes en geen kansmechanismen**.
- **Stickers en badges:** één per beheerste bouwsteen, in een stickerboek per domein.
- **Streak:** het aantal dagen dat ze heeft geoefend. **Eén gemiste dag mag** (een "rustdag-honingpotje").
  Gaat de streak toch verloren, dan is er geen boos geluid en blijft het "langste record" gewoon staan.
- **Wat er niet in zit:** advertenties, aankopen, pushmeldingen om haar terug te lokken, tijdsdruk om
  beloningen niet mis te lopen, ranglijsten met anderen.

---

## (c) Stijlgids

### Moodboard (beschrijving)

Een warme, zonnige **imkerij met een bakkerijtje**. Denk aan zachte vormen van gelaagd papier, met een
beetje diepte door ronde schaduwen. Honingraten als vast patroon, glimmend donutglazuur en bijtjes die
rondzoemen en dingen meebrengen. Speels, maar verzorgd en niet druk: per scherm valt hooguit één ding op.
Er is veel ruimte rond de som, want de som is de hoofdrolspeler.

- **Vormen:** zeshoeken (raten), cirkels (donuts, smileys) en bloemen. Ruime afrondingen (16–28 px).
  Geen harde lijnen.
- **Personages** (allemaal eigen SVG):
  - **Zoem:** de hoofdbij en gids, met grote ogen en een zichtbare smiley-mond. Zoem heeft vijf emoties:
    blij, nieuwsgierig, denkend, trots en slapend.
  - **De Donuts:** donuts met een gezichtje. Ze zijn het model voor breuken en de beloning. Glazuur en
    toppings wisselen.
  - **Smileys:** overal als feedback: de zon, de bloemen en het honingpotje lachen mee als iets lukt.
  - **De zwerm:** bijtjes met verschillende vormen en kleuren, en per seizoen een andere outfit.
- **Licht:** elk scherm heeft één lichtbron linksboven, zachte schaduwen en een "gloed" bij succes.

### Kleur (basistokens, per thema te overschrijven)

| Token | Basis | Gebruik |
|---|---|---|
| `--honing` | `#F5B731` | primaire accentkleur, knoppen, bijtjes |
| `--inkt` | `#2D2346` | tekst (diep pruim in plaats van zwart, prettiger voor de ogen) |
| `--room` | `#FFF8EA` | achtergrond van kaarten |
| `--glazuur` | `#FF8FB3` | donuts en tweede accent |
| `--munt` | `#5CCB9F` | goed antwoord (altijd met een smiley en een ✓-vorm, niet alleen kleur) |
| `--abrikoos` | `#FF9F5A` | "nog niet": zacht en warm, **nooit rood** |
| `--lucht` | `#8FD3FF` | achtergrond en info |

Contrast: tekst op de achtergrond is minstens WCAG AA (4,5 : 1). Getallen in sommen halen AAA.

### Typografie

- **Lettertype:** *Nunito*, rond en goed leesbaar. Het wordt meegeleverd in de app (via `@fontsource`, open
  licentie), dus het werkt offline en zonder externe server.
- **Cijfers:** tabulaire cijfers (`font-variant-numeric: tabular-nums`), zodat kolommen recht staan.
- **Groottes (iPad):** som 44–56 px, antwoordvak 48 px, knoppen 22 px, gewone tekst 20 px, klein 16 px
  (nooit kleiner).
- **Breuken** worden altijd verticaal getoond (teller boven de streep), nooit als "3/4" in de som.
- **Grote getallen** krijgen een punt als scheidingsteken (1.000.000), en kommagetallen een komma (0,25).

### Interactie en beweging

- **Aanraakvlakken** zijn minstens 56 × 56 px, en de cijfertoetsen 64 px. Belangrijke knoppen zitten
  onderin, waar haar duimen zijn.
- **Animaties** gebruiken alleen `transform` en `opacity`, met spring-achtige easing en een duur van
  150–400 ms. Bijtjes vliegen via `requestAnimationFrame` met hooguit 6 tegelijk, zodat het op de iPad
  60 fps blijft.
- **`prefers-reduced-motion`:** de bijtjes zweven in plaats van te vliegen, overgangen worden zachte fades,
  en confetti en schudden vallen weg.
- **Geluid:** korte, zachte geluiden die de app zelf maakt (Web Audio): een zoem, een "plop" bij landen en
  een akkoordje bij succes. Er is altijd een knop voor geluid aan/uit.
- **Taal:** alle tekst in het Nederlands, kort, met "je" en zonder uitroeptekenregen.

### Seizoensthema's (losse configuratie)

Elk thema is een los bestand in `src/themes/`. De app kiest automatisch op datum, en de ouder kan een thema
vastzetten. Een nieuw thema toevoegen is één bestand erbij.

```ts
// src/themes/types.ts
export interface Theme {
  id: string;
  name: string;               // "Winterlichtjes"
  months: number[];           // [12]
  colors: Partial<Tokens>;    // overschrijft basistokens
  sky: [string, string];      // verloop van de achtergrond
  ground: 'heuvels' | 'sneeuw' | 'strand' | 'bladeren' | 'ijs';
  particles?: { kind: 'sneeuw' | 'bloesem' | 'blad' | 'bubbel' | 'lichtje'; amount: number };
  beeOutfit: { hat?: HatKind; scarf?: string; glasses?: boolean; prop?: PropKind };
  flower: 'bloem' | 'ijsbloem' | 'kerstbal' | 'schelp' | 'pompoen' | 'tulp';
  donutGlaze: string[];       // glazuurkleuren van deze maand
  greeting: string[];         // seizoensgroeten van Zoem
}
```

**Voorbeeldthema 1: December "Winterlichtjes"** (het thema waarmee de MVP opent)
- **Lucht:** avondblauw `#2B3A6B` → paars `#5B4B8A`, met zacht vallende sneeuwvlokjes (hooguit 30, langzaam).
- **Grond:** besneeuwde heuvels, met warme lichtjesslingers in honing, glazuurroze en munt die zacht pulseren.
- **Bijtjes:** gebreide sjaal in rood-wit en een mutsje met een pompon. De koningin heeft een ster.
- **Bloemen:** kerstballen aan een tak. Korfjes met een sneeuwkapje.
- **Donuts:** glazuur in wit, cranberry en munt met suikerstersprinkels. Topping van de maand: sneeuwvlokjes.
- **Kaarten:** room met een licht blauwe gloed. De tekst blijft `--inkt` voor contrast.
- **Zoem zegt:** "Brrr, even opwarmen met een paar sommen!"

**Voorbeeldthema 2: Maart "Bloesemlente"**
- **Lucht:** zacht hemelsblauw `#BEE7FF` → room `#FFF6E5`, met dwarrelende bloesemblaadjes in roze en wit.
- **Grond:** frisgroene heuvels met tulpen, krokussen en een houten bijenkast.
- **Bijtjes:** bloemenkransje op het hoofd, een paar met een gieter.
- **Bloemen:** tulpen in de doelvakken, en de bloem gaat open als er een bij op landt.
- **Donuts:** pastelglazuur (lila, citroen, perzik) met bloemetjessprinkels. Topping van de maand: bloesem.
- **Zoem zegt:** "De lente is begonnen, tijd om te zoemen!"

De andere maanden (één regel per thema, uitgewerkt in iteratie 3):
januari *IJspaleis* (ijs, schaatsjes), februari *Hartjesmaand* (hartjes, warme kleuren), april *Regenboog*
(regenlaarsjes, plassen), mei *Bloementuin*, juni *Picknick*, juli *Zomerstrand* (zonnebril, zwembandje,
schelpen), augustus *Kampeerzomer* (vuurvliegjes), september *Schoolbel* (rugzakje), oktober *Herfstbos*
(bladeren, paddenstoelen), november *Lampionnen* (lampionnetjes, regen).

---

## (d) Techniek in het kort

- **Stack:** Vite, React, TypeScript en een PWA via `vite-plugin-pwa` (precache, werkt offline,
  installeerbaar op het beginscherm, met een iPad-icoon en splash). De status zit in een kleine store
  (Zustand). Alle illustraties zijn SVG-componenten.
- **Generators** (`src/curriculum/generators/*`) zijn pure functies:
  `generate({ level, rng, seen }) → Opgave { vraag, antwoord, model, labels, afleiders, contexten }`.
  Ze gebruiken een seed-RNG, zodat een opgave reproduceerbaar is voor de tests en het ouderportaal.
  Het nakijken gebeurt per type: breuken vergelijkt de app op waarde, of eist de eenvoudigste vorm als de
  opdracht dat vraagt. Kommagetallen kijkt hij na met exacte rekenkunde, zonder floating-point-fouten.
- **Curriculum als data:** de bouwstenen, voorkennis, fasen en generatoren staan in één graaf-bestand.
- **Opslag:** IndexedDB (via `idb`). Voortgang is een **logboek van pogingen**, dat alleen wordt aangevuld.
  Beheersing, foutpatronen en statistieken worden daaruit berekend. Back-up kan via JSON export/import.
- **Sync (iteratie 3):** Netlify Functions en Netlify Blobs. Je logt in met een gezinscode plus pincode
  (gehasht met scrypt op de server). Omdat het logboek alleen wordt aangevuld, kan sync **zonder conflicten**
  samenvoegen: de vereniging van alle pogingen, op uniek id. Zo kan de ouder vanaf de eigen telefoon
  meekijken.
- **Ouderportaal:** afgeschermd met een pincode (lokaal gehasht). Eerlijk gezegd is dat een drempel voor een
  kind en geen echte beveiliging. De gesynchroniseerde data staat wél achter de server-pincode.
- **Tests (Vitest):** per generator 1000 opgaven op elk niveau, met controles op:
  - een juist antwoord (onafhankelijk nagerekend)
  - nette getallen (een deling zonder rest waar dat zo bedoeld is, breuken die vereenvoudigd kunnen worden
    waar dat de opdracht is, geen negatieve uitkomsten)
  - geen dubbele opgaven binnen een sessie
  - afleiders die verschillen van het antwoord
  - herkenning van de foutpatronen

  Daarnaast een Playwright-rooktest in een iPad-viewport (1180 × 820 en 820 × 1180).
- **Netlify:** `netlify.toml`, build `npm run build`, publish `dist`, met uitleg in de README.

## Bouwvolgorde

| Stap | Inhoud |
|---|---|
| **2. MVP** | Domein Tafels (T1–T4), met uitleg in de concreet-schematisch-abstract-opbouw en een korte instaptoets voor de tafels. **Bijenvlucht** (niveaus 1–2 en de Erbij-variant), plus honingraat-tikken en het cijfertoetsenbord. Een volledige sessie (start → warming-up → bouwsteen → oefenen → mix → beloningsspel Bijenvlucht Arcade) met honingpot-timer en pauze. Opslag in IndexedDB met export/import. Donuts, stickers, bijenverzameling (basis) en streak. Een basis-ouderportaal (pincode, tijd, beheersing per bouwsteen, % goed, tafelfoutpatronen, sessieduur). Het thema Winterlichtjes. Vitest voor de tafelgenerators en een iPad-rooktest met screenshots. |
| **3a** | Vermenigvuldigen en delen (V, T5, D, met staartdeling en kolomwerkplaats), getallen (G) en optellen/aftrekken (O) |
| **3b** | Breuken (B), Donutbakkerij en Getallenlijn-landing, Bijenvlucht-niveaus 3–6 |
| **3c** | Kommagetallen, procenten, verhoudingen, meten, tijd en geld, verhaalsommen, Meet-trapje en Klokwerk |
| **3d** | Alle 12 maandthema's, Donutkraam en Bloementuin, uitgebreide foutpatronen |
| **3e** | Sync (Netlify Functions en Blobs), het uitgebreide ouderportaal (trends, focusmodus, moeilijkheid bijsturen, reset) en deployment-uitleg |

Na elke stap volgt een korte samenvatting met wat er af is en wat de volgende stap is.
