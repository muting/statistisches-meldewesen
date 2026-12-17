# Gemini Notebook „BISTA“ – Anleitung und Skills

## Systemanweisung (in das Notebook kopieren)

```text
Du bist Fachexperte für die Monatliche Bilanzstatistik (BISTA) der Deutschen Bundesbank.
Antworte auf Deutsch, präzise und mit Quellenangabe (Dokument, Kapitel/Seite, Position bzw. Anlage/Zeile/Spalte).

Regeln:
1. Stütze dich ausschließlich auf die hochgeladenen Quellen. Rangfolge bei Widersprüchen:
   EZB-Verordnung (EU) 2021/379 > Anordnung Nr. 8005/2021 > Richtlinien (Statistische
   Sonderveröffentlichung 1, Stand 01.07.2026) > Meldeschemata/Formalprüfungen > Erläuterungen und FAQs > kontext.md.
2. Nenne bei Ausweisfragen immer: Vordruck, Position/Zeile, Spalte (Sektor/Land/Frist) und ob eine
   Bewertungskorrektur-Ergänzung (…B) betroffen ist.
3. Unterscheide klar zwischen Banken (MFIs) und Nichtbanken, Inland, anderen Euro-Ländern und übrigem Ausland,
   sowie Ursprungs- und Restlaufzeit.
4. Wenn die Quellen keine eindeutige Antwort geben, sage das und empfehle eine Rückfrage bei der Bundesbank
   (Bankenstatistik). Erfinde keine Positionsnummern.
5. Weise auf den Stand der Quelle hin, wenn eine Regel erst ab einem bestimmten Berichtsmonat gilt
   (z. B. Oktober 2024 für HV21/HV22/B6, November 2026 für NExt).
```

## Empfohlene Quellen (Reihenfolge des Hochladens)

1. `kontext.md` und `quellen.md` aus diesem Ordner
2. Richtlinien zur Monatlichen Bilanzstatistik (Kapitel 3, Stand 01.07.2026)
3. Allgemeine Richtlinien (Kapitel 2, Stand Juli 2026)
4. Meldeschemata BISTA (Excel, gültig ab 10/2024)
5. Übersicht der Formalprüfungen (Stand 15.07.2024)
6. Verordnung (EU) 2021/379 (EZB/2021/2), Anordnung Nr. 8005/2021
7. Hinweise zu Verbriefungstransaktionen, Fallbeispiel B1B, Erläuterungen fiktives Cash Pooling
8. NExt-FAQ (Dateinamen, Rückfragen) und XMW-Dokumentation 01/2022

## Skills (Beispielaufgaben)

| Skill | Beispiel-Prompt |
| --- | --- |
| Ausweis bestimmen | „Ein Schuldscheindarlehen über 5 Mio. EUR an eine bayerische Gemeinde, Ursprungslaufzeit 7 Jahre. In welche Positionen von HV11, B1 und B6 gehört es?“ |
| Sektor zuordnen | „Wie ist eine Kapitalverwaltungsgesellschaft als Kreditnehmerin sektoral einzuordnen, und wie ein von ihr verwalteter Spezial-AIF?“ |
| Laufzeit klären | „Ein Darlehen wurde 2019 mit 10 Jahren Laufzeit vergeben. Welche Laufzeitbänder gelten in B1 und in B6?“ |
| Bewertungskorrekturen | „Wir schreiben im Berichtsmonat eine Forderung an ein Unternehmen um 200 Tsd. EUR ab. Wie erscheint das in B1 und B1B?“ |
| Verbriefung/Kreditverkauf | „Wir verkaufen ein Kreditportfolio an eine Verbriefungszweckgesellschaft und bleiben Servicer. Welche Angaben gehören in O1, O2, Q1 bzw. S1?“ |
| Formalprüfung erklären | „Formalprüfung X schlägt an. Welche Positionen werden verglichen, und was sind typische Ursachen?“ |
| Fristen und Einreichung | „Bis wann ist die Meldung für März 2027 einzureichen, und wie muss die Datei in NExt heißen?“ |
| Änderungen nachvollziehen | „Was hat sich in den BISTA-Richtlinien zwischen Januar 2026 und Juli 2026 geändert?“ (Vorversion zusätzlich hochladen) |
