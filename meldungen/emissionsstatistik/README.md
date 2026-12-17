# Emissionsstatistik über Schuldverschreibungen (EMISO)

Kontext für ein Gemini Notebook zur Emissionsstatistik der Deutschen Bundesbank.
Stand der Recherche: 17.12.2026.

| Datei | Inhalt | Im Notebook als |
| --- | --- | --- |
| [kontext.md](kontext.md) | Fachlicher Kontext: Rechtsrahmen, Meldepflichtige, Erfassungsbereich, Vordrucke, Definitionen, Bewertung, Sonderfälle, Schlüsseltabellen, Meldeweg | Quelle |
| [quellen.md](quellen.md) | Register aller offiziellen Dokumente mit Link, Datum und Gültigkeitsstatus | Quelle |
| [notebook-anweisungen.md](notebook-anweisungen.md) | Systemanweisung (Rolle, Regeln, Antwortformat) für das Notebook | Anweisung / Skill |

## Notebook aufbauen

1. `kontext.md` und `quellen.md` als Quellen hinzufügen.
2. Zusätzlich die **gültigen** Originaldokumente aus `quellen.md` als Quellen hochladen (mindestens):
   - Richtlinien, SoVö 1 Kap. 9, Stand 01.07.2026
   - FAQ, Stand 17.12.2021
   - XML-Formatbeschreibung, gültig ab Berichtsmonat 10/2019
   - Anordnung Mitteilung Nr. 8002/2012
   - Rundschreiben 41/2019 und 69/2024
   - Leitlinie (EU) 2022/971
3. Den Text aus `notebook-anweisungen.md` als Notebook-Anweisung bzw. Gem-Systemprompt einfügen.

## Pflege

- Die Richtlinien werden als Teil der SoVö 1 regelmäßig neu gefasst (zuletzt 01/2026 und 07/2026). Bei neuer Fassung Datum in `quellen.md` und Seitenverweise in `kontext.md` prüfen.
- Neue Rundschreiben: [Rundschreiben-Suche Emissionsstatistik](https://www.bundesbank.de/action/de/730314/bbksearch?tfi-730324=586690).
- Offene Punkte: genauer NExt-Umstellungstermin der Emissionsstatistik; die Bundesbank-Seite „Rechtliche Grundlagen“ nennt noch die aufgehobene Leitlinie (EU) 2021/834.
