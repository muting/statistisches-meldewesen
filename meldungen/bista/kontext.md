---
meldung: BISTA – Monatliche Bilanzstatistik
herausgeber: Deutsche Bundesbank (Erhebung), EZB (europäische Rechtsgrundlage)
stand_recherche: 2026-12-17
richtlinien_stand: 2026-07-01 (Statistische Sonderveröffentlichung 1, Kapitel 3)
meldeschemata_stand: gültig ab Oktober 2024 (Excel vom 22.11.2024)
---

# BISTA – Monatliche Bilanzstatistik: Fachkontext

> Dieser Text fasst die offiziellen Dokumente zusammen. Verbindlich sind immer die Originale, die in
> [`quellen.md`](quellen.md) verlinkt sind. Positionsnummern und Details sind aus den Richtlinien
> (Stand 01.07.2026) übernommen und vor einer Verwendung im Melde­prozess am Original zu prüfen.

## 1. Steckbrief

| Merkmal | Inhalt |
| --- | --- |
| Name | Monatliche Bilanzstatistik (BISTA), im XML-Format „BSM“ (Bankenstatistik monatlich) |
| Erhebende Stelle | Deutsche Bundesbank, Zentralbereich Statistik |
| Europäischer Rahmen | EZB-Statistik über Bilanzpositionen der MFIs („BSI-Statistik“) |
| Zweck | Umfassendste Erhebung des Bankgeschäfts in Deutschland: Geldmengen- und Kreditaggregate für die Geldpolitik des Eurosystems, Basis der Mindestreserve, nationale Analyse und Bankenaufsicht |
| Inhalt | Aktiva und Passiva des **Inlandsteils** (Hauptsitz und alle inländischen Zweigstellen) nach dem **Stand der Bücher am Monatsende**, untergliedert nach Arten, Fristen, Sektoren, Ländern/Währungsgebieten, plus Bewertungskorrekturen und Verbriefungen |
| Meldepflichtige | In Deutschland ansässige MFIs (Banken inkl. E-Geld-Institute, Bausparkassen) und Nicht-MFI-Kreditinstitute, jeweils inkl. inländischer Zweigstellen ausländischer Institute; Geldmarktfonds ausgenommen |
| Frequenz | Monatlich (Stichtag: letzter Kalendertag des Monats) |
| Frist | Geschäftsschluss des **6. Geschäftstags** nach Ende des Berichtsmonats |
| Format | XML (XMW, spezielles Schema `bbk-xmw-bsm-01-2022`) |
| Einreichungsweg | Seit 01.11.2026 ausschließlich über das Bundesbank-Portal **NExt** (vorher ExtraNet) |
| Einheit | Tausend Euro (Fremdwährungen zum ESZB-Referenzkurs des Stichtags umgerechnet) |
| Aufsichtliche Doppelfunktion | Die BISTA-Meldung gilt nach § 4 Abs. 2 FinaRisikoV zugleich als **Vermögensstatus** (KWG-Finanzinformation) |
| Schwesterstatistiken | Auslandsstatus (AUSTA, Kapitel 5), Kreditnehmerstatistik (Kapitel 4), MFI-Zinsstatistik (ZISTA, Kapitel 7) |

## 2. Rechtsgrundlagen (Hierarchie)

1. **Verordnung (EG) Nr. 2533/98 des Rates** über die Erfassung statistischer Daten durch die EZB – Ermächtigungsgrundlage der EZB.
2. **Verordnung (EU) 2021/379 der EZB (EZB/2021/2)** vom 22.01.2021 über Bilanzpositionen von Kreditinstituten und des Sektors der monetären Finanzinstitute (Neufassung). Ersetzt die Verordnung (EU) Nr. 1071/2013 (EZB/2013/33). Neue Anforderungen gelten seit Referenzmonat **Januar 2022**. Kern-Rechtsgrundlage der BISTA.
3. **Verordnung (EU) 2021/378 der EZB (EZB/2021/1)** über die Mindestreserven – die BISTA liefert die Mindestreservebasis.
4. **Leitlinie (EU) 2021/830 der EZB (EZB/2021/11)** zu Bilanz- und Zinsstatistik der MFIs – richtet sich an die nationalen Zentralbanken (Weiterleitung an die EZB), nicht direkt an Banken.
5. **§ 18 Bundesbankgesetz (BBankG)** – nationale Ermächtigung für zusätzliche, über die EZB-Verordnung hinausgehende Angaben.
6. **Anordnung der Bundesbank, Mitteilung Nr. 8005/2021** vom 28.09.2021 (BAnz. 22.11.2021): ordnet die neue monatliche Bilanzstatistik für MFIs an, ausgeweitet auf Nicht-MFI-Kreditinstitute; erstmals für Januar 2022; widerruft Mitteilung Nr. 8002/2014 zum 01.02.2022; sofort vollziehbar.
7. **Verordnung (EU) 2022/1917 der EZB (EZB/2022/31)** – harmonisiertes Verfahren bei Verstößen gegen statistische Berichtspflichten (Sanktionen).
8. **Finanz- und Risikotragfähigkeitsinformationenverordnung (FinaRisikoV) § 4** – BISTA-Melder erfüllen damit die Pflicht zum Vermögensstatus; übrige Institute melden das Formular STFDI.
9. Mitgeltend: Verordnung (EU) Nr. 549/2013 (ESVG 2010) für Sektor- und Begriffsabgrenzungen.

