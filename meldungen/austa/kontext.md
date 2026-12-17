# AUSTA – Auslandsstatus der Banken (MFIs)

Kontextdokument für ein Gemini Notebook. Stand: **17.12.2026**.
Maßgeblich sind immer die Originaldokumente aus [quellen.md](quellen.md); dieses Dokument
fasst sie zusammen und verweist mit Seitenangaben (z. B. „S. 5.6“) auf die
**Richtlinien zum Auslandsstatus, StatSo 1 Kap. 5, Stand 01.07.2026**.

## 1. Steckbrief

| Merkmal | Inhalt |
| --- | --- |
| Kurzname | AUSTA (Auslandsstatus der Banken) |
| Erhebende Stelle | Deutsche Bundesbank, Bankenstatistik |
| Rechtsgrundlagen | EZB-Verordnung (EU) 2021/379 (EZB/2021/2) und Bundesbank-Anordnung Mitteilung Nr. 8006/2021 (gestützt u. a. auf § 18 BBankG) |
| Meldepflichtige | Inländische MFIs (Banken), Nicht-MFI-Kreditinstitute, inländische Zweigstellen ausländischer Banken; zusätzlich Meldungen für jede Auslandsfiliale (je Sitzland) und jede Auslandstochter |
| Häufigkeit | Monatlich, Stichtag Monatsultimo |
| Einreichungsfrist | Inlandsinstitute: 8. Geschäftstag nach Monatsende. Auslandsfilialen: 15. Geschäftstag. Auslandstöchter: letzter Geschäftstag des Folgemonats (laut Bundesbank-Webseite) |
| Format | XMW-XML (Bundesbank-Basisschema) |
| Einreichungsweg | Seit 01.11.2026 ausschließlich Datei-Upload über **NExt** (ExtraNet abgeschaltet) |
| Vordrucke | R11/R12, R11B/R12B, R21/R22, UR, FW (Inland); R11, R21, UR (Filialen/Töchter) |
| Verwandte Meldungen | BISTA (monatliche Bilanzstatistik, gleiche Buchungsbasis); BIZ-Bankenstatistiken LBS/CBS als Abnehmer |
| Datenweitergabe | Einzelangaben dürfen an die BaFin gehen (Ziffer 7 der Anordnung, § 7 KWG i. V. m. § 18 Satz 5 BBankG) |

## 2. Zweck

Der Auslandsstatus zeigt die Forderungen und Verbindlichkeiten deutscher Banken
gegenüber dem Ausland, gegliedert nach Ländern, Währungen, Sektoren und Fristen.
Die Daten fließen in

- die monetäre Statistik des Eurosystems (Länder- und Währungsaufgliederung nach
  Anhang I Teil 3 der VO 2021/379),
- die Zahlungsbilanz und den Auslandsvermögensstatus Deutschlands,
- die internationalen Bankenstatistiken der BIZ: *Locational Banking Statistics* (Sitzland
  des unmittelbaren Geschäftspartners) und *Consolidated Banking Statistics* (Ultimate-Risk-Sicht),
- die Bankenaufsicht (Länderrisiko, Weitergabe an die BaFin).

## 3. Rechtlicher Rahmen

### 3.1 EZB-Verordnung (EU) 2021/379 (EZB/2021/2)
- Neufassung der MFI-Bilanzstatistik-Verordnung; Art. 5, 8 und 9 gelten seit 01.02.2022.
- Art. 5 Abs. 1: monatliche Bestände (Anhang I Teil 2), Bewertungsanpassungen,
  quartalsweise Länder-, Sektor- und Währungsaufgliederungen (Anhang I Teil 3, Tabellen 2–4).
- Anhang I Teil 2 Abschnitt 5.6: Unterscheidung Inland / übriges Euro-Währungsgebiet / übrige Welt.
- Anhang II Teil 1 Nr. 2: Positionen gegenüber Zweigstellen und Zentralen außerhalb des
  Euroraums gelten als Positionen gegenüber der übrigen Welt.
- Anhang I Teil 6: Erleichterungen für kleine Kreditinstitute.

### 3.2 Bundesbank-Anordnung Mitteilung Nr. 8006/2021
Beschlossen 28.09.2021, veröffentlicht 16.11.2021 (BAnz. 22.11.2021), erste Meldung für
Januar 2022; hebt Mitteilung 8002/2014 zum 01.02.2022 auf. Sofortige Vollziehung angeordnet.

