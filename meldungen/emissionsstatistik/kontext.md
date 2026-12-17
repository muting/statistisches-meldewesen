---
meldung: Emissionsstatistik über Schuldverschreibungen
kurzname: EMISO
herausgeber: Deutsche Bundesbank (Bankenstatistik)
stand_richtlinien: 2026-07-01 (Statistische Sonderveröffentlichung 1, Kap. 9)
stand_xml: 2019-06-26 (gültig ab Berichtsmonat Oktober 2019)
stand_faq: 2021-12-17
recherche: 2026-12-17
---

# Emissionsstatistik über Schuldverschreibungen – Fachkontext

Dieses Dokument ist die Wissensbasis für ein Gemini Notebook zur Emissionsstatistik.
Seitenangaben „S. 9.x“ beziehen sich auf die Richtlinien (SoVö 1, Kap. 9, Stand Juli 2026),
„FAQ Nr. x“ auf die FAQ vom 17.12.2021. Quellen mit Links: siehe [quellen.md](quellen.md).

## 1. Zweck und Einordnung

- Monatliche Statistik der Deutschen Bundesbank über **Absatz, Tilgung und Umlauf** der von inländischen Banken (MFIs) begebenen **Schuldverschreibungen** sowie deren **Ausstattungsmerkmale** (Einzelwertpapierbasis).
- Geldpolitische Statistik des ESZB, keine Aufsichtsmeldung (keine BaFin-/EBA-Zuständigkeit).
- Die Daten fließen über die Bundesbank in die **Wertpapieremissionsstatistik der EZB** und in die **Zentrale Wertpapierdatenbank (CSDB)** ein (Leitlinie (EU) 2022/971).
- Abstimmung mit der **Monatlichen Bilanzstatistik (BISTA)**: jedes Papier wird einer BISTA-Position zugeordnet (Schlüssel „BISTA“, siehe Abschnitt 9).
- Emissionen von Nichtbanken (außer Commercial Paper, s. u.) und Aktienemissionen sind **nicht** Gegenstand dieser Meldung; die Bundesbank erstellt diese Teile der Emissionsstatistiken aus anderen Quellen (Annahme, nicht in den Richtlinien geregelt).

## 2. Rechtsgrundlagen (Kurzfassung)

| Ebene | Rechtsakt | Rolle |
| --- | --- | --- |
| National | § 18 BBankG | Befugnis der Bundesbank zur Anordnung statistischer Erhebungen |
| National | Anordnung Mitteilung Nr. 8002/2012 vom 26.06.2012 (BAnz. 11.07.2012) | Begründet die Meldepflicht der inländischen MFIs; Text in Richtlinien S. 9.29–9.32 |
| EU | Art. 5 ESZB-Satzung; VO (EG) Nr. 2533/98 | Allgemeine Statistikbefugnis der EZB / NZBen |
| EU | Leitlinie (EU) 2022/971 (EZB/2022/25) | Pflichten der Bundesbank gegenüber der EZB (CSDB, Emissionsstatistik); ersetzt Leitlinie (EU) 2021/834 und EZB/2012/21 |
| EU | VO (EU) 2021/379 (EZB/2021/2) | MFI-Bilanzstatistik; Konsistenz mit BISTA |

Hinweis: Die Anordnung von 2012 verweist noch auf inzwischen ersetzte EZB-Rechtsakte (VO 25/2009, Leitlinien EZB/2007/9, EZB/2002/7). Sie bleibt dennoch die geltende nationale Grundlage.

## 3. Meldepflichtige

- **Inländische MFIs (Banken)**, die Schuldverschreibungen begeben haben (S. 9.2, 9.30). „Banken“ und „MFIs“ werden synonym verwendet.
- Keine Fehlanzeige erforderlich, wenn keine Emissionen im Umlauf sind (FAQ Nr. 1).
- Bei Fusionen meldet das übernehmende Institut Emittentendaten und die übernommenen Papiere in seiner Bestandsmeldung; Stammdaten müssen nicht geändert werden (FAQ Nr. 5).
- Aufbewahrungsfrist der Meldeunterlagen: fünf Jahre (FAQ Nr. 6).