**Rolle der BaFin:** Die BaFin erhebt die BISTA nicht selbst. Sie nutzt die Daten über die FinaRisikoV (Vermögensstatus) im Rahmen der gemeinsamen Aufsicht mit der Bundesbank. Eine eigene BaFin-Richtlinie zur BISTA gibt es nicht.

**Rolle der EBA:** Die BISTA ist eine **Zentralbankstatistik** (ESZB/EZB), kein EBA-Aufsichtsmeldewesen (ITS/DPM wie FINREP/COREP). Überschneidungen mit FINREP bestehen inhaltlich (Bilanz), nicht rechtlich.

## 3. Kreis der Meldepflichtigen und Erleichterungen

Drei Meldergruppen mit jeweils eigenem Satz an Meldeschemata (siehe „Verzeichnis der Meldungen“ in den Richtlinien, S. 3.81):

1. **Banken (MFIs)** einschließlich E-Geld-Institute mit MFI-Status
2. **Bausparkassen (MFIs)** – melden angepasste Schemata (z. B. „A1-BAUSP“) nach den *Ergänzenden Richtlinien für Bausparkassen* (S. 3.77 ff.); im XML weiterhin „LIEFERUNG-BAUSP“
3. **Nicht-MFI-Kreditinstitute** – seit 2022 einbezogen (Kreditinstitute ohne MFI-Status; Branchenschlüssel 64Z)

Ausnahmen/Erleichterungen (Auswahl):
- **Geldmarktfonds** sind von der BISTA ausgenommen (eigene Statistik über Investmentvermögen).
- **Fiktives Cash Pooling (Notional Cash Pooling)**: Meldeschemata M1, M1B, M2 nur bei Überschreiten eines Schwellenwerts von **500 Mio. Euro**; die Kennziffer in Position 523 (Werte 1–4) steuert, ob gemeldet wird oder eine temporäre Ausnahme gilt.
- MFIs mit Zweigstellen in mehreren Bundesländern liefern zusätzlich **vierteljährliche Regionalmeldungen**.

## 4. Meldetermine (Frist für Banken mit Sitz in Deutschland)

Fristregel: 6. Geschäftstag nach Monatsultimo. Bundeseinheitliche Feiertage, Heiligabend, Silvester und Wochenenden sind berücksichtigt, regionale Feiertage nicht.

| Berichtsmonat | Einreichungsfrist |
| --- | --- |
| Nov 2026 | 08.12.2026 |
| Dez 2026 | 11.01.2027 |
| Jan 2027 | 08.02.2027 |
| Feb 2027 | 08.03.2027 |
| Mär 2027 | 08.04.2027 |
| Apr 2027 | 11.05.2027 |
| Mai 2027 | 08.06.2027 |
| Jun 2027 | 08.07.2027 |
| Jul 2027 | 09.08.2027 |
| Aug 2027 | 08.09.2027 |
| Sep 2027 | 08.10.2027 |
| Okt 2027 | 08.11.2027 |
| Nov 2027 | 08.12.2027 |
| Dez 2027 | 10.01.2028 |

Quelle: Bundesbank-Seite „Monatliche Bilanzstatistik“, abgerufen Dezember 2026.

## 5. Aufbau der Meldung

### 5.1 Hauptvordruck

| Vordruck | Inhalt | Stand |
| --- | --- | --- |
| HV11 | Blatt 1 – Aktiva | 01.01.2022 |
| HV12 | Blatt 2 – Zusatzangaben zu den Aktiva | 01.01.2022 |
| HV21 | Blatt 3 – Passiva | 01.10.2024 |
| HV22 | Blatt 4 – Zusatzangaben zu den Passiva | 01.10.2024 |

### 5.2 Anlagen (Untergliederungen)