| Ziffer | Inhalt | Grundlage |
| --- | --- | --- |
| 1 | Meldung der Auslandspositionen nach VO 2021/379 nach vorgeschriebenen Meldeschemata | Art. 10 Abs. 2 VO 2021/379 |
| 2 | Geldmarktfonds von Art.-5-Abs.-1-Pflichten befreit | Art. 9 Abs. 4 lit. a |
| 3 | Meldeschemata / Form | Art. 10 Abs. 2 |
| 4 | Quartalsangaben nach Art. 5 Abs. 1 und 2 sind **monatlich** zu melden | Art. 5 |
| 5 | Fristen | Art. 7 Abs. 1 |
| 6a | Zusatzangaben: Länder- und Währungsgliederung, Handelskredite, unwiderrufliche Kreditzusagen, Edelmetall-Lieferansprüche und -verbindlichkeiten, kurzfristige Forderungen und Schuldverschreibungen | § 18 BBankG |
| 6b | Gesonderte Meldung je Sitzland der Auslandsfilialen | § 18 BBankG |
| 6c | Status Ultimate Risk (Aktiva nach Art, Sektor, Land des letztlich haftenden Schuldners) | § 18 BBankG |
| 7 | Weitergabe von Einzelangaben an die BaFin, interne Nutzung | § 7 KWG i. V. m. § 18 Satz 5 BBankG |
| 9 | Sofortige Vollziehung | – |

Fristen laut Anordnung: Ziffern 1, 6a, 6c bis Geschäftsschluss am **8. Geschäftstag**,
Ziffer 6b (Auslandsfilialen) am **15. Geschäftstag** nach Monatsende.

### 3.3 Weitere Grundlagen
- § 18 BBankG (Befugnis der Bundesbank, Statistiken anzuordnen), § 33 BBankG (Veröffentlichung).
- VO (EG) Nr. 2533/98 des Rates (statistische Datenerhebung durch die EZB, Sanktionen).
- Leitlinie (EU) 2021/830 (EZB/2021/11): Weiterleitung der Daten von der Bundesbank an die EZB.

## 4. Meldepflichtige und Befreiungen

**Meldepflichtig** (Anordnung Ziffer 1, Richtlinien S. 5.2, 5.6 f.):
- inländische MFIs (Banken) und Nicht-MFI-Kreditinstitute für ihren **Inlandsteil**
  (das gesamte inländische Geschäft),
- Banken mit **Auslandsfilialen**: je Sitzland eine Filialmeldung, mehrere Filialen im
  selben Land werden zusammengefasst (S. 5.19),
- Banken mit **Auslandstöchtern**: je Tochter (einschließlich deren Zweigstellen) eine eigene
  Meldung (S. 5.23).

Die Bundesbank errechnet daraus einen **konsolidierten Auslandsstatus**; gruppeninterne
Positionen werden dabei aufgerechnet (S. 5.6).

**Befreiungen:**
- Geldmarktfonds: keine Pflichten nach Art. 5 Abs. 1 (Ziffer 2).
- **Status Ultimate Risk (UR)** nur für Banken mit Auslandsaktiva über **500 Mio. €** oder
  mit eigenen Auslandsfilialen/-töchtern. Befreit sind Nicht-MFI-Kreditinstitute,
  Zweigstellen ausländischer Banken und rechtlich selbstständige Banken in ausländischem
  Mehrheitsbesitz (Ziffer 6c; Richtlinien S. 5.5 f.).

## 5. Vordrucke

| Vordruck | Melder | Inhalt |
| --- | --- | --- |
| **R11 / R12** | Inland (R11 auch Filialen/Töchter) | Auslandsaktiva: Forderungen, Wertpapiere, Derivate, Beteiligungen, sonstige Aktiva; nach Ländern, Währungen, Sektoren, Fristen (S. 5.28, 5.37, 5.40) |
| **R11B / R12B** | Inland | Bewertungskorrekturen der Auslandsaktiva im Berichtsmonat (Einzelwertberichtigungen, Marktwertänderungen); **ohne** Wechselkurseffekte (S. 5.13 f., 5.32) |
| **R21 / R22** | Inland (R21 auch Filialen/Töchter) | Auslandspassiva: Einlagen inkl. Spareinlagen, Repos, Derivate, begebene Schuldverschreibungen (S. 5.30, 5.38, 5.41) |
| **UR** | Inland, Filialen, Töchter (bei Pflicht) | Aktiva nach Sitzland des **letztlich haftenden Schuldners** (S. 5.34, 5.39, 5.42) |
| **FW** | Inland | Fremdwährungsaktiva und -passiva gegenüber **Inländern**; gesondert USD, JPY, CHF, GBP, SEK, DKK (S. 5.6, 5.35) |

