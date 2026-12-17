# WIFSta – Datenerhebung über Wohnimmobilienfinanzierungen

Kontextdokument für ein Gemini Notebook. Stand: **17.12.2026**.
Maßgeblich sind immer die Originaldokumente (siehe [quellen.md](quellen.md)). Dieses Dokument
fasst sie zusammen und verweist auf Abschnitte (Richtlinien = „RL“, Allgemeinverfügung = „AV“,
FAQ = „FAQ“, Technische Spezifikation = „TS“).

## 1. Steckbrief

| Merkmal | Inhalt |
| --- | --- |
| Name | Datenerhebung über Wohnimmobilienfinanzierungen (WIFSta), technisch „RREST“ (Residential Real Estate Statistics) |
| Erhebende Stelle | Deutsche Bundesbank (Bereich Finanzstabilität) |
| Zweck | Erkennen und Überwachen von Finanzstabilitätsrisiken aus Wohnimmobilienkrediten; Kalibrierung und Überprüfung makroprudenzieller Instrumente nach § 48u KWG; Umsetzung der ESRB-Empfehlung ESRB/2016/14 |
| Rechtsgrundlage | § 6 FinStabG i. V. m. §§ 3, 4 FinStabDEV; Allgemeinverfügung der Bundesbank vom 29.09.2021 (Mitteilung Nr. 8004/2021) |
| Gegenstand | Aggregierte Daten zum **Neugeschäft** mit Wohnimmobiliendarlehen an **natürliche Personen** für Wohnimmobilien im Inland; ausgewählte Bestandsgrößen |
| Nicht erfasst | Darlehen an juristische Personen (laufen über AnaCredit); keine Einzelkreditdaten, keine personenbezogenen Daten |
| Melder | Gewerbliche Darlehensgeber nach § 2 Abs. 2 Nr. 1 Buchst. a–d FinStabDEV: Kreditinstitute, Zweigniederlassungen nach § 53b KWG, KVG (für AIF), Versicherungsunternehmen; Einzelinstitutsebene, keine Konzernmeldung |
| Frequenz | Regelfall vierteljährlich; Erleichterungen jährlich und/oder reduzierter Umfang; Kleinstmelder befreit (nur Fehlanzeige) |
| Format | XML nach SDMX 2.1 (structure-specific), Technische Spezifikation 1.2.4, XSD 1.0.4 |
| Einreichungsweg | Bundesbank-Portal **NExt** (seit 01.07.2026; vorher ExtraNet) |
| Erste Meldung | Stichtag 31.03.2023 (Quartalsmelder), 31.12.2023 (Jahresmelder) |
| Kontakt | wifsta@bundesbank.de |

## 2. Rechtsrahmen

- **FinStabG § 6**: ermächtigt die Bundesbank, für ihre Aufgaben nach dem FinStabG Daten zu
  erheben, und das BMF, Einzelheiten per Verordnung zu regeln.
- **FinStabDEV** (28.01.2021): § 1 Anwendungsbereich, § 2 Begriffe (u. a. gewerblicher
  Darlehensgeber, Marktwert, Beleihungswert, Tilgungsarten, Schuldendienstfähigkeit,
  Ersterwerber, Förderdarlehen Nr. 35, Restschuldversicherung), § 3 Datenanforderung (nur
  aggregiert, keine personenbezogenen Daten), § 4 Datenarten zu Wohnimmobilienfinanzierungen
  und Korrekturpflicht (Abs. 4), § 5 Form, § 6 Stichtage und Fristen, § 7 Prüfungsbefugnis.
- **Allgemeinverfügung vom 29.09.2021** (BAnz AT 29.09.2021 B5): konkretisiert Adressaten (Nr. 2),
  Datenattribute a–p (Nr. 3), Meldeschema (Nr. 5), Fehlanzeige (Nr. 6), Stichtage/Fristen
  (Nr. 7), Erstmeldung (Nr. 8), Übermittlung (Nr. 9), Korrekturen (Nr. 11), Währung (Nr. 12),
  Datenschutz-Aggregation (Nr. 13), Befreiung (Nr. 14), reduzierter Umfang (Nr. 15),
  eingeschränkte Frequenz (Nr. 16); sofort vollziehbar (Nr. 18).
