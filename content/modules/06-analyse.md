---
volgorde: '06'
menutitel: Fase 6 — Analyse
titel: Fase 6 — Analysefase
toon_balk: true
intro: >-
  Je voert de statistische analyses uit op ELAN- en/of CBS-data, met aandacht voor de
  methodologische bijzonderheden van routinezorgdata en de beperkingen van de CBS-omgeving. Je sluit
  af met gecontroleerde output die je kunt bespreken voordat je gaat publiceren.
benodigdheden:
  - De analytische mogelijkheden (R, Python, STATA) en restricties
  - 'Methodologische aandachtspunten: confounding, bias, clustering op praktijkniveau'
  - 'De CBS-beperkingen: disclosure control en outputcontrole'
  - Inzicht in de koppelkwaliteit van gecombineerde ELAN–CBS-data
subhoofdstukken:
  - subtitel: Vaste structuur en tussenbestanden
    kernzin: Werk met vaste scripts en sla tussendoor op, zodat je altijd terug kunt naar een eerdere stap.
    open: true
    blokken:
      - type: tekst
        inhoud: |-
          - **Vaste volgorde van scripts:** inladen, populatie bouwen, analyseset maken, analyse en output. Elk script leest de output van het vorige.
          - **Tussenbestanden:** elk script slaat zijn resultaat op. Je kunt dan een latere stap opnieuw draaien zonder alles vanaf de ruwe data te herhalen, en eerdere analyses terughalen.
          - **Versies:** gebruik Git of datumstempels in bestandsnamen. Overschrijf ruwe data nooit.
          - **Documenteer je data-ontvangst:** datum, versie en datamanager.
      - type: code
        taal: text
        inhoud: |-
          1_inladen      -> ruwe levering naar werkformaat + validatiechecks
          2_populatie    -> populatie, noemer, blootstelling (tussenbestanden opslaan)
          3_analyseset   -> teller/noemer per groep en periode, beschrijvende tabellen
          4_statistiek   -> modellen, figuren, output in het format voor CBS-export
      - type: tabel
        inhoud: |-
          | Formaat | Geschikt voor | Let op |
          | --- | --- | --- |
          | `.rds` | Eén R-object (tabel, model), met types en factorniveaus | Alleen leesbaar in R; gebruik compressie bij grote objecten |
          | `.parquet` | Grote tabellen; snel filteren zonder alles in te laden | Leesbaar in R (arrow) en Python |
          | `.csv` | Alleen eindtabellen voor export | Types gaan verloren (datums, factoren); niet als tussenformaat |
      - type: inklap
        kop: 'Uit de praktijk (beschrijvend trendonderzoek): opbouw in vier scripts'
        stijl: example
        open: false
        inhoud: >-
          De analyse liep via vier gewone R-scripts: verwerking (ruwe data naar parquet plus
          validatie), populatie (populatie, gebruikers en voorschriften, met eigen controles), analyse
          (teller, noemer, prevalentie, beschrijvende tabellen) en statistiek (modellen en
          eindfiguren). Paden en instellingen stonden bovenaan elk script.
  - subtitel: Teller, noemer en persoonstijd
    kernzin: Teller en noemer komen uit dezelfde populatie en gebruiken dezelfde definities.
    blokken:
      - type: tekst
        inhoud: |-
          - Bereken kenmerken (bv. leeftijd) op hetzelfde peilmoment in teller en noemer.
          - Gebruik dezelfde indeling (leeftijdsgroepen, klassen) in teller en noemer.
          - Controleer dat elke persoon in de teller ook in de noemer zit.
      - type: inklap
        kop: 'Per studietype: teller, noemer en persoonstijd'
        stijl: info
        open: false
        inhoud: |-
          - **Beschrijvend trendonderzoek:** prevalentie per periode = personen met de uitkomst / ingeschreven personen in die periode. Leeftijd op start van de periode; personen mogen van leeftijdsgroep wisselen. Persoonstijd optellen per periode (bv. persoonskwartalen → persoonsjaren) als je ook rates wilt rapporteren.
          - **Longitudinaal cohort:** persoonstijd vanaf een vaste time zero tot uitkomst of censoring. Let op immortal time en op het verschil tussen nieuwe en bestaande gebruikers.
          - **Cross-sectioneel:** één teller en noemer op de peildatum; geen persoonstijd.
      - type: tip
        kop: 'Literatuurtip: immortal time bias'
        inhoud: >-
          Tijd waarin de uitkomst niet kán optreden, omdat iemand nog geen gebruiker is, vertekent
          cohortanalyses vaak in het voordeel van de blootstelling (Suissa, Pharmacoepidemiol Drug Saf
          2008).
      - type: tip
        kop: 'Literatuurtip: nieuwe vs. bestaande gebruikers'
        inhoud: >-
          Bestaande gebruikers zijn al geselecteerd op verdragen en baat bij het middel. Een new-user
          design voorkomt die selectie (Ray, Am J Epidemiol 2003). Relevant voor cohortonderzoek naar
          effecten van medicatie.
  - subtitel: Trends over tijd
    kernzin: Kies het model op je vraag, en houd rekening met seizoen en afhankelijkheid tussen periodes.
    blokken:
      - type: tekst
        inhoud: |-
          - Analyseer trends in de populatie op geaggregeerde data (per periode en groep) als je vraag over de populatie gaat en niet over personen.
          - Neem seizoen mee (bv. kwartaal van het jaar) als je per maand of kwartaal werkt.
          - Opeenvolgende periodes zijn niet onafhankelijk. Gebruik standaardfouten die rekening houden met autocorrelatie.
          - Wil je toetsen of trends verschillen tussen groepen (geslacht, leeftijd, middel)? Neem dan een interactie tussen tijd en groep op.
      - type: letop
        kop: Wijkt je model af van het protocol? Leg het vast
        inhoud: >-
          Een andere modelkeuze dan in het protocol is prima als je die onderbouwt. Leg de wijziging
          vast en meld een protocolwijziging waar nodig.
      - type: tip
        kop: 'Literatuurtip: segmented regression en interrupted time series'
        inhoud: >-
          Bij een vooraf gedefinieerde gebeurtenis (beleidswijziging, nieuwe richtlijn) is interrupted
          time series een sterk design (Wagner et al., J Clin Pharm Ther 2002; Lopez Bernal et al.,
          Int J Epidemiol 2017). Zonder vooraf gedefinieerde gebeurtenis is het een post-hoc analyse.
  - subtitel: Sensitiviteitsanalyses
    kernzin: Test of je conclusie afhangt van je keuzes.
    blokken:
      - type: letop
        kop: Vooraf vastgelegd of achteraf bedacht?
        inhoud: >-
          Leg sensitiviteitsanalyses vooraf vast. Analyses die je pas bedenkt na het zien van de
          resultaten (bv. een effect van een gebeurtenis die je in een figuur ziet) zijn post-hoc en
          rapporteer je ook zo.
      - type: tekst
        inhoud: |-
          Veelgebruikte sensitiviteitsanalyses:

          - een ander blootstellingsvenster of een andere gap-regel;
          - leeftijd continu in plaats van in groepen;
          - alleen personen met volledige inschrijving;
          - een periode met afwijkende registratie weglaten.
  - subtitel: Gelijktijdig gebruik en polyfarmacie
    kernzin: Maak je definitie expliciet; er bestaan er veel.
    blokken:
      - type: tabel
        inhoud: |-
          | Valkuil | Mogelijke oplossing |
          | --- | --- |
          | Twee middelen in dezelfde periode kan een overstap zijn, geen gelijktijdig gebruik | Gebruik overlap van behandelperiodes, of een kortere periode als sensitiviteitsanalyse |
          | Definities verschillen sterk (≥2 klassen per periode vs. ≥5 chronische middelen) | Kies een definitie die bij je vraag past, noem het niveau (ATC-4/ATC-7) en de periode, en verwijs naar de bron |
          | Combinaties tellen per voorschrift in plaats van per persoon | Tel per persoon per periode; een persoon met drie klassen telt drie paren |
      - type: tabel
        inhoud: |-
          | Samengestelde variabele | Aandachtspunt |
          | --- | --- |
          | SES / etniciteit | In het sterftejaar is inkomen veel te laag. Koppel het jaar vóór baseline. |
          | Polyfarmacie | CBS = ATC-4/jaar; ELAN-huisarts = ATC-7 incl. dosering. Kies en documenteer. |
          | Multimorbiditeit | Leidraad: van Oostrom et al., BMC Public Health 2012. |
          | Kwetsbaarheid | Frailty Index via ELAN-huisartsendata (>60 jr); SPSS-syntax via datamanager. |
  - subtitel: Veelgemaakte fouten in populatieonderzoek
    kernzin: Deze fouten komen steeds terug in onderzoek met routinezorgdata.
    blokken:
      - type: valkuil
        kop: De grootste valkuilen
        inhoud: |-
          - **Noemer = gebruikers:** de noemer moet de ingeschreven populatie zijn.
          - **Populatiefilter vergeten** in een latere stap.
          - **ICPC-codes als diagnose** zonder validatiestrategie.
          - **Praktijkvariatie in registratie** genegeerd, of een veranderende registratie aangezien voor een echte trend.
          - **Ecologische fout:** een conclusie over personen trekken uit geaggregeerde data.
          - **Confounding by indication:** wie een middel krijgt, is vaak zieker dan wie het niet krijgt.
          - **Time-to-event** zonder te controleren of de follow-up volledig is.
          - **Veel toetsen** (veel groepen of middelen) zonder rekening te houden met kanskapitalisatie.
      - type: tip
        kop: 'Literatuurtip: bias in hergebruik van huisartsdata'
        inhoud: >-
          Verheij et al. (JMIR 2018) geven een overzicht van bias bij hergebruik van huisartsdata, van
          registratie tot dataverwerking. Loop het door vóór je je discussie schrijft.
      - type: tip
        kop: 'Literatuurtip: rapportage'
        inhoud: >-
          Gebruik RECORD (Benchimol et al., PLoS Med 2015) en voor medicatieonderzoek RECORD-PE (Langan
          et al., BMJ 2018) als checklist voor je methodesectie.
  - subtitel: Output en export
    kernzin: Controleer je output op kleine aantallen voordat je exporteert, en bespreek hem voordat je publiceert.
    blokken:
      - type: tekst
        inhoud: |-
          - In CBS-RA is het verplicht kleine aantallen te maskeren vóór export. Gebruik de drempel uit de actuele CBS-outputregels.
          - Schrijf hiervoor één functie en pas die toe op álle tabellen en figuurdata, zodat je het nooit vergeet.
          - Exporteer tussentijds de resultaten die je met je begeleiders wilt bespreken. Dan kun je ze beoordelen vóór je gaat schrijven.
      - type: code
        taal: r
        inhoud: |-
          # maskeer kleine aantallen; controleer drempel in CBS-outputregels
          mask_small <- function(n, min_n = 10) ifelse(n < min_n, NA, n)
      - type: letop
        kop: Output kost tijd én geld
        inhoud: >-
          CBS heeft officieel 3 werkdagen; reken op een week bij een deadline. Figuren/tabellen kosten
          ±€250 per outputcontrole; syntax aanbieden is gratis. Bundel je exports.
      - type: todo
        inhoud: >-
          NOG-AAN-TE-VULLEN: gecombineerd analysekader voor gekoppelde ELAN–CBS-data en richtlijnen voor
          clustering en bias.
naslag:
  - '**Scriptoverzicht** — zie Naslag'
  - '**CBS-gedragsregels** — bijlage 1 Guidance Document'
  - '**RECORD-PE** — equator-network.org/reporting-guidelines/record-pe'
  - '**Contact** — elan.dcc@lumc.nl'
---