Die Vordrucke gelten in der Fassung **ab Januar 2022** (Inland) bzw. **ab Dezember 2014**
(Filialen und Töchter).

## 6. Gliederungsmerkmale

### 6.1 Länder
- Maßgeblich ist das **Sitzland des unmittelbaren Geschäftspartners** (S. 5.4), beim UR-Status
  das Land des letztlich haftenden Schuldners.
- Auch Euro-Länder werden einzeln gemeldet.
- Internationale Organisationen gelten als eigene „Länder“; die EZB hat den
  Pseudo-ISO-Code **4F** (Schlüssel 918).
- Länderschlüssel: Verzeichnisse StatSo 1 Kap. 16 (S. 16.14 ff.).

### 6.2 Währungen
- Inlandswährung ist der Euro; Fremdwährungspositionen werden zum EZB-Referenzkurs des
  Meldestichtags in Euro umgerechnet (S. 5.4 f.).
- Beträge in **Tausend Einheiten**; Edelmetallkonten in **Kilogramm**.
- Auf Antrag ist die Meldung von Euro-Einzelwerten möglich, wenn die Umrechnung schriftlich
  zugesagt wird (S. 5.4).

### 6.3 Sektoren (S. 5.2 f.)
Banken; Unternehmen und Privatpersonen; Versicherungen; sonstige Finanzierungsinstitutionen;
Organisationen ohne Erwerbszweck; öffentliche Haushalte. Feinere Zuordnung nach der
**Kundensystematik** (StatSo 2).

### 6.4 Fristen (S. 5.9 ff., 5.12 f.)
Täglich fällig; bis 1 Jahr; über 1 bis 2 Jahre; über 2 Jahre bzw. über 5 Jahre (je nach Position).

## 7. Ausgewählte Positionen

| Position | Bezeichnung |
| --- | --- |
| 010 | Noten und Münzen |
| 100 | Summe der Auslandsaktiva |
| 123 | Forderungen an Ausländer |
| 124 | Schatzwechsel |
| 125–127 | Geldmarktpapiere |
| 129–140 | Wertpapiere |
| 141 | Beteiligungen |
| 143 | Sonstige Aktiva |
| 206 | Auslandswechsel |
| 217–220, 236 | Derivate |
| 221 | Edelmetallkonten |
| 224 | Handelskredite |
| 300 | Summe der Auslandspassiva |
| 417 | Begebene Schuldverschreibungen |
| 500–515 | Anlage FW: Aktiva gegenüber Inländern |
| 600–707 | Anlage FW: Passiva gegenüber Inländern (inkl. begebene Schuldverschreibungen) |

Die vollständige Positionsliste steht in den Vordrucken (XLSX) und in den Richtlinien
(S. 5.7–5.20, Vordruckteil S. 5.27–5.42). Positionsnummern immer dort verifizieren.

## 8. Begriffe und Ausweisregeln

- **Ausländer**: Personen und Unternehmen mit gewöhnlichem Aufenthalt, Hauptniederlassung
  oder Sitz im Ausland (S. 5.2).
- **Ultimate Risk**: Zuordnung einer Forderung zum Land des letztlich haftenden Schuldners
  (z. B. Garantiegeber, Mutter einer Filiale), um das Länderrisiko abzubilden (S. 5.5 f.).
- **Gruppenangehörige Banken**: deutsche Zentrale, eigene Auslandsfilialen und ausländische
  Bankentöchter; seit Dezember 2014 auch inländische Bankentöchter (S. 5.15 f.).
- **Buchungsbasis**: dieselben Bücher wie die monatliche Bilanzstatistik (BISTA) (S. 5.4).
- **Wertpapiere**: Eigenbestände ausländischer Emittenten. Nicht börsenfähige
  Schuldverschreibungen zählen zu den Forderungen (S. 5.8). Zurückgekaufte eigene Emissionen
  erscheinen in der Spalte „Aktiva gegenüber Deutschland“. Bestände brutto vor Leerverkäufen
  (S. 5.12, 5.16 f.).
- **Derivate**: Handelsbestand mit positivem (Aktiva) bzw. negativem (Passiva) Marktwert,
  brutto ohne Aufrechnung, aufgeteilt nach Währungen (S. 5.11, 5.15 f.).