- Rangfolge: Bei Widersprüchen gehen FinStabDEV und Allgemeinverfügung den Richtlinien vor (RL 1).
- **§ 48u KWG** (BaFin-Anordnung von Darlehensobergrenzen, z. B. LTV-, DSTI-, DTI-Grenzen,
  Amortisationsanforderungen; Parallelnormen § 5 Abs. 8a KAGB, § 308b VAG): Die Kategorie C des
  Meldeschemas liefert Daten zur Kalibrierung der Bagatellgrenze und der Schwellenwerte.

## 3. Meldekategorien, Erleichterungen, Befreiung (AV Nr. 14–16, RL 1.4)

Maßgeblich ist die Zahl originär neu vergebener Wohnimmobiliendarlehen im Kalenderjahr.

| Kategorie | Neukredite p. a. | Kreditinstitute / § 53b-Zweigstellen | Versicherer / KVG |
| --- | --- | --- | --- |
| M1 | ≥ 700 | voller Umfang, vierteljährlich | voller Umfang, vierteljährlich |
| M2 | 200–699 | voller Umfang, **jährlich** | Überblick (reduziert), jährlich |
| M3 | 75–199 | Überblick (reduziert), jährlich | Überblick (reduziert), jährlich |
| M4 | < 75 | befreit, ggf. Fehlanzeige | befreit, ggf. Fehlanzeige |

- **Befreiung** (AV Nr. 14): weniger als 75 Neukredite im Kalenderjahr **oder**
  Wohnimmobilienkreditbestand zum 31.12. unter 90 Mio. €. Die Befreiung endet erst, wenn in zwei
  aufeinanderfolgenden Jahren beide Grenzen erreicht werden; dann Meldepflicht bei jährlicher
  Meldung ab 31.12. des übernächsten Jahres, bei vierteljährlicher ab dem ersten Stichtag des
  dritten Folgejahres.
- **Reduzierter Umfang** = nur Überblickstabellen A.0a (und B.0a) (AV Nr. 15, RL 1.4.3).
- **Wechsel** zwischen Kategorien erfolgt nach zwei aufeinanderfolgenden Jahren über/unter der
  Grenze; ein Kategoriewechsel muss nicht vorab angezeigt werden (FAQ 23.2–23.4, NExt-FAQ 6.4).
- **Fusion/Abspaltung**: Rechtsnachfolge, Übergangsabsprache auf Antrag max. 6 Monate (RL 1.4.4).
- **Neue Institute**: Meldepflicht frühestens 18 Monate nach Zulassung (AV Nr. 8).
- **Näherungsgrößen** zur Prüfung der Befreiung durch die Bundesbank: u. a. BISTA-Positionen
  B4.122.04/B4.222.04 (MFI), Solvency-II-CIC 88 (Versicherer) (RL 1.4.2).

## 4. Stichtage und Fristen (FinStabDEV § 6, AV Nr. 6–8)

| Meldung | Stichtag | Einreichung bis (Geschäftsschluss) |
| --- | --- | --- |
| Q1 | 31.03. | 15.05. |
| Q2 | 30.06. | 15.08. |
| Q3 | 30.09. | 15.11. |
| Q4 | 31.12. | 15.02. des Folgejahres |
| Jahresmeldung (M2, M3) | 31.12. | 15.02. des Folgejahres |
| Fehlanzeige (M4, soweit nicht befreit) | 31.12. | 15.02. des Folgejahres |

Fällt das Fristende auf Samstag, Sonntag oder Feiertag, gilt der nächste Geschäftstag.
Quartalsmelder ohne Neugeschäft in einem Quartal melden das innerhalb der Quartalsfrist
(Fehlanzeige mit `SBMSSN_TYP="NO_REPORT"`).

## 5. Abgrenzung des Meldeumfangs (RL 2.2, FAQ 2–4)

