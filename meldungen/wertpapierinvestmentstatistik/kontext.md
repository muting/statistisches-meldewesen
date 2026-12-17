# Statistik über Wertpapierinvestments – Fachlicher Kontext

> Recherchestand 17.12.2026. Grundlage sind die in [`quellen.md`](quellen.md) genannten offiziellen Dokumente.
> Maßgeblich ist immer der Primärtext; dieser Kontext ist eine Arbeitszusammenfassung.

## 1. Überblick

| Merkmal | Inhalt |
| --- | --- |
| Name | Statistik über Wertpapierinvestments (Kurzform WpInvest; früher „Depotstatistik“) |
| Erhebende Stelle | Deutsche Bundesbank, Zentralbereich Statistik |
| Europäischer Rahmen | EZB-Wertpapierhalterstatistik (*Securities Holdings Statistics*, SHS) |
| Art | Mikrodaten, Wertpapier für Wertpapier (*security-by-security*), je ISIN |
| Teile | **Sektordaten** (Einzelinstitut) und **Gruppendaten** (Bankkonzerne) |
| Frequenz | monatlich, Stichtag Monatsultimo |
| Frist | Sektordaten: Geschäftsschluss 6. Geschäftstag nach Monatsende; Gruppendaten: 8. Geschäftstag |
| Format / Weg | XML (XMW-Format „WpInvest“), elektronisch über das Bundesbank-Meldeportal (ExtraNet, seit 2024/2025 schrittweise NExt) |
| Verwendung | Struktur des Wertpapierbesitzes in Deutschland, Zahlungsbilanz/Auslandsvermögensstatus, Finanzierungsrechnung, EZB-SHS, Finanzstabilität; Einzelangaben gehen auch an die BaFin |

Die Statistik erfasst, **wer** (Sektor und Sitzland des Halters) **welches Wertpapier** (ISIN) in **welcher Höhe** hält.
Inländische Banken melden dabei auch ihre **Eigenbestände**, unabhängig vom Verwahrort.

## 2. Rechtsgrundlagen (Hierarchie)

1. **Verordnung (EU) Nr. 1011/2012 der EZB** vom 17.10.2012 über die Statistiken über Wertpapierbestände (EZB/2012/24),
   geändert durch VO (EU) 2015/730 (EZB/2015/18), VO (EU) 2016/1384 (EZB/2016/22) und VO (EU) 2018/318 (EZB/2018/7).
   - Art. 2: Sektordaten-Berichtspflichtige (MFIs, Investmentfonds, finanzielle Mantelkapitalgesellschaften, Versicherungsgesellschaften, Verwahrstellen)
   - Art. 2 / 3a: Gruppendaten-Berichtspflichtige (vom EZB-Rat benannte Bankgruppen)
   - Art. 4: Ausnahmen (*derogations*) durch die nationale Zentralbank
   - Art. 7 Abs. 2: Nationale Ausgestaltung des Meldeverfahrens durch die NZB
   - Anhang I (Meldepflichten), Anhang III (Mindeststandards)
2. **Leitlinie EZB/2013/7** (2013/215/EU) über Statistiken über Wertpapierbestände – richtet sich an die NZBen
   (Datenübermittlung an die EZB), zuletzt geändert durch **Leitlinie (EU) 2026/780 (EZB/2026/9)** vom 20.03.2026:
   häufigere und schnellere Übermittlung investorbezogener Einzeldaten der Hauptsektoren an die EZB, Streichung veralteter Anforderungen.
   Für Meldepflichtige nur mittelbar relevant.
3. **§ 18 Gesetz über die Deutsche Bundesbank (BBankG)** – nationale Befugnis zur Anordnung statistischer Erhebungen.
4. **Allgemeinverfügung für Statistiken über Wertpapierbestände, Mitteilung Nr. 8001/2023** vom 05.10.2023,
   BAnz AT 25.10.2023 (ersetzt Mitteilung 8001/2017). Inhalt (Tenor):
   - Ziff. 1–2: monatliche Meldung zum Monatsende, XML über ExtraNet, bis 6. Geschäftstag
   - Ziff. 3–4: Investmentfonds/Geldmarktfonds und Versicherer erfüllen ihre Pflicht über bestehende Meldungen (Investmentfondsstatistik bzw. Solvency-II-Meldung an die BaFin) – keine Doppelmeldung
   - Ziff. 5–6: Versicherer (jährliche Einzelwertpapierdaten), Erleichterungen für kleine Versicherer und bestimmte finanzielle Mantelkapitalgesellschaften
   - Ziff. 7–8: MFIs melden zusätzlich Buchwerte, Handelsbestand und Repo/Wertpapierleihe (§ 18 BBankG); Weitergabe der Einzelangaben an die BaFin (§ 7 KWG i. V. m. § 18 Satz 5 BBankG)
   - Ziff. 9: Gruppendaten für vom EZB-Rat benannte Bankgruppen; Meldebeginn spätestens 6 Monate nach Benachrichtigung; 8. Geschäftstag
   - Ziff. 10: Sofortvollzug (§ 80 Abs. 2 Satz 1 Nr. 4 VwGO)
