---
meldung: InstantPayments (IPR-Reporting nach Art. 15 Abs. 3 SEPA-VO)
zustaendig: BaFin
stand: 2026-12-17
---

# Kontext: Meldung nach der Instant-Payments-Verordnung

> Dieses Dokument fasst die aktuell gültigen Anforderungen zusammen. Verbindlich sind ausschließlich
> die Rechtstexte und die Veröffentlichungen von BaFin und EBA (siehe `quellen.md`).
> Abschnitte mit **[prüfen]** sind nicht abschließend aus Primärquellen belegt.

## 1. Worum geht es?

Mit der Verordnung (EU) 2024/886 vom 13. März 2024 (ABl. L vom 19.3.2024, in Kraft seit 8.4.2024)
wurde die SEPA-Verordnung (EU) Nr. 260/2012 um Regeln zu Echtzeitüberweisungen in Euro ergänzt
(Pflicht zum Empfang/Versand, Preisgleichheit, Empfängerüberprüfung, Sanktionsscreening).
Damit die Europäische Kommission die Wirkung überwachen kann, müssen Zahlungsdienstleister (ZDL)
nach **Art. 15 Abs. 3 SEPA-VO** jährlich an ihre zuständige Behörde melden:

1. die **Höhe der Entgelte** für Überweisungen, Echtzeitüberweisungen und Zahlungskonten,
2. den **Anteil der verweigerten Zahlungsausführungen** aufgrund gezielter finanzieller restriktiver
   Maßnahmen (Sanktionen), getrennt nach nationalen und grenzüberschreitenden Zahlungen.

Die zuständigen Behörden melden aggregiert an EBA und Kommission (seit April 2026 über einen
einheitlichen EBA-Kanal, EBA-Beschluss vom 10.4.2026). Die Kommission berichtet bis spätestens
**9. Oktober 2028** an Parlament und Rat.

Das Meldeformat legt die **Durchführungsverordnung (EU) 2025/1979** vom 1.10.2025
(ABl. L vom 6.10.2025, in Kraft seit 26.10.2025) fest, die auf dem Final Draft ITS der EBA
(EBA/ITS/2025/02 vom 4.2.2025) beruht.

## 2. Wer meldet?

- **Zahlungsdienstleister** im Sinne von Art. 2 Nr. 8 SEPA-VO (Kreditinstitute, Zahlungsinstitute,
  E-Geld-Institute usw.).
- Die Pflicht besteht laut BaFin-FAQ **auch dann, wenn keine SEPA-Überweisungen ausgeführt werden**.
- **Zweigniederlassungen** von ZDL aus anderen Mitgliedstaaten mit Sitz in Deutschland melden an die
  BaFin (Erwägungsgrund 3 DVO 2025/1979). Gemeldet wird auf Einzelinstitutsebene.
- Bei Umwandlungen, bei denen ein meldepflichtiger Rechtsträger untergeht, meldet nur der übernehmende Rechtsträger.
- **EWR-Staaten:** Die IPR ist noch nicht in das EWR-Abkommen übernommen; Überweisungen in/aus EWR-Staaten
  außerhalb der EU sind nicht erfasst (BaFin-FAQ).

## 3. Zuständigkeit und Meldeweg in Deutschland

- **Empfänger: BaFin.** Die Deutsche Bundesbank ist für diese Meldung nicht Meldestelle.
  (Abgrenzung: Die Bundesbank erhebt Echtzeitüberweisungen als Teil der *Zahlungsverkehrsstatistik*
  nach EZB-VO (EU) 2020/2011 – das ist eine eigene Meldung, siehe `meldungen/zahlungsverkehrsstatistik/`.)
- **Portal:** MVP-Portal (Melde- und Veröffentlichungsplattform) der BaFin, Fachverfahren
  **„Verbraucherschutz“**; für Tests das Fachverfahren **„TEST: Verbraucherschutz“**.