## 4. Erfassungsbereich

**Meldepflichtig (S. 9.2, 9.6 f.):**
- Börsenfähige **Inhaberschuldverschreibungen** (§ 793 BGB), einschließlich strukturierter Produkte (Zertifikate, Optionsscheine, Aktien-, Wandel-, Optionsanleihen, Credit Linked Notes).
- **Namensschuldverschreibungen**, einschließlich Namenspfandbriefe.
- **Pfandbriefe** (Hypotheken-, Schiffs-, Flugzeug-, Öffentliche Pfandbriefe).
- Börsenfähige **Genuss-Scheine** (auch für Mitarbeiter).
- **Commercial Paper**, die MFIs für **inländische Nichtbanken** (ohne öffentliche Hand) platzieren (Vordruck 10375).
- Gedeckte Schuldverschreibungen für den **Eigengebrauch** („own use“, Art. 138 Leitlinie (EU) 2015/510) zählen zu Absatz und Umlauf (S. 9.15 f., FAQ Nr. 38).

**Nicht meldepflichtig:**
- Namensschuldverschreibungen zur Sicherung eines Globaldarlehens (S. 9.2).
- Sparbriefe, Namens-Sparschuldverschreibungen, andere kleingestückelte Namenspapiere (S. 9.2).
- Schuldscheindarlehen (FAQ Nr. 2).

## 5. Meldebestandteile (Vordrucke)

| Vordruck | Inhalt | Kürzel Dateiname | Frist |
| --- | --- | --- | --- |
| 10370 | Emittentendaten | `emi` | spätestens mit der ersten Emission; Änderungen bis 5. Geschäftstag des Folgemonats |
| 10371 | Wertpapierstammdaten Inhaberschuldverschreibungen | `ihs_st` | bis 5. Geschäftstag des Monats nach Laufzeitbeginn |
| 10372 | Wertpapierstammdaten Namensschuldverschreibungen | `np_st` | wie 10371 |
| 10373 | Monatliche Bestands-/Transaktionsdaten Inhaberschuldverschreibungen | `ihs_mo` | 5. Geschäftstag des Folgemonats |
| 10374 | Monatliche Bestands-/Transaktionsdaten Namensschuldverschreibungen | `np_mo` | 5. Geschäftstag des Folgemonats |
| 10375 | Commercial Paper inländischer Nichtbanken | `cp` | 5. Geschäftstag des Folgemonats |

Geschäftstage: nur bundesweite Feiertage zählen (S. 9.5, 9.14, 9.18). Korrekturen unverzüglich.

### 5.1 Emittentendaten (10370), S. 9.4
Name, Anschrift, BLZ, BIC, Emittentenklassifizierung, Konzern (Name, Sitzland, BIC), Emittentenrating, Ansprechperson.
Ratingänderung des Emittenten → nur Änderungsmeldung der Emittentendaten (FAQ Nr. 31).

### 5.2 Wertpapierstammdaten (10371/10372), S. 9.6–9.13
- **Kennzeichnung:** ISIN oder interne Kennnummer, Wertpapierart, Bezeichnung.
- **Emissionsdaten:** Notierungsart (Prozent/Stück), Emissionsbetrag, Währung, Emissionskurs, Aufstockungen, kleinste übertragbare Einheit, Poolfaktor.
- **Laufzeit:** Laufzeitbeginn, Art der Rückzahlung, Rückzahlungstermine und -kurse, Kündigungstermine.
- **Verzinsung:** Zinsart, Zinsperiode, Zinstermine, Zinssätze, Zinswährung, Zinsreferenz.
- **Zusatzangaben:** Börsennotierung, Nachrangigkeit, Zertifikatetyp, Basiswert, ISIN des Basiswerts, Knock-out, Staatsgarantie, Privatplatzierung, Deckung, BISTA-Klassifizierung, Rating.
- Namenspapiere (10372) haben einen reduzierten Attributsatz (u. a. ohne Knock-out, Staatsgarantie, Privatplatzierung). Pflicht sind dort nur erster Zinssatz/-termin und letzter Rückzahlungstermin (FAQ Nr. 3).