5. **Richtlinien zur Statistik über Wertpapierinvestments** (Statistische Sonderveröffentlichung 1, Teil 10, Stand 01.07.2026) –
   verbindliche Ausweisvorschriften, enthalten auch den Abdruck der Allgemeinverfügung.
6. Technische Vorgaben: Berichtsschema, XML-Formatbeschreibung, XSD, Plausibilitätsprüfungen.
7. Rundschreiben der Bundesbank (Meldeportal NExt, NACE Rev. 2.1, Übertretungsverfahren).

**Rolle von BaFin und EBA:** Die Statistik ist eine EZB/Bundesbank-Statistik, keine EBA-Meldung.
Die BaFin erhält die Einzelangaben (Ziff. 8 der Allgemeinverfügung) und ist Meldeweg für Versicherer (Solvency II).
Die Gruppendaten nutzen aufsichtliche Begriffe (CRR-Forderungsklassen, FINREP-Rechnungslegungsportfolios, IFRS 9-Wertminderung);
die Bundesbank stimmt sie per **FINREP-Prüfungen** mit den Aufsichtsmeldungen ab.

## 3. Meldepflichtige

### Sektordaten (Einzelinstitut)
- Inländische Banken (MFIs) ohne Geldmarktfonds
- Inländische Kapitalverwaltungsgesellschaften (KVGen), soweit sie Depots führen –
  Investmentanteile, die KVGen ausgeben, melden nicht die KVGen, sondern die **Verwahrstellen**
- „Sonstige“ inländische Kreditinstitute mit Depotgeschäft nach § 1 Abs. 1 Satz 2 Nr. 5 KWG (eigenes Verzeichnis der Bundesbank)
- Inländische Wertpapierinstitute mit Depotgeschäft als Nebendienstleistung nach § 2 Abs. 3 Nr. 1 WpIG

### Gruppendaten (Konzern)
- Unternehmen mit Sitz in Deutschland, die der EZB-Rat jährlich als Berichtspflichtige für Gruppendaten benennt
  (Liste zuletzt am 26.03.2026 aktualisiert) und die die Bundesbank benachrichtigt hat.

## 4. Meldeumfang

| Bestand | Begriff | Wer | Inhalt |
| --- | --- | --- | --- |
| **Depot B** | Kundendepots | alle Meldepflichtigen | Wertpapiere, die für in- **und** ausländische Deponenten verwahrt werden |
| **Depot A** | Eigenbestände | nur MFIs | eigene Wertpapiere, **unabhängig vom Verwahrort** (auch im Ausland verwahrt) |

Nicht zu melden sind u. a.: Globalurkunden, Emissionsdepots, Regulierungs- und Verrechnungsdepots, Schuldscheindarlehen.

Besonderheiten:
- **Leerverkäufe** → negative Bestände (Bestandselement `B-`).
- **Wertpapierpensions- und -leihegeschäfte** → gesondert kennzeichnen (Verleiher/Geber bzw. Entleiher/Nehmer, Elemente `V`/`E`);
  Fallbeispiele in eigenem Bundesbank-Dokument (Stand 02.08.2013).
- Bestände an Wertpapieren ohne ISIN → interne Ersatzkennung (interne WKN) mit vollständigen Stammdaten.

## 5. Meldeinhalte (Sektordaten)

Nach Berichtsschema (Stand 26.05.2020) und XML-Formatbeschreibung (Stand 09.09.2025, Änderungen ab Januar 2026):

**Teil I – Allgemeine Angaben:** BLZ, Name, Meldetermin; Ansprechpartner (inkl. ExtraNet-ID); Art der Meldung (Bestandsmeldung oder Fehlanzeige).

**Teil II – Anzahl der Kundendepots nach Sektoren** (Sektorschlüssel siehe Abschnitt 6).

**Teil III – je Wertpapier:**
- A. Stammdaten: ISIN bekannt/nicht bekannt, ISIN bzw. interne Kennung, Nominalwährung oder Stück, Bezeichnung,
  Kurswährung, Kurs, WP-Art, Laufzeit (Beginn/Ende), Zinssatz, Zinstermin, Emittentengruppe, Emittentenland
  (bei ISIN-Papieren reichen in der Regel ISIN, Nominalwährung/Stück; Stammdaten v. a. für Papiere ohne ISIN)
