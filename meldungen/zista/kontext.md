# ZISTA – MFI-Zinsstatistik: Kontext für das Gemini Notebook

Stand: 17.12.2026. Grundlage sind die Bundesbank-Richtlinien zur MFI-Zinsstatistik in der Fassung
vom 01.07.2026 und die in [quellen.md](quellen.md) gelisteten Dokumente. Bei Widersprüchen gilt
immer das Originaldokument.

## 1. Steckbrief

| Merkmal | Inhalt |
| --- | --- |
| Bezeichnung | MFI-Zinsstatistik (Kürzel ZISTA; englisch MFI interest rate statistics, MIR) |
| Zweck | Zinssätze und Neugeschäftsvolumina für Einlagen und Kredite privater Haushalte und nichtfinanzieller Unternehmen im Euroraum, für Geldpolitik (Transmission) und Finanzstabilität |
| Erhebende Stelle | Deutsche Bundesbank für die EZB (ESZB-Statistik). Keine EBA-Meldung, keine BaFin-Meldevorschrift |
| Rechtsgrundlage | Verordnung (EU) Nr. 1072/2013 (EZB/2013/34), geändert durch EZB/2014/30; § 18 BBankG |
| Definitionen | Instrumente und Sektoren aus Verordnung (EU) Nr. 1071/2013 (EZB/2013/33, BISTA); Sektoren nach ESVG 2010 |
| Meldepflichtige | Stichprobe inländischer MFIs (ohne Zentralbank und Geldmarktfonds). Aufnahme durch Bescheid der Bundesbank |
| Meldeumfang | Inländischer Teil des Instituts (Zentrale und alle inländischen Zweigstellen zusammen) |
| Vordrucke | 10248 **ZA** (Bestände, 26 Positionen) und 10248 **ZB** (Neugeschäft, 91 Positionen) |
| Frequenz | Monatlich |
| Frist | Geschäftsschluss des 9. Arbeitstages nach Ende des Berichtsmonats |
| Format | XMW (XML) nach Bundesbank-Schema (Basisschema plus Spezialschema MFI-Zinsstatistik) |
| Einreichungsweg | **NExt** (Neukonzeption ExtraNet) seit 01.02.2026, Arbeitsgebiet „Finanzielle Statistiken“, Fachthema „MFI-Zinsstatistik“. ExtraNet ist abgelöst |
| Datenweitergabe | Einzeldaten gehen auch an die BaFin und werden für Aufsichtszwecke genutzt |
| Kontakt | zinsstatistik@bundesbank.de, NExt-Dialogfunktion |

## 2. Abgrenzung zu anderen Meldungen

- **BISTA** (monatliche Bilanzstatistik, EZB/2013/33): liefert Bestände nach Volumen. ZISTA liefert Zinssätze. ZISTA übernimmt die Instrument- und Sektordefinitionen der BISTA, weicht aber beim Begriff „besichert“ ab (siehe 5.6).
- **AnaCredit**: Einzelkreditdaten mit Zinsangaben je Kredit. ZISTA meldet aggregierte, volumengewichtete Durchschnittssätze.
- Nur **auf Euro lautende** Geschäfte mit **Gebietsansässigen des Euroraums** in den Sektoren private Haushalte (S.14 und S.15) und nichtfinanzielle Kapitalgesellschaften (S.11).
- Nicht erfasst: Geschäfte mit MFIs, Staat, sonstigen Finanzintermediären, Versicherungen; Fremdwährungsgeschäfte; notleidende Kredite (Ausfall nach Art. 178 CRR) und Umschuldungen zu Zinsen unter Marktniveau.

## 3. Meldeschema ZA – Bestände

Stichtagsbezogen zum letzten Kalendertag des Monats. Gemeldet wird je Position der
volumengewichtete Durchschnittszinssatz aller an diesem Tag bestehenden Verträge.
Volumina werden in ZA nicht gemeldet; sie kommen aus der BISTA.