- **Zulassung:** Registrierung im MVP-Portal und Zulassung für das Fachverfahren. Nach Auswahl des
  Meldefalls erzeugt das Portal einen Antrag, der unterschrieben als PDF-Scan unter „Antragsliste aufrufen“
  hochgeladen wird (kein Postversand). Bereits zugelassene Melder müssen das nicht wiederholen.
- **LEI:** Im Portal zu hinterlegen. Ohne LEI wird ein 20-stelliger Ersatzcode verwendet:
  `DE` + 8-stellige BaFin-ID + `BAFINID000` (Beispiel `DE11111111BAFINID000`).
  Zweigniederlassungen verwenden nicht den LEI der Hauptniederlassung.
- **Kontakt:** fachlich `mvp-instantpayment@bafin.de`, technisch `mvp-support@bafin.de`.

## 4. Formate

Zwei gleichwertige Wege:

1. **xBRL-CSV** nach der EBA-Taxonomie (Reporting Framework ab **4.2**, Framework-Code `PAY010100`,
   Modul `SEPAIPR`). Gegenüber der EBA werden IPR-Daten unabhängig vom Stichtag nur als xBRL-CSV
   übermittelt; welche Framework-Version für das Referenzdatum 31.12.2026 gilt, ist vor der Meldung im
   EBA „Reporting Time Traveller“ zu prüfen **[prüfen]**.
   Beispielinstanzen: EBA `sample_instances.zip` (Datei mit „SEPAIPR“ im Namen).
2. **Excel-Vorlage der BaFin** (`dl_mvp_sepa_ipr.xlsm`, Stand 05.02.2026, mit Makros).
   Die Struktur darf nicht verändert werden; die Vorlage ist jährlich auf eine neue Version zu prüfen.
   Kopfzellen D4–D7: Entity Scheme (`https://eurofiling.info/eu/rs`), Entity Identifier
   (LEI mit Suffix `.IND` bzw. `.CON`, ersatzweise BaFin-Code), Ende des Berichtszeitraums (`JJJJ-MM-TT`),
   Währung (`EUR` für deutsche Institute).

**Dateiname** nach EBA Filing Rules v5.7 (S. 57 ff.):
`<LEI|BaFin-Code>.<IND|CON>_DE_PAY010100_SEPAIPR_<Referenzdatum>_<Zeitstempel JJJJMMTThhmmssfff>`
mit Endung `.zip` (xBRL-CSV) oder `.xlsm` (Excel). `.IND` ist der Regelfall, `.CON` nur nach Absprache.

**Typische Ablehnungsgründe ohne Feedback-Datei:** leerer Header, LEI/Referenzdatum im Dateinamen weicht
vom Inhalt ab, falsches Dateiformat, veraltete Vorlage, passwortgeschützte ZIP-Datei, falsche Verzeichnisstruktur.
Unkritische Warnungen: Entity-Kennung ist BaFin-ID statt LEI; fehlendes optionales JSON-Element
`eba:generatingSoftwareInformation`.

**Nullmeldungen:** Wer keine Überweisungen anbietet, lässt die Datenfelder leer. Wer grundsätzlich
Überweisungen anbietet, im Berichtszeitraum aber keine ausgeführt hat, meldet `0`.

**Werte:** Geldbeträge mindestens in Tausender-Genauigkeit, Anzahlen als ganze Zahlen (Art. 3 DVO).
Nicht verlangte Datenpunkte werden weggelassen.

## 5. Fristen und Berichtszeiträume

| Meldung | Berichtszeitraum | Frist | Status |
| --- | --- | --- | --- |
| Erstmeldung | 26.10.2022 – 31.12.2025 (je Kalenderjahr 2022, 2023, 2024, 2025 getrennt) | 9.4.2026 | abgeschlossen, laut BaFin keine Nachmeldungen mehr einreichen |
| Folgemeldung | 1.1.2026 – 31.12.2026 | **9.4.2027** | offen |
| danach | jeweiliges Kalenderjahr | jährlich [prüfen: Enddatum der Meldepflicht in Art. 15 Abs. 3] | – |

