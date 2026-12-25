# AGENTS.md: Folien für „Working with GenAI“

- **Bestehende Decks** behalten ihren Stil. Dafür gelten beide Abschnitte unten.
- **Neue und umgebaute Decks** entstehen im Hausstil nach `kirenz/slides-kit`, Ablauf im Abschnitt „Folien aus slides-kit“ der [`../AGENTS.md`](../AGENTS.md). Dafür gilt von hier nur der nächste Abschnitt.

## Inhalt und Ansprache

- Buch zuerst, ein Deck je Lektion in derselben Ordnerstruktur wie das Kapitel. Das fertige Kapitel didaktisch verdichten, keine Absätze kopieren. Ergänzungen zuerst im Buch festhalten.
- Die Länge folgt dem Lernziel, ein kurzes Deck ist in Ordnung. Eine Aussage oder Aufgabe je Folie, verständliche Titel. Grundlagen bekommen Erklärung und kommentiertes Beispiel, Praxis etwa ein sichtbares Ergebnis, eine Gegenüberstellung oder einen geführten Auftrag mit Auswertung. Arbeitsphasen und Portfolio-Folien nur mit klarem Zweck.
- Sichtbarer Text und Sprecherhinweise sind indirekt formuliert, bei nötiger Ansprache mit „Sie“. Kein wir und kein du außerhalb kopierbarer Prompts.
- Jede inhaltliche Folie hat `::: {.notes}` mit ausformulierter Moderation, Zeit und erwarteten Antworten. Bei einer Live-Demo stehen dort die Schritte und der Ausweg bei fehlendem Konto. Nur Videos verlinken, die es schon gibt.
- Produkt- und Rechtsaussagen direkt an der Stelle mit Quelle verlinken, keine erfundenen Zitate. Beispielantworten als konstruiert kennzeichnen.
- Übungen kommen ohne Zusatzkauf aus, Varianten sind als optional markiert. Der Stoff darf anspruchsvoll sein, die Bedienung bleibt geführt.
- Vorhandene Bilder aus `../../images/` verwenden, keine Platzhalter und keine neuen Personenporträts.

## Technik der bestehenden Decks

- Konfiguration aus `_quarto.yml`. Im Deckkopf stehen `title`, `subtitle` (Modul und Lektion) und `book-source` (relativer Buchpfad).
- Klassen: `.stage`, `.kicker`, `.two-col`, `.card`, `.accent`, `.small`, `.sources`, dazu `.columns`, `.column`, `.fragment` und `.notes` aus Quarto. Keine neuen Plugins oder CSS-Abhängigkeiten.
- Diagramme als einfache Mermaid-Flows oder als Tabellen und Spalten.

Was vor einer Veröffentlichung geprüft wird, steht in [`../README.md`](../README.md) unter „Gemeinsame Durchsicht steht aus“. Die Freigabe muss den jeweiligen Umfang abdecken.