- **Treuhandgeschäfte**: nicht einzubeziehen (S. 5.7, 5.15).
- **Betriebskapital** an Auslandszweigstellen: gesondert auszuweisen (S. 5.8, 5.15).
- **Filialmeldungen**: Forderungen zwischen Filialen in verschiedenen Sitzländern brutto,
  nicht saldiert (S. 5.19).
- **Tochtermeldungen**: Eigenkapitalanteile der Mutter nicht einbeziehen (S. 5.25).

## 9. Einreichung über NExt (seit 01.11.2026)

- **Kein Parallelbetrieb**: Ab 01.11.2026 alle AUSTA-Meldungen, auch Korrekturen für
  frühere Termine, nur über NExt. Der Meldetermin September 2026 lief noch über ExtraNet
  (bis 31.10.2026).
- **Dateiname**: `AUSTA.P.M.<RIAD-Code>.<JJJJMMTT>.<Message-ID>.xml` oder `.zip`
  (`P` = Produktion, `T` = Test; `M` = Monatsmeldung; 7-stelliger RIAD-Code der Bank,
  Filiale oder Tochter; Message-ID optional). Nicht konforme Dateien werden abgewiesen.
- **Dateiinhalt unverändert**: XML-Schema bleibt; in der XML-Datei steht weiter die BLZ,
  nicht der RIAD-Code.
- **Vollständige Meldungen**: Auch Korrekturen immer mit allen Vordrucken einreichen;
  fehlende Vordrucke werden sonst gelöscht.
- **Rückmeldungen**: Schemaprüfung sofort beim Upload; bei Abweisung E-Mail mit Link zum
  Fehlerprotokoll unter „Bereitstellungen“. Die PDF-Annahmebestätigung entfällt.
- **Rückfragen** der Bundesbank: als Excel-Datei in NExt, ausgefüllt wieder hochladen
  (Dokument „Bearbeitung von Rückfragen in NExt“).
- **Berechtigungen**: User Manager (Unterschrift zweier Vertretungsberechtigter), Fachthemen
  „Einreichung von Meldungen“ und „Kommunikation“ für Auslandsstatus der Banken.
- **Tests**: jederzeit in der Testumgebung möglich (nur technische Prüfungen).

## 10. Plausibilisierung

- Formalprüfungen: XLSX „Formalprüfungen zum Auslandsstatus“ (Stand 01.01.2022).
- Typische Abstimmungen (eigene fachliche Einordnung, nicht aus den Bundesbank-Dokumenten): Summen Auslandsaktiva/-passiva gegen BISTA-Positionen gegenüber
  Ausländern; Bestandsveränderung = Transaktionen + Bewertungskorrekturen (R11B/R12B) +
  Wechselkurseffekte; UR-Summen gegen Auslandsaktiva.

## 11. Historie

| Zeitpunkt | Änderung |
| --- | --- |
| Dez. 2010 | BilMoG-Positionen ergänzt (RS 46/2010) |
| Dez. 2014 | Neue Anordnung 8002/2014 (RS 30/2014), Kreis der gruppenangehörigen Banken erweitert, Vordrucke Filialen/Töchter neu |
| Jan. 2022 | Neufassung nach VO 2021/379 und Anordnung 8006/2021 (RS 81/2021), neue Inlandsvordrucke |
| 01.07.2026 | Aktuelle Fassung der Richtlinien (StatSo 1 Kap. 5) und Verzeichnisse |
| 01.11.2026 | Einreichung nur noch über NExt, neue Dateinamenskonvention mit RIAD-Code |

## 12. Häufige Fragen (Beispiele für das Notebook)

- *Muss eine Bank mit 300 Mio. € Auslandsaktiva und ohne Auslandsfilialen den UR-Status melden?*
  Nein, die Schwelle liegt bei 500 Mio. € (Ziffer 6c).
- *Wohin gehört eine Forderung an die EZB?* Internationale Organisation mit Pseudo-Code 4F,
  Schlüssel 918.
- *Werden Treuhandkredite an Ausländer gemeldet?* Nein (S. 5.7).
- *Bis wann ist die Märzmeldung einer Auslandsfiliale fällig?* Am 15. Geschäftstag im April.
- *Wie heißt die Datei für die Meldung Oktober 2026?*
  `AUSTA.P.M.<RIAD>.20261031.<optional>.xml` (Annahme: Meldeperiode = Monatsultimo im Format JJJJMMTT; im FAQ der Bundesbank prüfen).