### 5.3 Monatliche Bestands- und Transaktionsdaten (10373/10374), S. 9.14–9.17
Je Papier: **Brutto-Absatz** (mit Verkaufskurs), **Tilgung** (mit Tilgungskurs), **Umlauf** (mit Ultimokurs), **Eigenbestand** (nur Inhaberpapiere).
Meldung jeden Monat für jedes Papier, auch ohne Veränderung (FAQ Nr. 36).

### 5.4 Commercial Paper (10375), S. 9.18 f.
Getrennt nach Euro und Fremdwährung: Gesamtumfang der Programme, Brutto-Absatz, Tilgung, Umlauf nach Emittentengruppen und Restlaufzeiten. Fremdwährung zum EZB-Referenzkurs am Monatsultimo. Korrekturen immer als Vollmeldung (FAQ Nr. 53).

## 6. Definitionen

| Begriff | Definition |
| --- | --- |
| Brutto-Absatz | Erstmalige Verkäufe im Berichtsmonat; nicht der Wiederverkauf zurückerworbener Stücke. Abgesetzt, sobald der Erwerbspreis gezahlt bzw. das Konto des Erwerbers belastet ist (S. 9.15). |
| Tilgung | Endgültig aus dem Verkehr gezogene Papiere; ausgeloste/gekündigte, aber nicht eingelöste Papiere zählen nicht (S. 9.16). |
| Umlauf | Kumulierte Brutto-Absätze abzüglich Tilgungen bis zum Berichtsmonat (S. 9.16). |
| Eigenbestand | Zurückgekaufte eigene Papiere; Teil des Umlaufs (S. 9.16). |
| Netto-Absatz | In den Richtlinien nicht definiert; analytisch Brutto-Absatz minus Tilgung (Ableitung). |
| Emissionskurs | Festgelegter Erstkurs; Verkaufskurs = tatsächlich erzielter Kurs (FAQ Nr. 16). |

## 7. Bewertung und Kurse

- Emissionsbetrag ohne Zinsen und ohne Kursauf-/-abschläge; Nullkupon: Nominalbetrag, abgezinste Papiere: Rückzahlungsbetrag (S. 9.7, FAQ Nr. 32, 48).
- **Ultimokurs** = Börsenkurs; fehlt dieser, Bewertungskurs der Bilanzstatistik; bei Nullkupons aufgelaufene Zinsen im Kurs (S. 9.16 f.).
- Ersatzwerte: `100` (prozentnotierte Namenspapiere ohne Kurs), `geschätzt`, `faellig` (vollständig getilgt), `nicht abgesetzt` (S. 9.17, FAQ Nr. 37, 39).
- Tilgungskurs ohne aktuellen Börsenkurs: zuletzt verfügbarer Kurs (FAQ Nr. 40).
- Zusammenfassung mehrerer Absätze nur bei gleichem Kurs; bei strukturierten Produkten mit betragsgewichtetem Durchschnittskurs zulässig (FAQ Nr. 35).

## 8. Sonderfälle (Auswahl)