| Anlage | Inhalt |
| --- | --- |
| A1 | Forderungen an Banken (MFIs) |
| A2 | Verbindlichkeiten gegenüber Banken (MFIs) |
| A3 | Verbindlichkeiten gegenüber Banken – übertragbare Verbindlichkeiten |
| B1 | Forderungen an Nichtbanken (Nicht-MFIs) |
| B3 | Forderungen an Nichtbanken in anderen Euro-Mitgliedsländern |
| B4 | Forderungen an Privatpersonen nach Kreditarten |
| B6 | Forderungen nach Ursprungs-, Restlaufzeit und Zinsanpassung (Stand 10/2024) |
| B7 | Revolvierende Kredite, Überziehungskredite und Kreditkartenkredite |
| BA | Forderungen an Nichtbanken – erweiterte Laufzeituntergliederung |
| C1 | Verbindlichkeiten gegenüber Nichtbanken (ohne Spareinlagen) |
| C2 | Zusatzangaben zu C1 – Treuhandkredite, nachrangige Verbindlichkeiten |
| C3 | Verbindlichkeiten gegenüber Nichtbanken in anderen Euro-Mitgliedsländern (ohne Spareinlagen) |
| C4 | Zusatzangaben zu C3 |
| C5 | Verbindlichkeiten gegenüber Nichtbanken – übertragbare Verbindlichkeiten |
| D1 | Spareinlagen – Bestand |
| D2 | Spareinlagen – Sparverkehr |
| E1 | Wertpapiere – Schatzwechsel und Schuldverschreibungen |
| E2 | Wertpapiere – Aktien und Beteiligungen |
| E3 | Wertpapiere – Schatzwechsel und Schuldverschreibungen aus anderen Euro-Mitgliedsländern |
| E4 | Zurückgekaufte eigene Inhaberschuldverschreibungen – Ausweis zum Stand der Bücher |
| E5 | Zurückgekaufte eigene Inhaberschuldverschreibungen – Ausweis zum passivierten Wert |
| F1 | Zusatzangaben für Emittenten – börsenfähige Inhaberschuldverschreibungen im Umlauf |
| F2 | Zusatzangaben für Emittenten – nicht börsenfähige Inhaberschuldverschreibungen |
| H | Ergänzungsblatt: Zusatzangaben zu Verbindlichkeiten und für Mindestreservezwecke |
| I1 / I2 | Forderungen / Verbindlichkeiten aus derivativen Finanzinstrumenten des Handelsbestands |
| L1 | Unwiderrufliche Kreditzusagen |
| L2 | Ergänzungsblatt zum Hauptvordruck – Zusatzangaben |
| M1 / M2 | Forderungen / Verbindlichkeiten aus fiktivem Cash Pooling (Schwellenwert 500 Mio. Euro) |
| O1 / O2 | Forderungsverkäufe und -käufe im Berichtszeitraum (Verbriefungen und sonstige Kreditübertragungen) |
| P1 | Bestände aus traditionellen Verbriefungen ohne Bilanzabgang aus eigenen Forderungsverkäufen (Originator) |
| Q1 | Bestände verwalteter Kredite ohne Verbriefung (Servicing) |
| S1 | Bestände von in einer Verbriefung verwalteten Krediten (Servicing) |

### 5.3 Bewertungskorrekturen („B“-Ergänzungen)

Zu A1, B1, B3, B4, B6, B7, BA, E1, E2, E3, L2, M1, P1, Q1 und S1 gibt es Ergänzungsvordrucke mit Suffix **B** (z. B. A1B, B1B, E1B). Sie erfassen **Veränderungen durch Bewertungskorrekturen im Berichtsmonat** (Abschreibungen/Wertberichtigungen auf Kredite, Preisänderungen bei Wertpapieren). Damit kann die EZB aus Bestandsdifferenzen **Transaktionen (Flows)** ableiten: Flow = Bestandsveränderung − Bewertungskorrektur − Wechselkurseffekte − Reklassifizierungen. Ein Fallbeispiel liefert die Bundesbank (Anlage B1B).

## 6. Wichtige Positionen des Hauptvordrucks (Auswahl)

**Aktiva (HV11):** 010 Kassenbestand (011 inländische gesetzliche Zahlungsmittel) · 020 Guthaben bei Zentralnotenbanken · 040–042 Schatzwechsel und ähnliche Schuldtitel öffentlicher Stellen · 050 Wechsel · 060/061 Forderungen an Banken (MFIs) · 070/071 Forderungen an Nichtbanken · 080/082 Schuldverschreibungen und Anleihen, 083 eigene Schuldverschreibungen · 100 Beteiligungen · 110 Anteile an verbundenen Unternehmen · 120 Treuhandvermögen · 130 Ausgleichsforderungen · 140 Sachanlagen (141 Immobilien) · 170 Sonstige Aktiva (176 übrige) · 179/181/182 Forderungen aus traditionellen Verbriefungen · **180 Summe der Aktiva**

