# InstantPayments – Meldung nach Art. 15 Abs. 3 SEPA-Verordnung

Gemini-Notebook-Kontext für die **Meldepflichten aus der Instant-Payments-Verordnung (IPR)**:
Entgelte für Überweisungen, Echtzeitüberweisungen und Zahlungskonten sowie Anzahl der wegen
gezielter finanzieller restriktiver Maßnahmen verweigerten Echtzeitüberweisungen.

| | |
| --- | --- |
| Rechtsgrundlage | Art. 15 Abs. 3 VO (EU) Nr. 260/2012 (SEPA-VO) i. d. F. der VO (EU) 2024/886 (IPR) |
| Meldeformat (EU) | Durchführungsverordnung (EU) 2025/1979 (ITS, Meldebögen S 01.01 – S 04.00) |
| Zuständig in DE | **BaFin** (nicht die Bundesbank) |
| Meldeweg | BaFin-MVP-Portal, Fachverfahren „Verbraucherschutz“ |
| Format | xBRL-CSV nach EBA-Taxonomie (Framework PAY, Modul SEPAIPR) oder BaFin-Excel-Vorlage (.xlsm) |
| Turnus | jährlich, Berichtszeitraum = Kalenderjahr |
| Nächster Termin | **9. April 2027** für Berichtsjahr 2026 |

## Dateien

| Datei | Zweck |
| --- | --- |
| [`kontext.md`](kontext.md) | Fachlicher Kontext für das Notebook: Rechtsrahmen, Meldepflichtige, Meldebögen, Definitionen, Fristen, Meldeweg, FAQ |
| [`quellen.md`](quellen.md) | Alle offiziellen Dokumente mit Link, Herausgeber, Stand und Gültigkeit |
| [`gemini-anweisungen.md`](gemini-anweisungen.md) | Anweisungen/Skill-Prompt für das Gemini Notebook |

## Nutzung im Gemini Notebook

1. `kontext.md` und `gemini-anweisungen.md` als Quellen hochladen.
2. Die in `quellen.md` als **Kernquelle** markierten Dokumente (PDF/Webseite) zusätzlich als Quelle hinzufügen.
3. `gemini-anweisungen.md` als Notebook-Anweisung verwenden.

Stand der Recherche: 17.12.2026.