| Pos. | Inhalt |
| --- | --- |
| 01 | Einlagen private Haushalte, vereinbarte Laufzeit bis 2 Jahre |
| 02 | Einlagen private Haushalte, vereinbarte Laufzeit über 2 Jahre |
| 03 | Einlagen nichtfinanzielle Kapitalgesellschaften, vereinbarte Laufzeit bis 2 Jahre |
| 04 | Einlagen nichtfinanzielle Kapitalgesellschaften, vereinbarte Laufzeit über 2 Jahre |
| 05 | Repogeschäfte |
| 06–08 | Wohnungsbaukredite an private Haushalte, Ursprungslaufzeit bis 1 Jahr / über 1 bis 5 Jahre / über 5 Jahre |
| 09–11 | Konsumentenkredite und sonstige Kredite an private Haushalte, Ursprungslaufzeit bis 1 Jahr / über 1 bis 5 Jahre / über 5 Jahre |
| 12–14 | Kredite an nichtfinanzielle Kapitalgesellschaften, Ursprungslaufzeit bis 1 Jahr / über 1 bis 5 Jahre / über 5 Jahre |
| 15–26 | Untergliederungen der Kredite mit Ursprungslaufzeit über 1 Jahr nach **Restlaufzeit** (bis 1 Jahr) und **nächster Zinsanpassung** (in den nächsten 12 Monaten), getrennt nach Wohnungsbaukrediten, Konsumenten- und sonstigen Krediten sowie Krediten an nichtfinanzielle Kapitalgesellschaften |

Hinweis: Die genaue Zuordnung der Positionen 15–26 ist im Meldeschema-PDF (Stand 06.01.2015)
nachzulesen. Täglich fällige Einlagen, Einlagen mit Kündigungsfrist, revolvierende Kredite,
Überziehungskredite und Kreditkartenkredite stehen nicht in ZA, sondern als Bestandspositionen in ZB.

## 4. Meldeschema ZB – Neugeschäft

Gemeldet werden je Position der volumengewichtete Durchschnittszins aller im Berichtsmonat
abgeschlossenen oder neu verhandelten Verträge **und** das Neugeschäftsvolumen (in Tausend Euro).
Ausnahmen (grau hinterlegte Positionen 01, 05, 06, 07, 12, 23, 32, 36): Hier wird der
Zinssatz des **Monatsendbestands** gemeldet, kein Volumen.

### 4.1 Einlagen

| Pos. | Inhalt |
| --- | --- |
| 01 | Täglich fällige Einlagen private Haushalte (Bestand) |
| 02–04 | Einlagen private Haushalte mit vereinbarter Laufzeit: bis 1 Jahr / über 1 bis 2 Jahre / über 2 Jahre |
| 05 | Einlagen private Haushalte mit Kündigungsfrist bis 3 Monate (Bestand) |
| 06 | Einlagen private Haushalte mit Kündigungsfrist über 3 Monate (Bestand) |
| 07 | Täglich fällige Einlagen nichtfinanzielle Kapitalgesellschaften (Bestand) |
| 08–10 | Einlagen nichtfinanzielle Kapitalgesellschaften mit vereinbarter Laufzeit: bis 1 Jahr / über 1 bis 2 Jahre / über 2 Jahre |
| 11 | Repogeschäfte |

### 4.2 Kredite an private Haushalte

| Pos. | Inhalt |
| --- | --- |
| 12 | Revolvierende Kredite und Überziehungskredite (Bestand) |
| 13–15 | Konsumentenkredite nach anfänglicher Zinsbindung: variabel oder bis 1 Jahr / über 1 bis 5 Jahre / über 5 Jahre |
| 16–19 | Wohnungsbaukredite nach anfänglicher Zinsbindung: variabel oder bis 1 Jahr / über 1 bis 5 Jahre / über 5 bis 10 Jahre / über 10 Jahre |
| 20–22 | Sonstige Kredite nach anfänglicher Zinsbindung: variabel oder bis 1 Jahr / über 1 bis 5 Jahre / über 5 Jahre |
| 30 | Effektiver Jahreszins (APRC) Konsumentenkredite insgesamt (zu 13–15) |
| 31 | Effektiver Jahreszins (APRC) Wohnungsbaukredite insgesamt (zu 16–19) |
| 32 | Echte Kreditkartenkredite (Bestand) |
| 33–35 | darunter: sonstige Kredite an wirtschaftlich selbständige Privatpersonen (Zinsbindung wie 20–22) |
| 55–57 | darunter: besicherte Konsumentenkredite (wie 13–15) |
| 58–61 | darunter: besicherte Wohnungsbaukredite (wie 16–19) |
| 88 | Neu verhandelte Konsumentenkredite |
| 89 | Neu verhandelte Wohnungsbaukredite |
| 90 | Neu verhandelte sonstige Kredite |