**Passiva (HV21):** 210 Verbindlichkeiten gegenüber Banken (MFIs) · 220 Verbindlichkeiten gegenüber Nichtbanken (221 Spareinlagen, 222 andere) · 230 Verbriefte Verbindlichkeiten (231 begebene Schuldverschreibungen, 232 Geldmarktpapiere) · 250 Wertberichtigungen (Pauschalwertberichtigungen und Länderrisiko-EWB) · 260 Rückstellungen · 280 Nachrangige Verbindlichkeiten · 290 Genussrechtskapital · 295 Instrumente des zusätzlichen Kernkapitals · 300 Fonds für allgemeine Bankrisiken · 310 Eigenkapital (311 gezeichnetes Kapital, 312 Rücklagen) · 320 Sonstige Passiva (326 übrige) · **330 Summe der Passiva**

**Nachrichtlich/außerbilanziell:** 340 Eventualverbindlichkeiten · 360 Geschäftsvolumen · 390 Unwiderrufliche Kreditzusagen · 400 Verbindlichkeiten gegen Sicherheitsleistung (z. B. Offenmarktkredite, echte Pensionsgeschäfte) · 410–413 Zins- und Währungsswaps · 420 Verwaltungskredite · 431 Altersvorsorgevermögen (AVmG) · 472/473 Beschäftigte (Vollzeitäquivalente / Köpfe) · 480 Handelsbestand · 505–508 Derivate des Handelsbestands (clean price), Währungsausgleichsposten, aufgelaufene negative Zinsen · 511 Derivate außerhalb des Handelsbestands · 523 Kennziffer fiktives Cash Pooling · 524–526 Handelsbestandsanteile in 210/220/230 · 624/625 Handelsbestand zum Erfüllungsbetrag · 700–704 Handelsbestand

Seit **Oktober 2024** wurden HV21/HV22 (Ausweis **eigenkapitalnaher Positionen**) sowie B6/B6B geändert (Rundschreiben 13/2024 und 53/2024).

## 7. Zentrale Begriffe

- **MFI (Monetäres Finanzinstitut):** Institut, das Einlagen oder einlagenähnliche Substitute vom Publikum annimmt und auf eigene Rechnung Kredite vergibt; dazu zählen Kreditinstitute, Bausparkassen, KfW, Geldmarktfonds, inländische Zweigstellen ausländischer Banken und die Bundesbank. Die EZB führt die **MFI-Liste**. In der BISTA heißt der MFI-Sektor „Banken“, alle anderen „Nichtbanken“.
- **Inland/Ausland:** Inland = Wirtschaftsgebiet der Bundesrepublik Deutschland. Andere Euroraum-Länder sind Ausland, werden aber in vielen Anlagen gesondert gezeigt (B3, C3, E3).
- **Inlandsteil:** Hauptsitz plus alle inländischen Zweigstellen; Auslandsfilialen gehen in den Auslandsstatus (AUSTA).
- **Sektoren der Nichtbanken** (nach ESVG 2010 und Kundensystematik): nichtfinanzielle Unternehmen; finanzielle Unternehmen ohne MFIs (Versicherungen, Altersvorsorgeeinrichtungen, Investmentvermögen ohne Geldmarktfonds, sonstige Finanzinstitute, Nicht-MFI-Kreditinstitute); Privatpersonen (Selbständige, Unselbständige, sonstige); Organisationen ohne Erwerbszweck; öffentliche Haushalte (Gebietskörperschaften, Sozialversicherung).
- **Fristengliederung:** grundsätzlich **Ursprungslaufzeit** bzw. vereinbarte Kündigungsfrist (nicht Restlaufzeit); Beginn = erste Inanspruchnahme. Bei Verbindlichkeiten zählt das Kündigungsrecht des Gläubigers. Revolvierende Kredite ohne Tilgungsvereinbarung und Kreditkartenforderungen: bis 1 Jahr. Restlaufzeiten und Zinsanpassung zusätzlich in B6/BA.
- **Weiterleitungs-, Verwaltungs- und Treuhandkredite:** Zuordnung zum unmittelbaren Schuldner; Verwaltungskredite außerbilanziell (420, Q1), Treuhandkredite in 120 bzw. C2.
- **Traditionelle Verbriefung mit/ohne Bilanzabgang:** steuert, ob Forderungen ausgebucht werden (O1/O2) oder weiter in P1 erscheinen; Servicing in Q1/S1. Siehe „Hinweise und Beispiele zum Ausweis von Verbriefungstransaktionen“.
- **Fiktives Cash Pooling:** Verrechnungs-Pooling ohne physischen Saldentransfer; Bruttoausweis in M1/M2 oberhalb des Schwellenwerts.
- **Handelsbestand:** Bewertung zum beizulegenden Zeitwert (§ 340e Abs. 3 HGB), für die BISTA aber als **clean price** ohne aufgelaufene Zinsen; Zinsen gesondert.

