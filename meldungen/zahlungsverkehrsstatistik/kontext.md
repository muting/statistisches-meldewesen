# Kontext: Zahlungsverkehrsstatistik (ZVS)

Stand: 17.12.2026. Grundlage sind die in [quellen.md](quellen.md) gelisteten Dokumente, vor allem die Allgemeinen
Richtlinien der Bundesbank (Stand 01.07.2026), die Mitteilungen 8001/2021 und 8002/2021, die EZB-Verordnung
1409/2013 in der Fassung 2020/2011 und die Bundesbank-FAQ (10.02.2023 und 22.09.2026).
Positionscodes (z. B. PCT.2, PCP.2.R.1) sind wie in den Bundesbank-Dokumenten zitiert; die verbindliche Liste
steht in den Meldeschemata (XLSX).

## 1. Worum es geht

Die Zahlungsverkehrsstatistik ist die deutsche Umsetzung der ESZB-Zahlungsverkehrsstatistik (EZB/2020/59).
Erhoben werden Bestände (Konten, Karten, Terminals) und Transaktionen (Anzahl und Wert) von Zahlungsdiensten,
einschließlich Betrug, starker Kundenauthentifizierung (SCA) und grenzüberschreitender Kartenzahlungen
nach Händlerkategorie (MCC) und Ländern.

Zweck: Analyse der Zahlungsgewohnheiten, Aufbau, Steuerung und Überwachung von Zahlungsverkehrs- und
Wertpapierabrechnungssystemen (Oversight) sowie Weitergabe der Betrugsdaten an die BaFin nach § 54 Abs. 5 ZAG.
Die Bundesbank meldet aggregiert an die EZB (Leitlinie EZB/2021/13).

## 2. Rechtsrahmen

| Ebene | Rechtsakt | Inhalt |
| --- | --- | --- |
| EU | VO (EG) 2533/98 | Ermächtigung der EZB zur Erhebung statistischer Daten |
| EU | VO (EU) 1409/2013 (EZB/2013/43) i. d. F. VO (EU) 2020/2011 (EZB/2020/59) | Meldepflicht, Tabellen 1–9, Frequenzen, Befreiungsmöglichkeiten; anwendbar seit 01.01.2022 |
| EU | Leitlinie (EU) 2021/832 (EZB/2021/13) | Meldung der NZBen an die EZB |
| EU | PSD2 (RL 2015/2366), E-Geld-RL 2009/110/EG, IFR (VO 2015/751) | Begriffsdefinitionen (Zahlungsdienst, Fernzahlung, SCA, POS, grenzüberschreitend bei Karten) |
| EBA | Leitlinien Betrugsmeldung EBA/GL/2018/05 i. d. F. EBA/GL/2020/01 | Abgestimmte Betrugsdefinitionen; EZB-Tabellen gehen darüber hinaus |
| National | Mitteilung 8001/2021 (Anordnung, Kreditinstitute) | Meldepflicht ZVS1–ZVS9 für KI; zusätzlich nach § 18 BBankG: karteninduzierte Lastschriften (ELV) und mobile Kartenzahlungen am POS |
| National | Mitteilung 8002/2021 (Festsetzung, ZDL ohne KI-Status) | Meldepflicht für Zahlungs- und E-Geld-Institute u. a. (Art. 1 Abs. 1 b–f PSD2) |
| National | § 54 Abs. 5 ZAG | Betrugsstatistik an die BaFin, erfüllt über die ZVS-Datenweitergabe der Bundesbank |

Rechtsbehelf gegen Anordnung/Festsetzung: Klage beim VG Frankfurt am Main binnen eines Monats; die Anordnungen sind
sofort vollziehbar.

## 3. Meldepflichtige

- In Deutschland ansässige Kreditinstitute, E-Geld-Institute, Zahlungsinstitute und sonstige Zahlungsdienstleister
  im Sinne von Art. 1 Abs. 1 PSD2, einschließlich inländischer Zweigstellen ausländischer Institute.
- Zweigstellen in Deutschland melden selbst; eine grenzüberschreitende Konsolidierung ist unzulässig.
- Konzernmeldungen auf Antrag möglich (u. a. Tochter mit Sitz in Deutschland, Mehrheitsbeteiligung,
  zahlungsverkehrstechnisch wie eine Filiale behandelt).