- B. Gliederung nach **Sektor und Sitzland (Sektor-Land) des Deponenten**: Bestand positiv (`B`), Bestand negativ (`B-`),
  Repo/WP-Leihe Verleiher/Geber (`V`), Entleiher/Nehmer (`E`) – gleichartige Datensätze werden teilaggregiert
- C. Ergänzend für **Eigenbestände**: Buchwert in EUR (`BW`), darunter Handelsbuchbestand (`H`) und dessen Buchwert (`HBW`)

## 6. Schlüssel und Codelisten

### Sektoren der Deponenten (ESVG 2010, vierstellig)

| Code | Sektor |
| --- | --- |
| 1100 | Nichtfinanzielle Kapitalgesellschaften |
| 1211–1214, 1216 | für Bundesbank-interne Zwecke |
| 1215 | Ausländische Zentralbanken |
| 1221 | MFIs in Deutschland, Eigenbestände, Direktinvestitionen |
| 1222 | MFIs, Eigenbestände, eigene Schuldverschreibungen |
| 1223 | MFIs, Eigenbestände, eigene Aktien |
| 1224 | MFIs, Eigenbestände (ohne 1221–1223) |
| 1225 | Ausländische Banken (ohne Zentralverwahrer) |
| 1228 | Ausländische Zentralverwahrer (eigenes Verzeichnis) |
| 1230 | Geldmarktfonds |
| 1240 | Investmentfonds |
| 1251 | Sonstige Finanzinstitute (ohne Versicherer, Pensionskassen, Investmentfonds, Verbriefungszweckgesellschaften, Zentralverwahrer) |
| 1252 | Verbriefungszweckgesellschaften |
| 1261 | Kapitalanlagegesellschaften |
| 1262 | Kredit- und Versicherungshilfstätigkeiten (ohne KAG und Zentralverwahrer) |
| 1270 | Unternehmenseigene Konzernfinanzierer |
| 1280 | Versicherungsgesellschaften |
| 1290 | Pensionskassen |
| 1311 / 1312 / 1313 / 1314 | Bund / Länder / Gemeinden / Sozialversicherung |
| 1400 | Private Haushalte |
| 1500 | Private Organisationen ohne Erwerbszweck |

Eigenbestände (1221–1224) haben immer Sektor-Land **DE**. Sektor-Land = ISO-3166-Alpha-2-Code des Sitzlands.

### Wertpapierart (CL_SHS_INSTR_ESA2010)
F.31 Geldmarktpapiere · F.32 Anleihen und Schuldverschreibungen · F.511 börsennotierte Aktien und Genussscheine ·
F.512 nicht börsennotierte Aktien und Genussscheine · F.52 Geldmarkt- und Investmentfondsanteile

### Emittentengruppe
S.11 · S.121 · S.122 · S.123 · S.124 · S.125 · S.126 · S.127 · S.128 · S.129 · S.1311 · S.1312 · S.1313 · S.1314 (ESVG-Sektoren)

### Weitere
- Laufzeit nur für F.31/F.32 (Emissionstag, Tilgungstermin als Datum); Zinssatz/Zinstermin nur für fest- und variabel verzinsliche F.31/F.32.
- NACE-Sektor der Emittenten (Gruppendaten): seit Meldestichtagen ab 01.01.2026 **NACE Rev. 2.1** (Rundschreiben 40/2025; Codeliste CL_SHS_NACE angepasst).
- WP-Kurswährung: eigene Codeliste seit 07.02.2024.

## 7. Gruppendaten (Bankkonzerne)

- Monatlich, Frist 8. Geschäftstag; nur **Eigenbestände** der Gruppe.
- Konzernangaben: Rechnungslegungsstandard des Konzerns; je Konzernunternehmen Unternehmen, Sitzland, Rechnungslegungsstandard.
- Wertpapierangaben (u. a.): ISIN/interne Kennung, Nominalwährung, Konsolidierungskreis, Stundungs-/Leistungs-/Ausfallstatus mit Datum,
  Ausfallwahrscheinlichkeit (PD), LGD, Risikogewicht, Emittenten-ID, NACE-Sektor, Verbriefungsangaben, Rückstände, Garantiegeber-ID.
- Unternehmensbezogene Angaben: Bestand, Buchwert, Art und Verfahren der Wertminderung, kumulierte Wertminderung, Belastungsquelle,
  Rechnungslegungsklassifikation, aufsichtliches Portfolio, kumulierte Änderungen des Zeitwerts, Rückflüsse, Forderungswert (EAD),
  Ansatz für Eigenkapitalanforderungen, Forderungsklasse (Codeliste geändert 14.01.2025).