- **Wohnimmobilie**: im Sinne von Art. 4 Abs. 1 Nr. 75 CRR, im Inland belegen. Gemischt genutzte
  Objekte nach Nutzungseinheiten, Fläche oder Rohertrag aufteilen, sonst nach primärer Nutzung.
- **Wohnimmobiliendarlehen**: Darlehen an natürliche Personen zum Bau oder Erwerb einer
  Wohnimmobilie im Inland, einschließlich Modernisierung im Zusammenhang mit dem Erwerb.
  Seit FAQ 2.1 (Nr. 2.6) ausdrücklich: Aufstockungen/Nachfinanzierungen sind meldepflichtig, wenn
  sie mit Erwerb oder Bau zusammenhängen; Aufstockungen für Konsum nicht.
- **Neugeschäft**: originär neu vergebene Darlehen seit dem letzten Stichtag, zugeordnet nach dem
  Vertragsdatum (Unterschrift des Kunden, FAQ 2.1/2.7).
  Nicht dazu: Prolongationen, Anschlussfinanzierungen, Umschuldungen ohne Mehrbetrag,
  Forward-Darlehen für Anschlussfinanzierungen (FAQ 2.3/2.4).
- **Zwischenfinanzierungen** bleiben außen vor, wenn (1) die Tilgung aus einem hinreichend sicheren,
  nicht rückzahlbaren Mittelzufluss vereinbart ist, (2) das der internen Kreditwürdigkeitsprüfung
  entspricht und (3) die Laufzeit voraussichtlich höchstens zwei Jahre beträgt (Best Practices).
- **Bausparkombinationen** wie ein Darlehen behandeln; Zuzahlungen gelten als Tilgung (FAQ 2.2,
  13.1, 17.2, 18.3).
- **Förderdarlehen** (§ 2 Abs. 2 Nr. 35 FinStabDEV, soziale Wohnraumförderung): nur im Umfang der
  eigenen Haftung (Zeile 110), Gesamtbetrag nachrichtlich (Zeile 111); die KfW meldet nicht selbst
  (FAQ 21).
- **GbR**: Innen-GbR aus Privatpersonen ist erfasst; Kredit je Gesellschafter (FAQ 31).
- **Bestand**: nach Buchungsstandsprinzip zum Stichtag; Altfälle nicht umdefinieren (RL 2.2).

## 6. Kennzahlen und Begriffe (FinStabDEV § 2, RL 2.2, Best Practices)

| Kennzahl | Definition | Hinweise |
| --- | --- | --- |
| **LTV / LVTV** (Darlehensvolumen-Immobilienwert-Relation) | gesamtes Fremdkapital für die Finanzierung / Marktwert der finanzierten Immobilie | alle dem Darlehensgeber bekannten Fremdfinanzierungen; Vorlasten nicht abziehen (FAQ 5); bei Sanierung Wert nach Maßnahme |
| **Marktwert** | Verkehrswert, notarieller Kaufpreis oder Gutachterwert; im Regelfall der niedrigste | offensichtlich verzerrte Werte nicht verwenden; wertsteigernde Modernisierung berücksichtigen |
| **Beleihungswert** | nach § 22 SolvV (vorläufig oder final) | Kennzeichnung über Codes LTSVCRR.. bzw. LTSVMRK..; maßgeblich für C.2a/C.2b |
| **Beleihungsauslauf** (D.2) | ausstehende Darlehen / Beleihungswert der Sicherheiten | Vorlasten abziehen; eigene Kennzahl, nicht mit LTV verwechseln (FAQ 7) |
| **DSTI** (Schuldendienstfähigkeit) | jährlicher Schuldendienst (Zins + Tilgung, alle Kredite) / Einkommen | bei Tilgungsaussetzung Schuldendienst nach Ende der Aussetzung; endfällige Darlehen nur Zins |
| **DTI** (Gesamtverschuldungs-Einkommens-Relation) | gesamte Verschuldung inkl. neuem Darlehen / Einkommen | als Vielfaches eines Jahreseinkommens |
| **Einkommen** | nachhaltig verfügbares Jahreseinkommen nach Steuern und Sozialabgaben, **vor** Lebenshaltungskosten | Bruttomieteinnahmen einbeziehen, Einmalzahlungen nicht; bei Selbständigen Zähler und Nenner konsistent; fehlt Einkommensbezug der Kreditentscheidung, DSTI/DTI als „n.c.“ (FAQ 9.3) |
| **MTRTY** (Gesamtlaufzeit) | vereinbarte Laufzeit; bei Annuitäten berechnet | Forward-Darlehen ab Bereitstellung (FAQ 14.2) |
| **FIP** (anfängliche Zinsbindung) | Zinsbindungsfrist bei Vergabe | bis 1 Jahr = variabel (FAQ 18.4) |
| **Tilgungsarten** | Annuität, Raten/Tilgung, Tilgungsplan mit Endtilgung, endfällig | Zeilen 150/160/170 in A.0a |
| **Ersterwerber** | Darlehensnehmer ohne früheres Wohnimmobiliendarlehen | bei mehreren Darlehensnehmern: keiner darf vorher eines gehabt haben |
| **Effektivzins (EIR)** | eng definierter Effektivzins (NDER) analog MFI-Zinsstatistik | 0 % als 0.000001 melden |
| **PD / LGD** | nur, wenn intern vorhanden | LGD ≤ 0 als 0.000001 |
| **Ausfall** | Art. 178 CRR | D.1: Bestand und neu ausgefallen, kumulierte Rückflüsse |
| **Lage** | PLZ-Zuordnung zu A-Städten, B-Städten, sonstige Lage | Zuordnungstabelle (bulwiengesa) über NExt anfordern |