### 4.3 Kredite an nichtfinanzielle Kapitalgesellschaften

| Pos. | Inhalt |
| --- | --- |
| 23 | Revolvierende Kredite und Überziehungskredite (Bestand) |
| 36 | Echte Kreditkartenkredite (Bestand) |
| 37–54 | Kredite nach anfänglicher Zinsbindung und Betragsklasse: bis 0,25 Mio. € / über 0,25 bis 1 Mio. € / über 1 Mio. € (Volumina 43–48 mindestens 250 T€, 49–54 mindestens 1.000 T€ je Vertrag) |
| 62–79 | darunter: besicherte Kredite (Gliederung wie 37–54) |
| 80, 82, 84 | Kredite mit anfänglicher Zinsbindung bis 1 Jahr und Ursprungslaufzeit über 1 Jahr, je Betragsklasse |
| 81, 83, 85 | darunter: besichert (zu 80, 82, 84) |
| 91 | Neu verhandelte Kredite an nichtfinanzielle Kapitalgesellschaften |

Die Positionen 37–54 kombinieren drei Betragsklassen mit sechs Bändern der anfänglichen
Zinsbindung (variabel oder bis 3 Monate, über 3 Monate bis 1 Jahr, über 1 bis 3 Jahre, über 3 bis
5 Jahre, über 5 bis 10 Jahre, über 10 Jahre; Gliederung nach EZB/2013/34). Die Belegung der
Positionen 24–29 und 86–87 ließ sich aus den online verfügbaren Texten nicht sicher ermitteln;
dafür das Meldeschema-PDF (Stand 06.01.2015) heranziehen.

## 5. Definitionen

### 5.1 Neugeschäft
Jede im Berichtsmonat neu geschlossene Vereinbarung, die erstmals den Zinssatz festlegt, und jede
**Neuverhandlung** eines bestehenden Vertrags. Maßgeblich ist das Datum des Vertragsabschlusses,
nicht die Auszahlung. Automatische Verlängerungen ohne Mitwirkung des Kunden sind kein Neugeschäft.

### 5.2 Neuverhandlung
Setzt die aktive Mitwirkung des Kunden voraus (auch stillschweigend). Nur bestehende, noch nicht
vollständig getilgte Kredite. Bei einer Aufstockung zählt der gesamte ausstehende Betrag als
Neugeschäft. Eine Reduzierung ist kein negatives Neugeschäft. Neu verhandelte Kredite stehen
zusätzlich in ZB 88–91.

### 5.3 Bestand
Alle am letzten Kalendertag des Monats bestehenden, auf Euro lautenden Einlagen und Kredite
gegenüber den Berichtssektoren.

### 5.4 Kreditarten (private Haushalte)
- **Wohnungsbaukredite**: Kredite zur Beschaffung von Wohnraum für eigene Nutzung oder Vermietung, inklusive Bau und Modernisierung, besichert oder unbesichert.
- **Konsumentenkredite**: Kredite für den persönlichen Verbrauch von Waren und Dienstleistungen.
- **Sonstige Kredite**: alle übrigen Kredite, z. B. für Geschäftszwecke, Schuldenkonsolidierung oder Ausbildung.
- **Revolvierende Kredite und Überziehungskredite**: Revolvierende Kredite wie in der BISTA. Überziehungskredite sind Sollsalden auf laufenden Konten, eingeräumt oder nicht. Ob ein Konto als Einlage oder Überziehung zählt, entscheidet der Saldo am Monatsende.
- **Echte Kreditkartenkredite**: Kreditkartenforderungen, die nach Ablauf der zinsfreien Zeit verzinst werden. Unechte Kreditkartenkredite (zinsfrei) werden nicht gemeldet, da ihr Zins definitionsgemäß 0 % ist.
- **Tranchenkredite**: Der volle Kreditbetrag zählt bei Vertragsabschluss einmal als Neugeschäft; die Tranchen gehen bei Auszahlung in den Bestand ein.