## 8. Bewertungs- und Ausweisgrundsätze

- Grundlage ist der **Stand der Bücher** am Monatsende nach HGB/RechKredV, mit statistischen Abweichungen laut Richtlinien.
- Wertberichtigungen werden grundsätzlich von den Aktiva **abgesetzt**; Pauschalwertberichtigungen und Einzelwertberichtigungen für Länderrisiken stehen dagegen in **Position 250** auf der Passivseite.
- Derivate außerhalb des Handelsbestands möglichst zum Marktwert ohne anteilige Zinsen, **ohne Saldierung**.
- Fremdwährungen zum **ESZB-Referenzkurs** des Meldestichtags; ohne Referenzkurs zum Mittelkurs.
- Aufbewahrung der Unterlagen mindestens **fünf Jahre**.

## 9. Einreichung, Prüfung, Korrekturen

- **Format:** XML nach XMW-Basisschema und speziellem Schema BSM (Stand 23.06.2021, gültig seit Januar 2022); Dokumentation „XMW – Bankenstatistik“ (Anleitung 01/2022).
- **Portal:** Seit **01.11.2026 nur noch NExt** (Umstellung von ExtraNet ohne Parallelphase; Korrekturen früherer Stichtage ebenfalls über NExt).
- **Dateiname in NExt:** `BISTA.<P|T>.M.<RIAD-Code>.<JJJJMMTT>.<Message-ID>.xml|.zip`, z. B. `BISTA.P.M.DE12345.20261231.001.xml`. Im XML-Inhalt bleibt die **BLZ** der Identifikator; Bausparkassen verwenden im Dateinamen „BISTA“, im Inhalt „LIEFERUNG-BAUSP“. Nicht konforme Dateinamen werden abgewiesen.
- **Immer vollständig liefern:** Auch Korrekturen enthalten alle Vordrucke mit Werten; eine Teillieferung löscht die übrigen Vordrucke im System.
- **Prüfungen:** Schemaprüfung bei Upload; danach **Formalprüfungen** (Übersicht als Excel, Stand 15.07.2024) und inhaltliche Plausibilisierung. Rückfragen (DQM) werden in NExt als Excel bereitgestellt und dort beantwortet.
- **Testumgebung:** at.next.bundesbank.de (nur technische Tests).

## 10. Ausblick

- **IReF (Integrated Reporting Framework):** Das Eurosystem will die statistischen Bankmeldungen (u. a. BSI/BISTA, MIR/ZISTA, AnaCredit) in einem einheitlichen Rahmen zusammenführen. Zeitplan laut EZB-Pressemitteilung vom 08.06.2026: öffentliche Konsultation des Verordnungsentwurfs im 2. Halbjahr 2027, Pilotphase ab Q2 2030, Berichtsstart Q2 2031 mit einjähriger Parallelphase. Bis dahin bleibt die BISTA in ihrer heutigen Form bestehen.
- **Kreditnehmerstatistik:** Die Bundesbank prüft laut Informationsschreiben vom 29.04.2026, ob die Erhebung eingestellt wird.

## 11. Typische Fragestellungen (für das Notebook)

- In welche Position und Anlage gehört ein bestimmtes Geschäft (z. B. Schuldscheindarlehen an eine Gemeinde, Tagesgeld eines Investmentfonds, Repo mit einer CCP)?
- Wie ist ein Kunde sektoral einzuordnen (Kundensystematik, Branchenschlüssel)?
- Welche Laufzeit ist anzusetzen (Ursprungs- vs. Restlaufzeit)?
- Wie werden Abschreibungen, Verbriefungen oder Forderungsverkäufe in den B-Ergänzungen und O1/O2 gezeigt?
- Welche Formalprüfung schlägt an, und welche Positionen müssen zueinander passen?
- Welche Frist gilt für den Berichtsmonat X, und wie muss die Datei heißen?