Durchschnitte sind **volumengewichtet** (SUMMENPRODUKT-Logik); Darlehen mit fehlenden Werten
fließen nicht ein (FAQ 30.1). Fremdwährung zum EZB-Referenzkurs, Kennzahlen zum Kurs bei Vergabe.

**Datenschutz-Regel** (AV Nr. 13, RL 1.2): Jeder Aggregatwert muss auf mindestens **drei**
Darlehen beruhen, und die zwei größten Einzelwerte dürfen zusammen höchstens **85 %** ausmachen.
Sonst Ausweis unter „n.c.“ bzw. Wegfall der Position; ist gar nichts meldbar: Fehlanzeige.

## 7. Aufbau des Meldeschemas (Meldeschema voll, V1.2)

**Kategorie A** = Gesamtportfolio (Eigennutzung und Buy-to-let), **Kategorie B** = nur Buy-to-let
(gleicher Aufbau, B.0a ohne Zeilen 200/210), **Kategorie C** = Kalibrierung § 48u KWG,
**Kategorie D** = Risikoanalyse nach § 1 FinStabG. Spalten unterscheiden Bestand und Strom (Neugeschäft).

| Tabelle | Inhalt | Klassen / Zeilen |
| --- | --- | --- |
| A.0a | Portfolio-Überblick (Bestand, Neugeschäft) | 100 Darlehen (Betrag, Anzahl); 110/111 Förderdarlehen; 120 grundpfandrechtlich besichert; 130 Ersterwerb; 140 Fremdwährung; 150–170 Tilgungsarten; 200 Eigennutzung; 210 Buy-to-let; 300–320 Lage A/B/sonstig; 400–430 Darlehenshöhe (≤100 T€, bis 300 T€, bis 500 T€, >500 T€); 500 MTRTY; 600 FIP; 700 Alter; 800 PD; 900 LGD; 1000 anfängl. Tilgung; 1100 Restschuldversicherung; 1200 LVTV; 1300 DSTI; 1400 DTI (jeweils Durchschnitt) |
| A.0b | LVTV-Verteilung | ≤50, (50;60], … (100;110], >110 %, n.c.; Spalten: insgesamt, Ersterwerb, A-/B-/sonstige Lage, regelmäßige Tilgung, endfällig |
| A.0c | DSTI-Verteilung | ≤10 % in 10er-Schritten bis >60 %, n.c.; nachrichtlich ≤30 % |
| A.0d | DTI-Verteilung | ≤3, halbe Schritte bis 7, (7;8], (8;9], >9, n.c. |
| A.0e | MTRTY-Verteilung | ≤5 Jahre in 5er-Schritten bis >40, n.c. |
| A.0f | FIP-Verteilung | ≤1, (1;5], (5;10], (10;15], (15;20], >20, n.c. |
| A.0g | Fremdwährungsdarlehen | LVTV, DSTI, DTI, MTRTY, FIP |
| A.0h | Alter der Darlehensnehmer | <35, 35–50, >50, n.c. |
| A.1a–c | LVTV × MTRTY/FIP (alle / regelmäßige Tilgung / endfällig) | inkl. EIR, Marktwerte (Zeile 200 finanzierte Immobilie, 210 Sicherheiten) |
| A.2a–c | DSTI × MTRTY/FIP | DSTI ≤30, (30;40], (40;50], (50;60], >60 %, n.c. |
| A.3 | LVTV × DTI | |
| A.4 | LVTV × DSTI (alle / regelmäßige Tilgung / endfällig) | |
| C.1a/C.1b | Kalibrierung/Überprüfung Bagatellgrenze (§ 48u Abs. 3 Nr. 2 KWG) | ≤50, ≤60, ≤70 T€ |
| C.2a | Kalibrierung Schwellenwerte (§ 48u Abs. 3 Nr. 3, 4 KWG) | nach Beleihungswert; LTLTSV, LVTV, LVTLTSV |
| C.2b | Überprüfung Schwellenwerte | nur bei aktiver BaFin-Beschränkung und Nutzung der Schwellenwertregelung |
| D.1 | Ausgefallene Darlehen, Rückflüsse, PD, Ratingklassen | Bestand und neu ausgefallen |
| D.2 | Beleihungsauslauf-Verteilung des Bestands | ≤50 % … >110 %, n.c. |

