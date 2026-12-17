# AUSTA – Auslandsstatus der Banken (MFIs)

Gemini-Notebook-Kontext für die monatliche Meldung des Auslandsstatus an die Deutsche
Bundesbank. Stand: 17.12.2026.

| Datei | Zweck |
| --- | --- |
| [kontext.md](kontext.md) | Fachliche Zusammenfassung: Rechtsgrundlagen, Meldepflichtige, Vordrucke, Gliederungen, Positionen, Fristen, NExt-Einreichung |
| [quellen.md](quellen.md) | Verzeichnis aller offiziellen Dokumente mit Link, Herausgeber, Stand und Gültigkeitsstatus |
| [notebook-anweisungen.md](notebook-anweisungen.md) | Anweisung (System-Prompt) für das Notebook |

## Notebook aufbauen

1. Neues Gemini Notebook „AUSTA“ anlegen und `notebook-anweisungen.md` als Anweisung hinterlegen.
2. `kontext.md` als erste Quelle hochladen.
3. Aus `quellen.md` alle Dokumente mit Status **gültig** als Quelle hinzufügen (PDF/XLSX
   herunterladen oder Link einfügen). Mindestens:
   - Richtlinien zum Auslandsstatus, StatSo 1 Kap. 5 (Stand 01.07.2026)
   - Mitteilung Nr. 8006/2021
   - Verordnung (EU) 2021/379
   - Verzeichnisse StatSo 1 Kap. 16 und Kundensystematik StatSo 2 (Stand 01.07.2026)
   - Vordrucke Inland (XLSX) und Filialen/Töchter (XLSX), Formalprüfungen (XLSX)
   - FAQ NExt (Version 1.3) und „Bearbeitung von Rückfragen in NExt“
4. Dokumente mit Status „ersetzt“ nur hinzufügen, wenn historische Fragen beantwortet werden sollen.

## Pflege

- Halbjährlich (Januar und Juli) prüfen, ob neue Fassungen der Richtlinien, Verzeichnisse
  und Kundensystematik erschienen sind, und `quellen.md` sowie die Seitenverweise in
  `kontext.md` anpassen.
- Neue Rundschreiben zum Auslandsstatus in `quellen.md`, Abschnitt 5, ergänzen.