- Ursprünglich sah die IPR die erste Meldung zum 9.4.2025 vor. Die EBA hat die harmonisierte Meldung auf
  den 9.4.2026 verschoben und empfohlen, für 2025 keine Sanktionen zu verhängen.
- **Unterjährige Meldungen sind unzulässig** (BaFin).
- Behörden melden an EBA/Kommission; für die Erstmeldung bis 9.10.2026 (EBA Final Report).

## 6. Meldebögen (Anhang I DVO 2025/1979)

| Bogen | Inhalt | Wer |
| --- | --- | --- |
| S 01.01 | Anzahl und Wert gesendeter und empfangener Überweisungen und Echtzeitüberweisungen (Landeswährung) | alle ZDL |
| S 01.02 | wie S 01.01, nur Gesamtsummen in Euro | nur ZDL außerhalb des Euroraums |
| S 02.01 | Wert der Entgelte für gesendete und empfangene (Echtzeit-)Überweisungen (Landeswährung) | alle ZDL |
| S 02.02 | wie S 02.01, nur Gesamtsummen in Euro | nur ZDL außerhalb des Euroraums |
| S 03.00 | Anzahl Zahlungskonten zum Periodenende, Gesamtentgelte, davon Kontoführungsentgelte | alle ZDL |
| S 04.00 | Anzahl der wegen gezielter finanzieller restriktiver Maßnahmen nicht ausgeführten Echtzeitüberweisungen bzw. eingefrorenen Beträge | alle ZDL |

**Deutsche ZDL (Euroraum) melden S 01.01, S 02.01, S 03.00 und S 04.00.**

### S 01.01 – Anzahl und Wert
Spalten: gesendet (0010 Anzahl Überweisungen, 0020 davon Echtzeit, 0030 Wert, 0040 davon Echtzeit),
empfangen (0050–0080 analog).

| Zeile | Aufgliederung | gesendet | empfangen |
| --- | --- | --- | --- |
| 0010 | Gesamt | x | x |
| 0020 | Online-Banking | x | |
| 0030 | Mobile Zahlungslösungen | x | |
| 0040 | Beleghaft (papierbasiert) | x | |
| 0050 | National | x | |
| 0060 | Grenzüberschreitend | x | |
| 0070 | Entgeltfrei | x | x |
| 0080 | Entgeltpflichtig (Zahler bzw. Zahlungsempfänger belastet) | x | x |
| 0090 | Initiiert durch ZDN, die keine Verbraucher sind | x | |
| 0100 | Initiiert durch Verbraucher | x | |

Summenregeln: entgeltfrei + entgeltpflichtig = Gesamt; national + grenzüberschreitend = Gesamt;
Verbraucher + Nicht-Verbraucher = Gesamt. Die **Kanäle summieren sich nicht** zum Gesamtwert
(sonstige Kanäle werden nicht separat gemeldet).
Der Zahler-ZDL meldet die volle Aufgliederung, der Empfänger-ZDL nur Gesamt sowie entgeltfrei/entgeltpflichtig.

### S 02.01 – Entgelte
Spalten: gesendet (0010 Wert der Entgelte Überweisungen, 0020 davon Echtzeit), empfangen (0030, 0040).
Zeilen wie S 01.01 (0010 Gesamt, 0020–0040 Kanäle, 0050/0060 national/grenzüberschreitend,
0070/0080 Nicht-Verbraucher/Verbraucher). Aufgliederung nur für gesendete Überweisungen.

### S 03.00 – Zahlungskonten
- 0010 Anzahl Zahlungskonten am Ende des Berichtszeitraums (alle Währungen)
- 0020 Gesamtentgelte (jährliche Gesamtkosten gemäß Entgeltaufstellung/Statement of Fees; ohne
  Entgeltaufstellung: tatsächlich gezahlte Jahresentgelte für verbundene Dienste)
- 0030 davon Kontoführungsentgelte (laut Entgeltinformation/Fee Information Document und nationaler
  Liste der repräsentativsten Dienste)