Reduzierter Umfang (M3; Versicherer/KVG in M2): nur A.0a/B.0a.

## 8. Technik und Einreichung (TS 1.2.4, NExt-FAQ 1.4)

- **SDMX 2.1, structure-specific XML.** Schemas: `BBK_RREST_V1.0.4-SDMX.xsd`,
  `BBK_RREST_CNFRMTN_V1.0.4-SDMX.xsd`, Codelisten `BBK_CDLST_V2.4.3-SDMX.xsd` u. a.
- **Struktur einer Datei**: SDMX-Header (Message-ID, `Test`, `Prepared`, `Sender/ID` = RIAD-Code
  des Einreichers) → genau ein Header-DataSet (`BBK_RREST_HDR_C`) → Tabellen-DataSets
  (`BBK_RREST_CLLCTN_C`).
- **Header-Attribute**: `RPRTNG_AGNT_CD` (RIAD-Code Meldepflichtiger), `DT_RFRNC` (JJJJMM),
  `APPLCTN="RRE"`, `SRVY_ID="RREST_Q"` oder `"RREST_A"`,
  `SBMSSN_TYP="FULL_REPLACEMENT" | "CHANGE" | "NO_REPORT"`.
- **Einreichungsarten**: `FULL_REPLACEMENT` ersetzt alle Daten der Periode; `CHANGE` nur nach
  vorheriger Vollmeldung; `NO_REPORT` = Fehlanzeige (nur Header-DataSet). DataSet-Aktion `Replace`
  (Standard) oder `Delete`.
- **Dateiname** (max. 100 Zeichen): `RREST.<P|T>.<A|Q>.<RIAD>.<JJJJMMDD>.<MessageID>.<xml|zip>`,
  z. B. `RREST.P.Q.DE12345.20260930.10001.xml`. Bestätigung von Auffälligkeiten:
  `RREST.P.CNFRMTN....`. Eine XML je Datei/ZIP, eine Kombination aus Melder und Periode je Datei.
  Quartals- und Jahresmeldung nicht gemeinsam einreichen (FAQ 30.5).