| Fall | Behandlung | Quelle |
| --- | --- | --- |
| Restanten nach Endfälligkeit | bleiben meldepflichtig bis zur tatsächlichen Tilgung | FAQ 4 |
| Storno einer ganzen Emission | Stornomeldung Stammdaten nur mit ISIN; Tilgung bei Laufzeitende ist kein Storno | FAQ 7 |
| Optionsscheine | Tilgungsmonat = Monat des Ausübungstags | FAQ 41 |
| Bail-in | Tilgung mit Kurs 0, Erläuterung im Bemerkungsfeld | FAQ 42 |
| Ausfall Credit Linked Note | Tilgung mit Kurs 0 | FAQ 44 |
| Nachträgliche Heraufschreibung | negative Tilgung | FAQ 43 |
| Wechsel der internen Kennnummer | keine Tilgung unter alter Nummer; Umlauf unter neuer, alte als Bemerkung | FAQ 45 |
| Pfandbriefe in Treuhänderverwahrung | als Tilgung buchen, bei Rückführung verringern | FAQ 46 |
| Floater | Erstmeldung nur bekannte Sätze (keine 0); weitere per Änderungsmeldung; Zinswährung und -referenz Pflicht | FAQ 18, 33; S. 9.10 |
| Inflationsindexierte Papiere | Zinsreferenz HVPI, Basiswert Index | FAQ 34 |
| CoCo-Bonds | als Wandelschuldverschreibung | FAQ 11 |
| Index-Anleihen | Zertifikat, Typ Index/Partizipation | FAQ 12 |
| Knock-out-/Hebelprodukte | Optionsschein, unabhängig vom Namen „Zertifikat“ | FAQ 9, 23 |
| Körbe als Basiswert | nach Wertpapierart der Bestandteile; gemischt = „sonstige“; Indizes/Futures haben Vorrang | FAQ 24; S. 9.12 f. |
| Staatsgarantie | nur SoFFin-Garantie, nicht Gewährträgerhaftung | FAQ 26 |
| Abtretungen (BISTA) | keine Änderungsmeldung nötig | FAQ 27 |
| Zertifikate/Optionsscheine seit 01/2020 | Verzinsung und Rückzahlung lt. Prospekt, nicht pauschal „sonstige“ | RS 41/2019 |
| Doppelwährungsanleihen | ausgenommen von der Emissionswährungsregel | S. 9.17 |

## 9. Schlüsseltabellen (XML-Format ab 10/2019)

- **Wertpapierart (WP_ART):** Hypothekenpfandbrief, Schiffspfandbrief, Flugzeugpfandbrief, Öffentlicher Pfandbrief; Commercial Paper, Certificate of Deposit, sonstiges Geldmarktpapier; Zertifikat, Optionsschein, Aktienanleihe, Wandelschuldverschreibung, Optionsanleihe, Credit Linked Note, strukturierte Anleihe; sonstige Schuldverschreibung; Genuss-Schein.
- **Art der Rückzahlung (RZ_ART):** gesamtfällig, Ratentilgung, Annuitätentilgung, Tilgungswahlrecht, Umtausch, Poolfaktor, sonstige.
- **Zinsart (ZINSART):** fest, variabel, inflation, stufe, nullkupon, sonstige.
- **Zinsperiode:** keine, jährlich, halbjährlich, vierteljährlich, monatlich, unregelmäßig.
- **Zinsreferenz (ZINSREF):** EONIA, €STR, HVPI, EURIBOR (1W–12M), LIBOR Euro, Referenzsätze GBP/USD/CHF/JPY/andere, Wechselkurs, Dividendenzahlung, sonstige.
- **Zertifikatetyp:** Kapitalschutz, Discount, Express, Bonus, Index/Partizipation, Outperformance, Sprint, Basket, sonstiges.
- **Basiswert:** Index, Aktien, Fonds, Renten, Rohstoffe (inkl. Edelmetalle), Währungen, Zinssätze, Futures, sonstige.
- **Deckung:** Wohn-, Gewerbe-, gemischte Immobilien; Schiff; Flugzeug; Kommunalkredite DE; sonstige Kredite DE; Forderungen gegen staatliche Stellen nach Ländern.
- **BISTA-Klassifizierung:**
  - `F1 100/01` börsenfähige, nicht nachrangige IHS bis 1 Jahr
  - `F1 100/02` dto. über 1 bis 2 Jahre
  - `F1 100/03` dto. über 2 Jahre
  - `HV21 242` treuhänderisch begebene Wertpapiere
  - `HV21 280` nachrangige Verbindlichkeiten
  - `HV21 290` Genussrechtskapital
  - `HV22 219` Namensschuldverschreibungen an Banken
  - `HV22 229` Namensschuldverschreibungen an Nichtbanken
