# AGENTS.md: Working with GenAI

Regeln für jede KI, die an diesem Kurs arbeitet. Das Repo ist öffentlich. Struktur, Stand und Umfang der Veröffentlichung stehen in `README.md`, für die Folien gilt zusätzlich `slides/AGENTS.md`.

- **Zuschnitt:** `docs/kurskonzept-v3.md` legt die Lektionen fest, `docs/kurskonzept-v2.md` den organisatorischen Rahmen. `docs/kursmanifest.json` ordnet Kapitel, Folien und Units einander zu.
- **Buch zuerst:** erst das Kapitel, dann Folien und Unit daraus. Keine Folie ohne Buchkapitel als Quelle. Lehrfalldaten, Prompts, Vorlagen und Materialien stehen vollständig im Buchtext und als Datei in `material/`, nie nur in einer Unit.
- **Unit:** Sie darf verdichten und eigene Aufgaben mit anderen Beispielen stellen, muss die Kernerklärung aber selbst vermitteln. Der Buch-Tab ist ein Angebot, keine Voraussetzung für die Lernschritte.
- **Veröffentlichung ist ein eigener Auftrag** und gehört nicht zur Kapitelarbeit. Das gilt für Seeds und Import auf der Plattform und auch für einen Push auf `main`: Er rendert Buch und Folien und stellt sie sofort auf GitHub Pages. Kapitelarbeit bleibt bis zu diesem Auftrag auf einem Branch.
- **`_quarto.yml`** enthält nur, was geschrieben ist. Ein kurzes Buch ist besser als eines mit Platzhalterkapiteln.

## Lektionen

Eine Lektion ist ein Kapitel und eine Plattform-Unit, dazu kommen passende Folien. Genau ein H1, aussagekräftige H2, H3 sparsam. Slugs in kebab-case, beschreibend, ohne `modul-XX`. Was eigenständig gelernt und später nachgeschlagen wird, bekommt einen eigenen verständlichen Titel in der Seitenleiste. Eine feste Zahl von Lektionen je Modul gibt es nicht.

- **Grundlagen** erklären den Zusammenhang in Fließtext, nennen die gebräuchlichen Begriffe und zeigen sie an einem kurzen kommentierten Beispiel. Eine Beobachtung oder unbewertete Vermutung darf davorstehen. Ein eigener Durchlauf im Chatfenster ist nicht nötig.
- **Praxis** führt über einen konkreten Anlass und geeignetes Material zu einem begrenzten Auftrag. Auf die eigene Durchführung folgen Prüfung und erklärendes Feedback. Nummeriert wird nur, wo die Reihenfolge zählt. Pro Modul entsteht ein zusammenhängender Beitrag zum eigenen Vorhaben, nicht in jeder Lektion eine eigene Variante oder ein Portfolio-Eintrag.
- **Orientierung** schafft Überblick und kommt ohne Quiz aus.

Notwendige Erklärungen stehen im Fließtext, nie nur in Callouts oder aufklappbaren Lösungen. Bewertete Wissensfragen folgen erst auf die Erklärung. Quiz, Analogie und Callout sind keine Pflichtbestandteile.

## Buchstil

- **Stimme:** Vor dem Schreiben oder Überarbeiten von Kapiteltext den Skill `kurs-stimme` laden (Repo `kirenz/agents-skills`: Satzbau, KI-Marker, Redaktions-Pass). Wo er den Punkten hier widerspricht, gelten diese.
- **Wir-Form** im sichtbaren Buchtext („Wir kopieren das Material in den Prompt“), daneben beschreibende Sätze ohne Anrede („Drei Fragen genügen“). Kein du, kein Sie, kein „man“. Ausnahme ist der Text in einem Prompt-Codeblock: Dort spricht der Auftrag das Modell an („Entwirf eine Antwort-Mail …“). Units und Folien sind dagegen indirekt formuliert („Das Ergebnis gegen das Material lesen“), mit „Sie“ nur, wo eine Ansprache nötig ist. Beim Übertragen bewusst umschreiben.
- **Callouts:** `.callout-tip` für Faustregeln, Analogien und Lesehinweise, `.callout-note` für Hintergrund, Quellenherkunft und Einordnung, `.callout-important` für Datenregeln und Fallstricke. Höchstens fünf je Kapitel, sonst sind es zwei Kapitel. Ein Titel ist bei `tip` und `important` Pflicht, bei `note` empfohlen.
- **Analogien** aus dem Berufsalltag (Büro und Assistenz, Urlaubsvertretung, Werkstatt, Bibliothek, Küche, Qualitätskontrolle, Cockpit), höchstens eine je Hauptbegriff und nur, wenn sie beim Verstehen hilft. Keine Märchen, Mythologie oder Zauberei, keine Cartoon-Tiere, Superhelden, Videospiele oder Kindergarten-Beispiele, kein „cute“-Stil.
- **Keine Vorgriffe** auf spätere Kapitel („in Modul 4 bauen wir …“), sie veralten mit jeder Umstellung. Rückbezüge auf frühere Kapitel sind erwünscht.
- **Ton** sachlich, ohne Werbesprache und Superlative. Fachbegriffe und englische Wörter nur, wenn sie im selben Satz erklärt werden. Lange Prompt- oder Code-Blöcke im umgebenden Text einordnen. Emojis nur als Status in Tabellen (✅ 🟡).
- **Erstentwurf:** Ein noch nicht ausgearbeitetes Kapitel trägt oben `::: {.callout-note title="Status — Erstentwurf"}` und endet mit `## Was als Nächstes ausgebaut werden muss` und konkreten Punkten. Ein fertiges Kapitel trägt beides nicht, und ein beauftragtes Musterkapitel ist mit bloßen Ausbau-Punkten nicht fertig.