### 5.5 Anfängliche Zinsbindung und Laufzeiten
- **Anfängliche Zinsbindung** (ZB): vertraglich festgelegter Zeitraum, in dem sich der Zinssatz nicht ändern kann. Ein an einen Referenzzins gekoppelter Satz („EURIBOR plus 2 %“) gilt als variabel.
- **Ursprungslaufzeit** (ZA): vereinbarte Gesamtlaufzeit bei Abschluss.
- **Restlaufzeit** und **nächste Zinsanpassung** (ZA 15–26): Zeit bis zur Fälligkeit bzw. bis zur nächsten möglichen Änderung des Zinssatzes, bezogen auf den Meldestichtag.

### 5.6 Besicherung
Ein Kredit gilt in der ZISTA als besichert, wenn Sicherheiten oder Garantien mindestens in Höhe des
Kreditbetrags bestellt sind. Zulässig sind die Sicherheiten der CRR (Art. 197–203). Das ist
**weiter als in der BISTA**, die nur Immobiliensicherheiten zählt. Der Status wird bei jeder
Neuverhandlung neu bestimmt.

## 6. Berechnung der Zinssätze

- **AVJ (annualisierter vereinbarter Jahreszinssatz)**: Umrechnung des vereinbarten Nominalzinses mit n Zinskapitalisierungen pro Jahr: AVJ = (1 + r/n)^n − 1. Geeignet bei regelmäßiger Kapitalisierung.
- **NDER (eng definierter Effektivzinssatz)**: Zinssatz, bei dem der Barwert aller Zahlungen (Zins und Tilgung) dem Kreditbetrag entspricht; Diskontierung mit (1 + i)^(−Tage/365). Entspricht dem Zinsanteil des Effektivzinses. Beispiel der Bundesbank: 10.000 € zu 10 % nominal, vierteljährliche Kapitalisierung, 5 Jahre ergibt NDER 10,3813 %.
- **APRC (effektiver Jahreszins, ZB 30 und 31)**: Gesamtkosten des Kredits nach Richtlinie 2008/48/EG Art. 3 Buchst. g, also Zinsen plus sonstige Kosten (Bearbeitung, Verwaltung, Dokumente, Garantien, Kreditversicherung). Bereitstellungsprovisionen bleiben außen vor.
- **Allgemeine Regeln**:
  - Bruttozinssätze vor Steuern, Jahr mit 365 Tagen, zwei bis vier Nachkommastellen.
  - Disagio und Agio zählen als Zinszahlung im Zeitpunkt der Auszahlung.
  - Zinssubventionen Dritter werden nicht abgezogen (Kunde zahlt 6 %, Dritter 4 %: gemeldet werden 10 %). Quersubventionen innerhalb des Instituts zählen.
  - Mitarbeitervorzugszinsen zählen mit; staatliche Prämien (z. B. Wohnungsbauprämie) nicht.
  - Kontoführungsgebühren und Bereitstellungsprovisionen gehen nicht in den Zinssatz ein.
  - Staffelzinsen: im Neugeschäft NDER oder behelfsweise geometrisches Mittel der Faktoren (1 + Zins); im Bestand der aktuell angewandte Satz.
- **Gewichtung**: Zinssätze je Position als volumengewichteter Durchschnitt (Bestand: Stichtagsvolumen; Neugeschäft: Neugeschäftsvolumen des Monats).

## 7. Ausweis ausgewählter Produkte (Auszug aus der Bundesbank-FAQ)

