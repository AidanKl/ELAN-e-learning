---
volgorde: '05'
menutitel: Fase 5 — Uitvoering & voorbewerking
titel: 'Fase 5 — Uitvoeringsfase: dataverkenning & voorbewerking'
toon_balk: true
intro: >-
  Je maakt de dataset begrijpelijk en analyseklaar. Dit is de fase waarin de meeste stille fouten
  ontstaan: datakwaliteit en interpretatie staan centraal. De fase eindigt bij een gevalideerde,
  analyseklare dataset met een vastgelegde populatie, noemer en blootstelling.
benodigdheden:
  - 'Inzicht in datakwaliteit: missings, inconsistenties, veranderingen over tijd'
  - Richtlijnen voor data cleaning en validatie
  - Begrip van de longitudinale structuur (inschrijving, episodes, consultregels, voorschriften)
  - Kennis van de beperkingen van routinezorgdata
subhoofdstukken:
  - subtitel: Ken je levering
    kernzin: Controleer eerst wát je hebt gekregen voordat je er iets mee doet.
    open: true
    blokken:
      - type: tekst
        inhoud: |-
          - **Gefilterd of niet?** Een levering kan al beperkt zijn tot je studiepopulatie, of de volledige ELAN-populatie bevatten. Dat bepaalt je eerste stappen.
          - **Sleutel:** controleer welke persoonssleutel er is en of die in alle tabellen hetzelfde heet en hetzelfde type heeft.
          - **Formaten:** controleer datumformaten en tekstvelden (spaties, hoofdletters) na conversie, bijvoorbeeld van SPSS naar een ander formaat.
      - type: valkuil
        kop: Concludeer nooit afwezigheid uit ontbrekende data
        inhoud: >-
          Een HIS wordt bijgehouden voor de zorg, niet voor onderzoek. Een lege registratie betekent
          niet dat een aandoening of behandeling afwezig is.
      - type: letop
        kop: Verschillen tussen HIS-systemen en omgevingen
        inhoud: >-
          Variabelen zijn net iets anders gevuld per HIS. INS/PAT zijn gescheiden op de I-schijf en
          samengevoegd in CBS-RA. Controleer op wáárden, niet alleen op naam.
      - type: inklap
        kop: Meer bijzonderheden
        stijl: note
        open: false
        inhoud: |-
          - **Transitie van diagnose:** een diagnose kan worden bijgesteld, maar dat gebeurt niet altijd. Daarom bestaan er soms twee ICPC-kolommen.
          - **Probleemlijst vs. episodelijst:** chronische aandoeningen worden gelabeld als 'probleem'.
          - **Handmatige voorgeschiedenis:** let op veel diagnoses op één begindatum.
          - **Verwijzingen:** ZorgDomein-verwijzingen zitten in JRN_Zorgdomein, niet in COR.
      - type: inklap
        kop: 'Uit de praktijk (beschrijvend trendonderzoek): een ongefilterde levering'
        stijl: example
        open: false
        inhoud: >-
          De levering in CBS-RA bevatte alle ELAN-patiënten, zonder voorgefilterde studiepopulatie en
          zonder losse inschrijvingstabel. De studiepopulatie moest daarom eerst zelf worden
          opgebouwd. Ook bleek een sleutelvariabele uit eerdere scripts niet in de levering te
          bestaan. Controleer daarom vooraf welke variabelen er werkelijk zijn.
  - subtitel: Werken met grote bestanden
    kernzin: Filter en selecteer vóórdat je data in het geheugen laadt.
    blokken:
      - type: tekst
        inhoud: |-
          - Lees grote tabellen in als bestand op schijf (bijvoorbeeld parquet) en filter op rijen en kolommen vóór het inladen.
          - Bewaar alleen de kolommen die je nodig hebt.
          - Zet types (datum, getal, factor) direct na het inladen goed.
      - type: tip
        kop: Werk eerst op een steekproef van personen
        inhoud: >-
          Test je code op een steekproef van personen, niet van rijen: een rijsteekproef breekt
          patiëntgeschiedenissen op. Draai pas daarna op de volledige data.
  - subtitel: Populatie en noemer
    kernzin: Leg vast wie meetelt, vanaf wanneer en tot wanneer, en tel elke uitval.
    blokken:
      - type: tekst
        inhoud: |-
          Definieer en documenteer:

          1. **Inschrijving:** hoe bepaal je dat iemand op een moment ingeschreven is, en hoe ga je om met onderbrekingen?
          2. **In- en uitstroom:** overlijden, verhuizing en passanten (geen vaste inschrijving).
          3. **Kenmerken:** bron en peilmoment van leeftijd en geslacht, en wat je doet bij ontbrekende waarden.

          Tel bij elke stap hoeveel personen afvallen en vat dat samen in een flowchart.
      - type: valkuil
        kop: De noemer is de ingeschreven populatie, niet de gebruikers
        inhoud: >-
          Bouw de noemer uit de volledige ingeschreven populatie. Wie de noemer afleidt uit personen
          met een voorschrift of diagnose, krijgt een noemer die op de teller lijkt en overschat de
          prevalentie.
      - type: inklap
        kop: 'Per studietype: wat is je noemer?'
        stijl: info
        open: false
        inhoud: |-
          - **Beschrijvend trendonderzoek** (herhaalde cross-secties): per periode (bv. kwartaal) de personen die in die periode ingeschreven zijn. Personen kunnen per periode in- en uitstromen.
          - **Longitudinaal cohort** (blootstelling → uitkomst): een vast startmoment (time zero) per persoon, daarna follow-up tot uitkomst, uitschrijving, overlijden of einde studie.
          - **Cross-sectioneel** (één peilmoment): de ingeschreven populatie op de peildatum.
      - type: tip
        kop: 'Literatuurtip: rapporteer je codelijsten en algoritmes'
        inhoud: >-
          De RECORD- en RECORD-PE-richtlijnen (Benchimol et al., PLoS Med 2015; Langan et al., BMJ
          2018) vragen om volledige codelijsten en algoritmes voor populatie, blootstelling en uitkomst.
          Houd die vanaf het begin bij, dan hoef je ze achteraf niet te reconstrueren.
      - type: tip
        kop: 'Literatuurtip: bias in huisartsdata'
        inhoud: >-
          Verheij et al. (JMIR 2018) beschrijven bronnen van bias bij hergebruik van huisartsdata,
          zoals wisselende praktijkdeelname en verschillen in registratie tussen praktijken en over tijd.
          Gebruik het als checklist bij je populatiekeuze.
  - subtitel: Blootstelling uit voorschriften
    kernzin: Een voorschrift is geen gebruik. Kies een blootstellingsdefinitie die je data aankan.
    blokken:
      - type: tabel
        inhoud: |-
          | Valkuil | Mogelijke oplossing |
          | --- | --- |
          | Voorschrijfduur ontbreekt vaak of is onbetrouwbaar | Gebruik een vast tijdvenster (bv. voorschrift in periode) en onderbouw de lengte met de verdeling van herhaalintervallen; of schat de duur uit de data zelf |
          | Een voorschrift betekent niet dat het middel is opgehaald of gebruikt | Benoem het als beperking; huisartsdata bevatten voorschriften, geen verstrekkingen |
          | Codes veranderen over tijd (nieuwe of verplaatste ATC-codes) | Zet alle codes om naar één versie en documenteer de mapping |
          | Codes met een afwijkende lengte vallen weg bij afkappen (bv. ATC-4) | Controleer na afkappen welke codes niet meer in je lijst vallen |
          | Herhaalrecepten en correcties lijken op nieuwe voorschriften | Bekijk de intervallen tussen opeenvolgende voorschriften per persoon en middel |
      - type: letop
        kop: Bewaar altijd de exacte code
        inhoud: >-
          Maak een aparte klasse- of groepsvariabele, maar behoud de oorspronkelijke code. Dan kun je
          zowel op middel- als op klasseniveau analyseren zonder terug te gaan naar de ruwe data.
      - type: tip
        kop: 'Literatuurtip: duur schatten uit de data'
        inhoud: >-
          De (omgekeerde) waiting time distribution schat de voorschrijfduur uit de verdeling van
          voorschrijfmomenten (Pottegård & Hallas, Pharmacoepidemiol Drug Saf 2013). Bruikbaar als de
          duur in je data slecht gevuld is.
      - type: tip
        kop: 'Literatuurtip: keuzes bij behandelepisodes'
        inhoud: >-
          Gardarsdottir et al. (J Clin Epidemiol 2010) laten zien hoe sterk de keuze voor gap- en
          overlapregels de uitkomst beïnvloedt. Leg je regels vooraf vast en test ze in een
          sensitiviteitsanalyse.
  - subtitel: Datakwaliteit zelf onderzoeken
    kernzin: Niet alles is goed geregistreerd. Onderzoek per variabele of je hem kunt gebruiken.
    blokken:
      - type: tekst
        inhoud: |-
          Kijk per variabele die je wilt gebruiken naar:

          - **Vulling:** welk deel is ingevuld, en verandert dat over tijd?
          - **Variatie:** verschilt de vulling per praktijk of per HIS?
          - **Plausibiliteit:** zijn de waarden logisch (datums binnen de studieperiode, leeftijden, codes die bestaan)?

          Besluit daarna: gebruiken, gebruiken met beperking, of niet gebruiken. Leg die keuze vast.
      - type: valkuil
        kop: Een veranderende registratie lijkt op een trend
        inhoud: >-
          Als een variabele beter of slechter wordt ingevuld, verandert je uitkomst mee, ook zonder
          echte verandering in de zorg. Rapporteer de vulling per jaar naast je resultaat.
      - type: inklap
        kop: 'Uit de praktijk (beschrijvend trendonderzoek): indicatie bij voorschriften'
        stijl: example
        open: false
        inhoud: >-
          Het plan was om voorschriften te koppelen aan de ICPC-indicatie. De indicatiecodering bleek
          onvolledig en onbetrouwbaar. Het onderdeel werd teruggebracht tot een kort beschrijvend
          resultaat met het percentage voorschriften met een code per jaar. Ook de voorschrijfduur
          bleek te slecht gevuld en werd niet gebruikt.
      - type: tip
        kop: 'Literatuurtip: dimensies van datakwaliteit'
        inhoud: >-
          Weiskopf & Weng (JAMIA 2013) onderscheiden onder meer volledigheid, correctheid en
          actualiteit. Kahn et al. (eGEMs 2016) geven een raamwerk met conformance, completeness en
          plausibility. Gebruik een van beide om je kwaliteitscontroles te ordenen.
      - type: letop
        kop: Let op de versie van codelijsten en labels
        inhoud: >-
          Labels uit (buitenlandse) R-pakketten of oudere lijsten kunnen afwijken van de Nederlandse
          versie, bijvoorbeeld ICPC-1 vs. ICPC-2. Controleer labels voor de codes die je rapporteert.
  - subtitel: Change tracking & ontdubbelen
    kernzin: Bepaal eerst wat een duplicaat is, en verwijder pas daarna.
    blokken:
      - type: tekst
        inhoud: >-
          STIZON haalt data op in 'snapshots' en voegt `StartDate`/`EndDate` toe. Hierdoor staan er
          mogelijk dubbele records in tabellen als EPS, COR en MED.
      - type: valkuil
        kop: Ontdubbelen is bijna altijd nodig
        inhoud: >-
          Verwijder records met een `EndDate` en ontdubbel op de sleutelvariabelen. Zie het
          Scriptoverzicht.
      - type: letop
        kop: Een correctie is geen duplicaat
        inhoud: >-
          Rijen die gelijk zijn op persoon, code en datum maar verschillen in andere velden (bv.
          einddatum of hoeveelheid) kunnen correcties zijn. Tel eerst hoe vaak dat voorkomt, kies dan
          deterministisch welke rij blijft, en noem het als beperking.
      - type: todo
        inhoud: >-
          NOG-AAN-TE-VULLEN: centrale lijst met bekende datakwaliteitsproblemen per databron en
          standaard cleaning-workflows.
  - subtitel: Validatie per stap
    kernzin: Ga er nooit van uit dat een filter of koppeling goed ging. Controleer het.
    blokken:
      - type: tekst
        inhoud: |-
          Vóór de eerste bewerking:

          1. Controleer de mappen.
          2. Controleer variabelenamen tegen het codeboek.
          3. Controleer de populatiegrootte.
          4. Controleer het tijdsvenster.
          5. Controleer missende waarden.
      - type: tabel
        inhoud: |-
          | Na elke bewerking | Waarom |
          | --- | --- |
          | Aantal rijen voor en na | Onverwacht verlies of verdubbeling |
          | Aantal unieke personen | Rijen en personen zijn niet hetzelfde |
          | Missende waarden | Nieuwe NA's na een koppeling of omzetting |
          | Aantal duplicaten | Een koppeling kan rijen vermenigvuldigen |
          | Koppelsucces (% gekoppeld) | Een koppeling faalt vaak stil |
          | Teller valt binnen noemer | Elke persoon in de teller moet in de noemer zitten |
      - type: tip
        kop: Eén validatielog per script
        inhoud: >-
          Verzamel alle controles in één tabel die je aan het eind van het script print, in plaats van
          losse checks door je code heen. Gebruik één naam per begrip in alle scripts (bv. overal
          `age_group`): verschillende kolomnamen laten koppelingen stil mislukken.
naslag:
  - '**Codeboek** — github.com/elan-dcc/org/tree/main/codebooks'
  - '**Validatie & ontdubbelen** — zie Scriptoverzicht'
  - '**RECORD-PE** — equator-network.org/reporting-guidelines/record-pe'
  - '**Contact** — F.H.Ardesch@lumc.nl, elan.dcc@lumc.nl'
---