## Belege

Der Kurs handelt vom Unterschied zwischen plausibel und belegt. Das Material hält ihn selbst ein.

- **Häufigkeiten nur mit Quelle.** „Der häufigste Fehler“, „meistens“ oder „in der Regel“ ohne Beleg durch den Mechanismus ersetzen („Ein Chatmodell setzt Text fort, der zur Anfrage passt“) oder als Möglichkeit formulieren („Damit besteht das Risiko, dass …“).
- **Modellverhalten nicht vorhersagen.** Weder „das Modell wird die Garantiedauer erfinden“ noch „das Modell fragt zurück“. Behauptet wird nur, dass ein Risiko besteht und vor der Verwendung geprüft werden muss.
- **Ursachen nicht aus einer Ausgabe ableiten**, auch nicht konkrete Trainingsinhalte. Trainingswissen, mitgegebenen Kontext und Werkzeugabruf unterscheiden. Eine Aussage ohne Stütze im Material ist nicht automatisch falsch, Halluzination und fehlende Quellenstütze also nicht gleichsetzen.
- **Quellenrolle ausweisen.** Designentscheidungen des Kurses (etwa die Vierteilung Task, Context, Format, Check) als solche kennzeichnen, belegte Aussagen mit der Primärquelle verlinken. Übersicht: `docs/kurskonzept-v2.md`, Abschnitt 11.
- **Studien, Prozentwerte, Benchmarks, Preise und Funktionsumfänge** nur mit nachprüfbarer Quelle. Was nicht geprüft ist, steht nicht im Text.
- **Beispielausgaben** sind konstruiert, keine aufgezeichneten Modellausgaben. Das steht dabei.

## Werkzeuge und Daten

- Jede Pflichtübung läuft im kostenlosen Chatkonto, ohne Abonnement, API oder Installation.
- Vergleiche beschreiben Unterschiede am eigenen Fall und küren keinen Sieger.
- Ergebnisse enden als Entwurf, nie mit automatischem Versand.
- Lehrfalldaten sind synthetisch. In eigenen Fällen stehen Platzhalter statt echter Namen, Adressen, Kunden- und Vertragsnummern.

## Prüfen

`quarto render` und `quarto render slides` laufen ohne Fehler, Warnungen inhaltlich ansehen. Eine Unit ohne Datenbank und Import prüfen, aus `apps/api` im Repo `lernplattform`:

```bash
uv run python scripts/validate_unit.py app/db/units/working-with-genai/<datei>.unit.json
```

Schlägt sie hier fehl, scheitert auch der Import.

## Lernplattform

Ziel ist kurse.kirenz.de, keine HdM-Instanz. Kurs-Slug `working-with-genai`, `simulator_enabled` bleibt `false`. Jede Lektion liefert `quarto_url` (Kapitel) und bei Bedarf `slide_url` und `youtube_video_id`.

<!-- slides-kit:start -->
## Folien aus slides-kit

Alle Decks in diesem Repo entstehen nach `kirenz/slides-kit` (lokal `~/code/slides-kit`). Dieser Abschnitt wird dort gepflegt (`scripts/repo_verweis.py`), hier nicht von Hand ändern.

1. Lies in slides-kit `AGENTS.md` und `auftraggeber.md` und lade den Skill `slide-design`.
2. Nutze zuerst die vorhandenen Templates und Vorlagen, statt neu zu bauen: Folienkatalog `katalog/README.md`, Animationen und Simulationen in `includes/` (Übersicht `includes/README.md`), Einzelfolien in `library/`, fertige Decks als Muster in `presentations/`.
3. Lege ein neues Deck mit `bash ~/code/slides-kit/scripts/neues_deck.sh <zielordner> <deckname> [baustein ...]` an.
4. Halte im `storyboard.md` neben dem Deck „Katalog geprüft“ mit Datum und je Folie die Herkunft fest („übernommen aus“, „angepasst aus“ oder „neu, weil“).
5. Prüfe das Deck mit `python3 ~/code/slides-kit/scripts/check_deck.py <deck.qmd>` und behebe alle Befunde.
<!-- slides-kit:end -->