- XML: Element `KONZERN` mit `REP_GRUPPE`, `REP_UNTERNEHMEN`, `REP_WP`.

## 8. XML-Meldung (Kurzreferenz)

- Namensraum `http://www.bundesbank.de/statistik/wpinvest/v1`, Schema `BbkXmwWpinvest.xsd` (auf Basis des XMW-Basisschemas).
- Struktur: `LIEFERUNG-WPINVEST` → `ABSENDER` → `MELDUNG` (`MELDER`, `MELDETERMIN` im Format JJJJ-MM) → `FORMULAR`
  mit entweder `KUNDENDEPOTS` (optional) + `WERTPAPIERE` (Sektordaten) **oder** `KONZERN` (Gruppendaten) **oder** `FEHLANZEIGE`.
- Je Wertpapier: `STAMM` und Bestände je Sektor-Element (z. B. `S1400`) mit Bestandselementen `B`, `B-`, `V`, `E`, `BW`, `H`, `HBW`.
- Bestandswerte mit zwei Nachkommastellen (seit 25.04.2023).

## 9. Termine, Fehlanzeige, Korrekturen

- **Stichtag:** Monatsultimo. **Frist:** 6. Geschäftstag (Sektordaten), 8. Geschäftstag (Gruppendaten). Konkrete Kalender je Jahr auf der Bundesbank-Seite der Statistik.
- **Permanente Fehlanzeige:** Institute ohne meldepflichtige Bestände melden nur einmal jährlich zum Jahresende (Formular, Stand 15.09.2025).
  Entsteht eine Fehlanzeige unterjährig oder entfällt sie, ist sofort zum nächsten Monatsende zu melden.
- **Korrektur:** immer vollständige Neumeldung; sie ersetzt alle Daten dieses Stichtags.
- **Verstöße:** harmonisiertes Übertretungsverfahren der Bundesbank seit 30.04.2024 (Rundschreiben 25/2024).

## 10. Plausibilitätsprüfungen

- **Sektordaten** (Stand Januar 2023, 29 Prüfungen; Spalte „ja“ = vom Melder zu implementieren, „empfohlen“ = freiwillig). Beispiele:
  XML-Validität, Absender-Leitzahl hinterlegt, Meldetermin nicht in der Zukunft und nicht vor Januar 2013, ISO-Ländercode für Sektor-Land,
  Laufzeitende nicht vor Laufzeitbeginn, Eigenbestände nur mit Sektor-Land DE, jede ISIN/interne WKN nur einmal,
  Teilaggregation gleichartiger Datensätze, je Datensatz nur `B` **oder** `B-` (keine Saldierung), keine leeren Bestandselemente.
- **Gruppendaten** (Stand 17.01.2025) plus **FINREP-Abgleichsprüfungen** (Stand 10.10.2022, Excel).

## 11. Ausblick

- **IReF** (Integrated Reporting Framework des ESZB): Die SHS gehört neben BSI, MIR und AnaCredit zum Integrationsumfang.
  Laut Statusbericht Juli 2026 ist die IReF-Verordnung noch nicht verabschiedet; öffentliche Konsultation für H2 2027 geplant,
  erste Meldungen nicht vor 2030. Bis dahin gilt die WpInvest-Meldung unverändert.
- Leitlinie (EU) 2026/780 verkürzt die Übermittlungsfristen der NZB an die EZB; Auswirkungen auf nationale Fristen in den Richtlinien beobachten.

## 12. Typische Fragen (für Tests des Notebooks)

1. Muss ein Wertpapier im Eigenbestand gemeldet werden, das bei einer ausländischen Lagerstelle verwahrt wird? → Ja, Depot A unabhängig vom Verwahrort.
2. Wie wird ein Leerverkauf gemeldet? → Als negativer Bestand (`B-`), nicht saldiert mit `B`.
3. Wer meldet die Anteile eines inländischen Publikumsfonds, die Kunden halten? → Die depotführenden Institute in Depot B; nach den Richtlinien melden KVGen ihre Investmentanteile nicht selbst, das übernehmen die Verwahrstellen.
4. Bis wann ist die Meldung zum 30.11. einzureichen? → 6. Geschäftstag im Dezember (Sektordaten), 8. Geschäftstag (Gruppendaten).
5. Welcher Sektorschlüssel gilt für eigene Schuldverschreibungen im Eigenbestand? → 1222.
6. Ein Institut hat dauerhaft keine Depots. → Permanente Fehlanzeige einmal jährlich zum Jahresende.