- Förderbanken gehören nicht zum Meldekreis; Transaktionen mit ihnen sind aber zu melden.
- **Keine Befreiungen in Deutschland:** Die Bundesbank gewährt keine Befreiung nach Art. 4 der EZB-Verordnung
  (5-%-Schwellen), weil eine Erleichterung zu jährlicher Meldung führen und mit der halbjährlichen Datenlieferung
  an die BaFin kollidieren würde. Es ist eine Vollerhebung.
- Wer nichts zu melden hat, gibt in jeder Periode eine standardisierte **Fehlanzeige** (XML) ab.
- Tabellen 7 und 8 der EZB-Verordnung (Betreiber von Zahlungssystemen) sind in Deutschland nicht von den
  Meldepflichtigen zu melden.

## 4. Meldeschemata, Frequenz und Fristen

| Schema | Inhalt | Frequenz |
| --- | --- | --- |
| ZVS1 | Konten und E-Geld-Aufladungsgegenwerte (u. a. D1 tägliche Einlagen, A1 Zahlungskonten, A11 online zugängliche Konten, A2 E-Geld-Konten, NC1 Kunden von Kontoinformationsdiensten) | halbjährlich |
| ZVS2 | Karten nach Funktion (Debit, verzögerte Belastung, Kredit, E-Geld, kontaktlos; I0–I32) | halbjährlich, Stichtag erster Tag des Folgemonats nach Periodenende |
| ZVS3 | Akzeptanzstellen: Geldautomaten, POS- und E-Geld-Terminals (S1–S32) | halbjährlich |
| ZVS4.1 | Zahlungsvorgänge ohne Kartenzahlungen: Überweisungen (PCT), Lastschriften (PDD), Bargeldabhebungen mit Karte (PCW), E-Geld (PEM), Finanztransfers (PMR), Sonstige (POT), Nicht-Zahlungsdienste (NDS) | halbjährlich |
| ZVS4.2 | Kartenzahlungen (PCP), Geo3 x Geo3 | halbjährlich (EZB sieht Tabelle 4b jährlich vor; Bundesbank verlangt halbjährlich) |
| ZVS5.1/5.2 | Betrügerische Zahlungsvorgänge und Verluste | halbjährlich |
| ZVS6 | Weitere Transaktionen (u. a. Cashback CADV, Bargeldauszahlung am Schalter OTCW) | halbjährlich |
| ZVS9 | Vierteljährliche Meldung: Kartenzahlungen nach MCC und Ländern | vierteljährlich |
| ZVS8 | entfallen, Positionen in ZVS4.1 und ZVS6 aufgegangen | – |

**Fristen (Mitteilungen 8001/8002/2021):**
- Quartal (ZVS9): letzter Werktag des Folgemonats nach Quartalsende.
- Halbjahr (ZVS1–ZVS6): letzter Werktag des dritten Monats nach Halbjahresende.
- Keine Fristverlängerung vorgesehen.

Von der Bundesbank veröffentlichte Termine:

| Berichtszeitraum | Spätester Abgabetermin |
| --- | --- |
| 4. Quartal 2025 | 30.01.2026 |
| 2. Halbjahr 2025 | 31.03.2026 |
| 1. Quartal 2026 | 30.04.2026 |
| 2. Quartal 2026 | 31.07.2026 |
| 1. Halbjahr 2026 | 30.09.2026 |
| 3. Quartal 2026 | 30.10.2026 |
| 4. Quartal 2026 | 29.01.2027 |

Weitere Termine nach der Regel ableiten und mit der Bundesbank-Seite abgleichen.

Weitermeldung an die EZB: Quartal bis Ende des zweiten Monats, Halbjahr H1 bis Ende November, H2 bis Ende Mai.

## 5. Werte, Währung, Perioden

- Beträge in Euro mit zwei Nachkommastellen (Punkt als Trenner), Anzahlen ganzzahlig, keine negativen Werte,
  keine Saldierung.