| Produkt | Behandlung |
| --- | --- |
| Tagesgeld | täglich fällige Einlage, ZB 01 bzw. 07 |
| Festgeld mit automatischer, vorab vereinbarter Prolongation | nur Bestand; Neugeschäft erst bei erneuter Abstimmung mit dem Kunden |
| Spareinlagen mit Kündigungsfrist | ZB 05 bzw. 06 (Bestand); während einer Kündigungssperrfrist über 3 Monate ZB 06 |
| Bonus- und Prämiensparen | Bonus erst ab Feststellung im Zinssatz berücksichtigen |
| Floater mit automatischer Anpassung | Neugeschäft nur bei Vertragsbeginn |
| Floater mit aktiver Neuverhandlung | jede Anpassung ist Neugeschäft, zusätzlich als neu verhandelt |
| Forward-Darlehen | Neugeschäft bei Vertragsabschluss, Bestand ab Valutierung |
| Repo / Wertpapierleihe gegen Barsicherheit (passiv) | Repogeschäft, ZA 05 / ZB 11 |
| Wertpapierleihe ohne Barsicherheit | nicht meldepflichtig |
| Schuldscheindarlehen (aktiv) | Kredit; Kauf eines bestehenden Schuldscheins ist kein Neugeschäft |
| Abtretung zwischen MFIs | kein Neugeschäft beim Erwerber |
| Aufstockung | Neugeschäft mit Restbetrag plus Aufstockung |
| Umschuldung mehrerer Kreditarten | nach Verwendungszweck, bei Mischung „sonstige Kredite“ |
| Händlerprovisionen (vom Institut erhalten) | fließen in den Zinssatz ein |
| Vermittlerprovisionen (vom Institut gezahlt), Bereitstellungsprovisionen, Drittsubventionen | nicht berücksichtigt |
| Akkreditive, Rahmenverträge | nicht erfasst; Inanspruchnahme aus Rahmenvertrag ist Neugeschäft in Höhe des Abrufs |
| Kredite mit verbundenen Derivaten | Derivat bleibt außen vor; im Bestand gilt der tatsächlich berechnete Zins |
| Einlagen mit derivativer Komponente | nur fester Zins plus garantierte Mindestverzinsung; ohne Kapitalgarantie nicht meldepflichtig |
| Bausparverträge | Sparphase als Einlage über 2 Jahre; Umwandlung in ein Darlehen ist Neugeschäft |
| Fusionen | übernommene Altbestände nur im Bestand, Neugeschäft nur bei Neuverhandlung |

Die Positionsangaben im FAQ-Dokument beziehen sich teils auf ältere Fassungen der Richtlinien;
vor Verwendung im Original prüfen.

## 8. Prüfungen der Bundesbank (Stand Meldemonat Juli 2025)

**Abweisungsprüfungen** (Meldung wird abgewiesen und muss neu eingereicht werden):

| Regel | Inhalt |
| --- | --- |
| XML | Validierung gegen das XSD-Schema |
| A_001 | Meldetermin ungültig (z. B. in der Zukunft) |
| A_002 | Für die Bankleitzahl besteht zum Termin keine Meldepflicht |
| A_003 | Negatives Volumen |
| A_004 | Volumen der Betragsklassen bei Unternehmenskrediten unter der Untergrenze (250 T€ bzw. 1.000 T€) |
| A_005 | „darunter“-Position (besichert, Selbständige) ohne Wert in der Hauptposition |
| A_006 | Neu verhandeltes Volumen (88–91) größer als Gesamtvolumen der zugehörigen Positionen (+1 T€ Toleranz) |
| A_007 | Volumen „Zinsbindung bis 1 Jahr, Ursprungslaufzeit über 1 Jahr“ (80–85) größer als Volumen mit Zinsbindung bis 1 Jahr |
| A_008 | Unterposition ohne gefüllte Oberposition |
| A_009 | Neugeschäft ohne vollständiges Paar aus Zins und Volumen (Ausnahmen ZB 01, 05, 06, 07, 12, 23, 30, 31, 32, 36) |
| A_010 | APRC (30, 31) und zugehörige Positionen (13–15, 16–19) nur gemeinsam |

**Plausibilitätsprüfungen** (Rückfrage mit Antwortfrist, seit Juni 2026 als Feedbackdatei in NExt):