- **Identifikation** ausschließlich über RIAD-Code, nicht BLZ (FAQ 30.4).
- **Rückmeldungen** nur als XML: dateibezogen (`..._MSG_VLDTN`), stichtagsbezogen
  (`..._RPRT_VLDTN`), Erinnerung (`..._RMNDR`). Erfolgscodes AK0001 (formal korrekt) und AK0002
  (technisch und fachlich korrekt) (FAQ 30.8).
- **Validierung**: technische Regeln (V1.7) und fachliche Regeln (V2.7); fachliche Auffälligkeiten
  per CNFRMTN-Datei bestätigen oder korrigieren. Plausibilisierungsrückfragen kommen seit NExt als
  Excel (`WIFSTAK.P.[A|Q]...`) über das Fachthema „Kommunikation“; Dateinamen nicht ändern.
- **NExt seit 01.07.2026**: keine Parallelphase zum ExtraNet; Inhalt der Meldedatei unverändert, nur
  der Weg. Auch Korrekturen für Altperioden laufen über NExt. Registrierung: mindestens ein User
  Manager „Finanzielle Statistiken“ und je Fachthema („Einreichung von Meldungen“,
  „Kommunikation“) mindestens zwei Nutzer; sonst Abweisung mit `{RIAD}NOTREGISTERED`.
  Dienstleister (z. B. Rechenzentren) müssen sich ebenfalls registrieren. Einreicherwechsel vorab an
  wifsta@bundesbank.de.
- **Fehlanzeige**: frühere Excel-/XML-Vorlage eingestellt; Ersatz ist die „Hilfestellung
  WIFSta-Fehlanzeige“ (V1.0, 12.10.2026).

## 9. Korrekturen (FinStabDEV § 4 Abs. 4, AV Nr. 11, RL 1.9)

- Fehlerhafte Daten unverzüglich korrigieren und neu einreichen, auch wenn die Bundesbank den Fehler
  feststellt.
- Vorläufige Werte (z. B. vorläufiger Beleihungswert) gelten nicht als falsch; Aktualisierung
  freiwillig.
- Die Bundesbank kann Korrekturen für die vergangenen zwölf Monate verlangen: Jahresmelder die
  letzte Jahresmeldung, Quartalsmelder die letzten vier Quartalsmeldungen.

## 10. Typische Fehler (Best Practices, FAQ)

1. Lebenshaltungskosten vom Einkommen abgezogen (Einkommen ist **vor** Aufwendungen).
2. Kredite bei anderen Kreditgebern oder Ratenkredite bei DSTI/DTI vergessen.
3. Vorlasten bei der LTV abgezogen (gehören nur zum Beleihungsauslauf).
4. Wertsteigernde Modernisierung beim Marktwert nicht berücksichtigt oder offensichtlich
   verzerrten Wert ungeprüft übernommen.
5. Zwischenfinanzierung pauschal herausgerechnet, ohne alle drei Bedingungen zu prüfen.
6. Prolongationen oder Forward-Anschlussfinanzierungen als Neugeschäft gemeldet.
7. Private und betriebliche Nutzung bei Selbständigen nicht getrennt.
8. Datenschutzregel (≥ 3 Darlehen, ≤ 85 %) verletzt statt „n.c.“ auszuweisen.
9. Null als Wert gemeldet, wo das System 0.000001 erwartet (Effektivzins, LGD).
10. Quartals- und Jahresmeldung in einer Einreichung oder BLZ statt RIAD-Code verwendet.

## 11. Offene Punkte / Unstimmigkeiten in den Quellen

- NExt-FAQ: Registrierungsfrist für Quartalsmelder im Anhang 30.06.2026, in Abschnitt 5.3 der 31.03.
  (Stichtag ist inzwischen verstrichen, nur noch historisch relevant.)
- TS 1.2.4 nennt für Bestätigungsdateien in Tabelle 2 die Dateiart `CF`, im Text und Beispiel
  `CNFRMTN`. Im Zweifel Beispiel und Validierungsrückmeldung beachten.
- Dieses Kontextdokument beruht auf Zusammenfassungen der PDFs. Exakte Positionsnummern und
  Validierungsregeln immer gegen Meldeschema und Validierungsregel-Excel prüfen.