- **Emittentenklassifizierung:** Großbank, Regionalbank, Zweigstelle ausländischer Bank; Dekabank, Landesbank, öffentlich-rechtliche Sparkasse, freie Sparkasse; Kreditgenossenschaft; private Hypothekenbank, öffentlich-rechtliche Grundkreditanstalt; private/öffentliche Bank mit Sonderaufgaben; private/öffentliche Bausparkasse.
- **Ratingagenturen:** Moody's, Fitch, S&P, DBRS, Sonstige (mit Name). Format „Langfrist / Kurzfrist“, z. B. „A+ / F1+“ (FAQ 29 f.).

Die exakten Codewerte stehen in der XML-Formatbeschreibung 10/2019 und im XSD `BbkXmwEmiso`.

## 10. Meldeweg und Format

- Einreichung **elektronisch im XML-Format** (XMW, Schema `BbkXmwEmiso` + `BbkXmwBasis`), Wurzelelement `LIEFERUNG-EMISO`, genau eine `MELDUNG` und ein Formulartyp je Datei; Zeichensatz ISO-8859-1.
- Kanal: Bundesbank-**ExtraNet**, schrittweise abgelöst durch **NExt** (RS 69/2024: Arbeitsgebiet „Finanzielle Statistiken“, Umstellung voraussichtlich Q4 2025 bis Q3 2026; Neuregistrierung und User Manager nötig). Institute mit höchstens fünf umlaufenden Schuldverschreibungen können das **Allgemeine Meldeportal Statistik (AMS)** nutzen (S. 9.3).
- **Dateiname:** `emiso_<yyyymm>_<blz>_<kb>_<ma>.xml` mit `kb` ∈ {emi, ihs_st, np_st, ihs_mo, np_mo, cp} und Meldeart `ma` ∈ {e = Erst, a = Änderung, k = Korrektur, s = Storno}; Sammeldatei `emiso_<yyyymm>_<blz>.zip`; Testdateien mit Präfix `TEST_`; Zusätze nur mit `_` vor `.xml` (FAQ 55).
- **Meldearten:** Stammdaten: Erst-, Änderungs-, Korrektur-, Stornomeldung. Monatsdaten: nur Erst- oder Korrekturmeldung (Teil- oder Vollkorrektur). **Achtung:** Eine Korrektur mit nur einem Papier ersetzt den gesamten Monat, sofern nicht als Teilkorrektur gekennzeichnet (FAQ 52).
- Korrekturen erfolgen durch Neumeldung, nicht durch Gegenbuchung (S. 9.14).
- Validierungsregeln: Datei muss gegen das XSD validieren; Elementreihenfolge beachten; entfallende optionale Elemente ganz weglassen (keine leeren Tags); Umlauf und Eigenbestand immer füllen (ggf. „0“).
- Stammdaten dürfen vor Laufzeitbeginn eingereicht werden; als Berichtsmonat dann den Vormonat angeben (FAQ 54).

## 11. Typische Prüffragen für das Notebook

1. Ist ein Papier meldepflichtig? → Abschnitt 4 (Emittent inländisches MFI? Schuldverschreibung? Ausnahme Sparbrief/Schuldschein?).
2. Welche Wertpapierart/BISTA-Position? → Abschnitt 9 und FAQ 9–15.
3. Wie wird ein Ereignis im Monat gebucht (Absatz, Tilgung, Storno, Bail-in)? → Abschnitte 6 und 8.
4. Welcher Kurs ist zu melden? → Abschnitt 7.
5. Wie heißt die Datei, welche Meldeart? → Abschnitt 10.