- Paketpreise werden als ein Entgelt gemeldet (plus Entgelte für Zusatzleistungen).
- Offen: brutto oder netto Steuern – EBA-Q&A 2025_7629 ist bei der Kommission in Prüfung **[prüfen]**.

### S 04.00 – Verweigerte Echtzeitüberweisungen (Sanktionen)
| Zeile | | 0010 als Empfänger-ZDL | 0020 als Zahler-ZDL |
| --- | --- | --- | --- |
| 0010 | Alle Echtzeitüberweisungen | abgewiesen oder Gelder nach Eingang eingefroren | Auslösung gestoppt, u. a. Prüfung nach Art. 5d Abs. 1 SEPA-VO oder Kontosperre |
| 0020 | National | | |
| 0030 | Grenzüberschreitend | | |

Gezählt werden nur Maßnahmen im Berichtszeitraum, unabhängig vom Mechanismus; auch Überweisungen
innerhalb desselben ZDL zählen.

## 7. Definitionen (Anhang II DVO 2025/1979)

- **Anwendungsbereich:** Überweisungen in Euro (bzw. Landeswährung eines Nicht-Euro-Mitgliedstaats),
  bei denen Zahler- **und** Empfänger-ZDL in der EU ansässig sind. Drittstaaten-Bezug ist ausgeschlossen.
- **National:** Zahler- und Empfänger-ZDL im selben Mitgliedstaat (Art. 2 Nr. 27 SEPA-VO).
  **Grenzüberschreitend:** verschiedene Mitgliedstaaten (Art. 2 Nr. 26). Indikator ist der Ländercode
  der IBAN; virtuelle IBANs ändern die Einstufung nicht.
- **Verbraucher:** natürliche Person, die nicht zu gewerblichen/beruflichen Zwecken handelt (Art. 2 Nr. 24).
- **Zahlungskonto:** Art. 2 Nr. 5 SEPA-VO i. V. m. Art. 4 Nr. 12 PSD2.
- **Kanäle:** *Online-Banking* (inkl. Zahlungsauslösedienste), *mobile Zahlungslösung* (über Mobilgerät,
  inkl. Digital Wallets, v. a. P2P/C2B), *beleghaft* (Papier, Schalter, jede manuell bearbeitete Überweisung).
  Sammelaufträge: jede Einzelüberweisung zählt.
- **Entgeltfrei:** im bezahlten Kontopaket enthalten; **entgeltpflichtig:** separates Entgelt pro Überweisung.
- **Währung:** Entgelte für Euro-Überweisungen in Euro; Umrechnung mit EZB-Referenzkurs bzw. tatsächlich
  angewandtem Kurs. **Währungsumrechnungsentgelte sind ausgeschlossen.**
- Begriffe sind an die EZB-Zahlungsverkehrsstatistik-VO angelehnt.

## 8. Häufige Fragen (Kurzfassung BaFin-FAQ, Stand 01.04.2026)

- *Meldepflicht ohne SEPA-Überweisungen?* Ja, ZDL sind grundsätzlich meldepflichtig.
- *Keine Überweisungen angeboten?* Felder leer lassen. *Angeboten, aber keine ausgeführt?* `0` melden.
- *EWR-Überweisungen?* Nicht erfasst.
- *Mehrere Jahre in der Erstmeldung?* Je Kalenderjahr eine Meldung (Referenzdatum 31.12. des Jahres).
- *Warnung „Entity-Kennung“ / fehlendes JSON-Element?* Kein Handlungsbedarf.

## 9. Verwandte Pflichten (nicht Teil dieser Meldung)

- Art. 5a–5d SEPA-VO: Empfang/Versand von Echtzeitüberweisungen (Euroraum: Empfang ab 9.1.2025,
  Versand ab 9.10.2025; Zahlungs- und E-Geld-Institute ab 9.4.2027), Preisgleichheit,
  Empfängerüberprüfung (Verification of Payee), tägliches Sanktionsscreening der Kunden.
- Zahlungsverkehrsstatistik der Bundesbank (EZB-VO (EU) 2020/2011): Volumen/Werte inkl. Echtzeitüberweisungen.