- Fremdwährung: Transaktionen zum ESZB-Referenzkurs des Transaktionstags, Bestände zum Kurs des Stichtags.
- Transaktionen kumuliert über die Periode (H1: 01.01.–30.06., H2: 01.07.–31.12.).
- Quartals- und Halbjahresmeldung müssen konsistent sein. Nach einer Quartalskorrektur ist auch die
  Halbjahresmeldung neu einzureichen.
- Fusionen: Das abgebende Institut meldet bis zum Fusionsstichtag, das aufnehmende danach (laut Richtlinien
  kumuliert für die ganze Periode ab dem rechtlichen Zusammenschluss).

## 6. Zentrale Begriffe

- **Zahlungsdienst, Zahlungsdienstleister, Zahlungsvorgang:** nach PSD2 Art. 4. Transaktion und Zahlungsvorgang sind synonym.
- **Überweisung (PCT):** vom Zahler veranlasst, Gutschrift auf dem Konto des Empfängers. PCT.1 beleghaft,
  PCT.2 elektronisch (Fernzugang/ohne Fernzugang, SCA-Untergliederung, Verfahren wie SEPA-Überweisung,
  SEPA-Echtzeitüberweisung, ONUS), PCT.3 sonstige (z. B. Telefonbanking, Datenträger mit Beleg),
  PCT.4 von Zahlungsauslösediensten ausgelöst (Davon-Position, nicht in der Summe).
- **Lastschrift (PDD):** Datei-/Sammel- und Einzellastschriften, SEPA-Basis- und Firmenlastschrift,
  karteninduzierte Lastschrift (ELV).
- **Kartenzahlung (PCP):** gemeldet aus Sicht von Emittent (gesendet) und Acquirer (empfangen).
  Bargeldabhebungen sind keine Kartenzahlungen.
- **E-Geld (PEM):** nach RL 2009/110/EG; auf Karte gespeichert oder kontenbasiert.
- **Finanztransfer (PMR):** Zahlungsdienst ohne Zahlungskonto (Money Remittance).
- **Fernzahlungsvorgang:** über Internet oder ein Gerät zur Fernkommunikation (PSD2 Art. 4 Nr. 6).
- **Kontaktlos:** Zahler und Empfänger bzw. ihre Geräte befinden sich am selben Ort.
- **SCA:** mindestens zwei unabhängige Elemente aus Wissen, Besitz, Inhärenz (PSD2 Art. 4 Nr. 30, Art. 97).
  Ohne SCA ist der Ausnahmegrund zu melden: Kleinbetrag (Fernzahlung bis 30 EUR, kumuliert 100 EUR bzw.
  5 Vorgänge), kontaktlos (bis 50 EUR, kumuliert 150 EUR bzw. 5 Vorgänge), Zahlung an sich selbst,
  vertrauenswürdige Empfänger, wiederkehrende Zahlungen, unbeaufsichtigte Terminals, sichere
  Unternehmenszahlungsprozesse, Transaktionsrisikoanalyse.
- **Grenzüberschreitend:** Zahlungsdienstleister von Zahler und Empfänger sitzen in verschiedenen Ländern;
  bei Karten nach VO 2015/751.
- **Verkaufsstelle (POS):** nach VO 2015/751; bei Fernzahlungen gilt der Standort des Händlers.

## 7. Wer meldet welchen Geschäftsvorfall

| Vorgang | Gesendet meldet | Empfangen meldet |
| --- | --- | --- |
| Überweisung | Institut des Zahlers (bei Zahlungsauslösedienst: kontoführendes Institut) | kontoführendes Institut des Begünstigten |
| Lastschrift | einreichendes Institut des Zahlungsempfängers | kontoführendes Institut des Zahlungspflichtigen |
| Kartenzahlung, Bargeldabhebung mit Karte | Kartenemittent | Acquirer |
| Finanztransfer | auslösendes Institut | letzter Zahlungsdienstleister vor Auszahlung |

- Richtung: Bei Überweisung und Lastschrift zählt der Geldfluss, bei Karten die Sicht des Zahlers.
- Ausgelagerter Zahlungsverkehr: Es meldet, wer den direkten Kundenkontakt hat.
- Interbankenzahlungen und Zahlungen zwischen Zahlungsdienstleistern auf eigene Rechnung werden nicht gemeldet.
  Korrespondenzbankzahlungen meldet der inländische Zahlungsdienstleister selbst; löst eine Förderbank aus,
  meldet die Korrespondenzbank.
