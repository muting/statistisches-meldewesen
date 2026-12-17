# Zahlungsverkehrsstatistik (ZVS)

Gemini-Notebook-Kontext für die ESZB-Zahlungsverkehrsstatistik, wie sie die Deutsche Bundesbank auf Grundlage
der EZB-Verordnung 1409/2013 (i. d. F. EZB/2020/59) erhebt. Stand: 17.12.2026.

## Dateien

| Datei | Zweck | Im Notebook als |
| --- | --- | --- |
| [kontext.md](kontext.md) | Aufbereiteter Fachkontext: Rechtsrahmen, Meldekreis, Schemata, Fristen, Begriffe, Zuordnungsregeln, Betrug, Geografie, Technik | Quelle |
| [quellen.md](quellen.md) | Verzeichnis aller aktuell gültigen offiziellen Dokumente mit Link, Herausgeber und Stand | Quelle |
| [anweisungen.md](anweisungen.md) | Rollen- und Antwortanweisungen für das Notebook | Systemanweisung / Notiz |

## Notebook aufsetzen

1. `kontext.md` und `quellen.md` als Quellen hochladen.
2. Zusätzlich die Original-PDFs aus `quellen.md` als Quellen hinzufügen, mindestens:
   Allgemeine Richtlinien (01.07.2026), Mitteilungen 8001/2021 und 8002/2021, FAQ (10.02.2023),
   FAQ NExt (22.09.2026) und die VO (EU) 2020/2011.
   Die Excel-Dateien (Meldeschemata, Anhänge, Prüfregeln) als Google Sheets importieren, wenn das Notebook sie lesen soll.
3. Den Inhalt von `anweisungen.md` als Systemanweisung bzw. angeheftete Notiz übernehmen.

## Pflege

Die Bundesbank aktualisiert vor allem Richtlinien, Anhang 2 (Schemes/MCC), Prüfregeln und Abgabetermine.
Bei jeder Aktualisierung `quellen.md` (Stand-Spalte) und die betroffenen Abschnitte in `kontext.md` anpassen.
Einstieg: [Bundesbank, Zahlungsverkehrsstatistik](https://www.bundesbank.de/de/service/meldewesen/bankenstatistik/zahlungsverkehrsstatistik-613524).

Instant Payments werden in einem eigenen Ordner behandelt.