| Regel | Inhalt |
| --- | --- |
| F_002 | Starke Zinsänderung zum Vormonat |
| F_003 | Neugeschäftsvolumen 0 (bedeutet unter 500 €) |
| F_004 | Volumen identisch zum Vormonat |
| F_005 | Zinssatz identisch zum Vormonat (vier Nachkommastellen) |
| F_006 | Kreditzins nicht positiv |
| F_012 | Gleiches Volumen in Ober- und Unterposition, aber unterschiedlicher Zins |
| F_013 | Neugeschäft ohne zugehörige ZA-Bestandsposition |
| F_015 | Kostenanteil im APRC weicht um mehr als 0,25 Prozentpunkte vom Vormonat ab |
| F_016 | APRC kleiner als gewichteter Zins der Unterpositionen (Toleranz 0,01 Pp.) |
| F_018 | Einlagenzins unter 0 % |
| F_019 | Rechnerischer Restzins zwischen Haupt- und Unterposition auffällig |
| F_024 | Repogeschäfte gemeldet |
| F_030 | Auffälliges Neugeschäftsvolumen im Vergleich zum Vormonat bzw. 24-Monats-Historie |
| F_031 | Position erstmals seit 24 Monaten gemeldet oder nicht mehr gemeldet |
| F_032 | Volumen über individueller Schwelle |
| M_001 | Auffälligkeit nach Machine-Learning-Modell |

## 9. Einreichung über NExt

- Seit **01.02.2026** werden alle Meldungen und Korrekturen (auch für frühere Termine) über NExt angenommen. Keine Parallelphase mit dem ExtraNet.
- Inhalt und XML-Format bleiben gleich, nur der **Dateiname** ändert sich:
  `ZISTA.<P|T>.M.<RIAD-Code>.<JJJJMMTT>[.<Message-ID>].<xml|zip>`, z. B. `ZISTA.P.M.DE12345.20260131.xml`. Der Termin ist der letzte Kalendertag des Berichtsmonats. Eine ZIP-Datei darf nur eine XML-Datei enthalten.
- Rückmeldungen als Feedbackdateien (PDF) unter „Einreichungen und Status“: `DQI` (inhaltliche Rückfragen), `RMNDR` (Erinnerung), `MSG_VLDTN` (Annahme oder Abweisung). Eine DQI-Datei kann ausgefüllt unverändert wieder eingereicht werden.
- Rollen: User Manager für das Arbeitsgebiet „Finanzielle Statistiken“, Nutzer für das Fachthema „MFI-Zinsstatistik“. Testumgebung: at.next.bundesbank.de, im XML-Header `stufe="Test"`.

## 10. Abgabetermine 2026 (Bundesbank)

| Berichtsmonat | Abgabe bis |
| --- | --- |
| Dezember 2025 | 15.01.2026 |
| Januar 2026 | 12.02.2026 |
| Februar 2026 | 12.03.2026 |
| März 2026 | 15.04.2026 |
| April 2026 | 15.05.2026 |
| Mai 2026 | 12.06.2026 |
| Juni 2026 | 13.07.2026 |
| Juli 2026 | 13.08.2026 |
| August 2026 | 11.09.2026 |
| September 2026 | 13.10.2026 |
| Oktober 2026 | 12.11.2026 |
| November 2026 | 11.12.2026 |
| Dezember 2026 | 15.01.2027 |

Termine für 2027 stehen bei Erstellung noch nicht vollständig fest; auf der
[Bundesbank-Seite](https://www.bundesbank.de/de/service/meldewesen/bankenstatistik/mfi-zinsstatistik-612596) prüfen.

## 11. Offene Punkte und Beobachtung

- **Leitlinie EZB/2026/25** (beschlossen 11.09.2026) ändert die Leitlinie EZB/2021/11 technisch. Auswirkungen auf die ZISTA-Meldung der Banken sind nicht bekannt; die Leitlinie richtet sich an die Zentralbanken.
- **Neue Verbraucherkreditrichtlinie (EU) 2023/2225** ab 20.11.2026: möglicher Einfluss auf den APRC-Verweis.
- **Änderungen der Richtlinien 01.07.2026 gegenüber 01.01.2026**: im PDF am Rand markiert, hier nicht einzeln ausgewertet.