- Konten inländischer Zahlungsdienstleister zählen nicht in ZVS1.
- girocard: Die Händlerbank meldet als Acquirer, wenn sie den SCC-Datensatz zum Einzug erhält; im
  Treuhandmodell meldet der (ZAG-lizenzierte) Netzbetreiber. Händlerbanken melden für girocard keine Terminals in ZVS3.

## 8. Zuordnungsregeln aus der Bundesbank-FAQ (Auswahl)

**Wallets und digitale Zahlungen**
- Virtuelle Karten in Wallets (z. B. Apple Pay) werden gemeldet; maßgeblich sind Kartentyp und Scheme der
  zugrunde liegenden Karte. Physische Karte plus Wallet-Token mit gleicher Nummer zählt als eine Karte.
- Single-use-Karten: nicht als Karte, ihre Transaktionen aber schon.
- Wallet-Kartenzahlungen: Fernzahlung beim Emittenten unter PCP.2.R.1; am Terminal Emittent und Acquirer unter
  PCP.2.NR.2 bzw. NR.3, Emittent zusätzlich PCP.2.NR.1.
- E-Geld-Wallets: Emittent unter PEM.22, Acquirer nur E-Geld insgesamt.
- Überweisungen per Wallet, P2P oder B2C: PCT.223 (mobile Zahlungsvorgänge). Online-Banking, Banking-App und
  Zahlungsauslösedienst: PCT.221.

**Überweisungen und Lastschriften**
- Dateiüberweisung mit Kundenunterschrift: sonstige (PCT.3).
- Daueraufträge: als Einzelüberweisungen, Initiierungsweg angeben.
- EBICS: kein Online-Konto; Dateien mit mehreren Transaktionen als Sammelüberweisung per Fernzugang.
- Akkreditive: mit dem tatsächlichen Zahlungsvorgang melden.
- Rückgaben von Überweisungen, Schecks und Lastschriften nicht melden; Stornos: nur die korrekte Buchung.

**Karten**
- Co-Badging (girocard + Maestro/Debit-Scheme): in den Scheme-Unterpositionen doppelt, in der Hauptposition einmal.
- Prepaid: als E-Geld-Karte, wenn E-Geld nach § 1 ZAG, sonst Debitkarte; mit Kreditfunktion Kreditkarte.
- „Daily charge“-Karten sind Kreditkarten.
- Kartengutschriften als eigenständige Transaktionen: ZVS4.1 POT (Emittent empfangen, Acquirer gesendet).
- Kartengebundene Bargeldabhebung am Schalter: Emittent ZVS4.1 PCW, Schalterbetreiber ZVS6 OTCW.
- Cashback (ZVS6.CADV) wie Zahlungen.
- Karten-Schemes werden dem übergeordneten Scheme zugeordnet (z. B. V PAY unter VISA); fehlt eins: `_Z`.
- ONUS gibt es nur bei Überweisungen und Lastschriften.
- SWIFT ist kein eigenes System: SEPA-Transaktionen als SEPA, sonst `_Z`.

**MCC (ZVS9)**
- MCC nur melden, wenn verfügbar; Liste nach ISO wie bei Visa/Mastercard (Anhang 2), nicht gelistete unter `R999`.
- MCC 6010/6011 nur für Nicht-Bargeld-Transaktionen.
- Maßgeblich ist der Standort der Verkaufsstelle (AREA_T).

## 9. Betrug (ZVS5)

- Gemeldet werden nur tatsächlich ausgeführte betrügerische Zahlungsvorgänge, keine Versuche.
- Erfasst: nicht autorisierte Vorgänge und Manipulation des Zahlers (z. B. CEO-Fraud).
- Nicht erfasst: First-Party-Fraud (der Zahler hat das Grundgeschäft betrügerisch erschlichen).
- Untergliederung nach Zahlungsdienst, Kanal, Betrugsursache und SCA/ohne SCA; Verluste nach Verlustträger.
- Meldung nach Feststellung als Revision der Periode, in der der Vorgang ausgeführt wurde; Verluste im
  Buchungszeitraum.
- Betrügerische Händlerabbuchungen bei gesperrter Karte: in ZVS5.2 als Betrug und in ZVS4.2 als Transaktion.
- Die Daten gehen an die BaFin (§ 54 Abs. 5 ZAG) und sind mit den EBA-Leitlinien zur Betrugsmeldung abgestimmt.

## 10. Geografie

- Länderaufteilungen laut Anhang 1: Geo0 (nur Deutschland), Geo1 (Welt), Geo3 (EWR-Länder einzeln plus
  übrige Welt), Geo3 x Geo3 bei Karten (Sitz des Gegenparts x Standort der Verkaufsstelle).
- Beispiele: PDD.5 nur Geo1; NDS.1–NDS.3 nur Geo0; ZVS4.2/5.2 Geo3 x Geo3 inklusive aller Ländersummen
  (z. B. DE;W0 und W0;DE).
- Ländercodes nach EZB-Vorgabe; nicht gelistete Territorien dem politisch zugehörigen Land zuordnen.
- Kontoinformationsdienste: NC1 nach Kundenwohnsitz, A11 nach Sitzland des am häufigsten zugreifenden Dienstes.

## 11. Technik und Einreichung

- Format: ausschließlich XML (auch Korrekturen und Fehlanzeige). Die Bundesbank stellt eine Excel-Makrodatei
  zur XML-Erzeugung bereit (Stand 23.03.2026).
- Einreichungsweg: seit 01.07.2026 ausschließlich **NExt** (Dateiupload); das ExtraNet ist abgeschaltet,
  ohne Parallelphase. Auch Korrekturen für zurückliegende Perioden laufen über NExt.
- Registrierung: mindestens ein User Manager für das Arbeitsgebiet „Finanzielle Statistiken“ (Formular, von zwei
  Vertretungsberechtigten unterschrieben); Fachthemen „Zahlungsverkehrsstatistik – Einreichung von Meldungen“ und
  „Zahlungsverkehrsstatistik – Kommunikation“ (Rückfragen). Testumgebung separat registrieren.
- Dateiname: `ZVS.P.[H|Q].<RIAD-Code>.<JJJJMMTT>.<Message-ID>.xml` (oder `.zip`); `T` statt `P` für Test.
  Der 7-stellige RIAD-Code ersetzt die Bankleitzahl. Die Message-ID ist einmalig (Buchstaben, Ziffern,
  Unterstrich; mit der Excel-Makrodatei ohne Unterstrich).
- Prüfungen: technische Prüfungen, Summenprüfungen (Stand 01.01.2026) und logische Prüfungen (Stand 25.02.2025).
  Ausnahmen von logischen Prüfungen (Kennung `Lxxx`) können per E-Mail beantragt werden.
- Rückfragen der Bundesbank (DQM) kommen als Excel-Datei; vollständig ausfüllen, nicht umbenennen, über
  „Einreichungen und Status“ zurücksenden.
- Korrekturen: Daten des laufenden und des Vorjahres vorhalten; eine Revision zum nächsten regulären Termin genügt.

## 12. Abgrenzung

- Instant Payments (Echtzeitüberweisungen) erscheinen in der ZVS als Verfahren unter PCT.2 (SEPA-Echtzeitüberweisung).
  Eigenständige Instant-Payments-Meldepflichten werden in einem eigenen Notebook behandelt.
- Die ZVS ist keine aufsichtliche Meldung, auch wenn ihre Betrugsdaten an die BaFin gehen.
- Schwerwiegende Betriebs- und Sicherheitsvorfälle (§ 54 Abs. 1 ZAG, seit 17.01.2025 für Finanzunternehmen
  im DORA-Anwendungsbereich nach DORA) sind keine ZVS-Inhalte.

## 13. Ausblick

PSD3 und PSR wurden 2026 im Rat angenommen, waren am 17.12.2026 aber noch nicht im Amtsblatt veröffentlicht.
Die Anwendung beginnt 21 Monate nach Inkrafttreten. Danach sind Anpassungen der EZB-Verordnung und der
Bundesbank-Richtlinien zu erwarten (Begriffe, Betrugsmeldung nach Art. 86 PSR). Bis dahin gilt der hier
beschriebene Stand.
