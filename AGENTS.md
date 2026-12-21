# AGENTS.md

Hinweise für alle, die in diesem Repository arbeiten, Menschen wie KI-Agenten.

## Projekt

Seminararbeit (Reflexion, 15–20 Seiten) im Seminar „Vom Innovationsproblem zur
Managemententscheidung“ (Prof. Dr. Christoph Buck, THA, WiSe 2026/27) zum Case
Timber Systems. Abgabe: 19.01.2027, 12:00 Uhr, via Moodle.

## Git-Workflow

- **Nie direkt auf `main` arbeiten.** Lege für jede Änderung zuerst einen neuen
  Branch an, z. B. `git switch -c kapitel-feedback-woche-3`.
- Änderungen kommen nur über einen Pull Request nach `main`.
- Branch-Namen kurz und beschreibend, Kleinbuchstaben mit Bindestrichen.
- Commit-Messages auf Deutsch, im Imperativ („Feedback aus Woche 3 ergänzen“).

## Aufbau

- `Seminararbeit.tex`: Hauptdatei mit Titelblatt-Daten und Reihenfolge der Kapitel
- `kapitel/`: ein File pro Kapitel; Kapitel 3–7 folgen je Woche dem Schema
  Vorgehen, Vorbereitung, Erkenntnisse, Feedback, Learnings (Vorgabe Vorlesung 0)
- `Literatur_Abschlussarbeit.bib`: Literatur (biblatex/biber, authoryear)
- `THA-Abschlussarbeit.sty`, `i18n/`: THA-Vorlage, nur bei Bedarf anpassen

## Bauen

```sh
make          # erzeugt Seminararbeit.pdf (braucht TeX Live mit biber)
make clean
```

Die GitHub Action baut das PDF bei jedem Push und legt es als Artefakt ab.

## Inhaltliche Regeln

- Offene Stellen sind mit `\TODO{...}` markiert (rot im PDF). Finden mit
  `grep -rn "TODO" kapitel/ Seminararbeit.tex Literatur_Abschlussarbeit.bib`.
  Vor der Abgabe alle füllen und `\showtodosfalse` setzen.
- Maßgeblich für alle Inhalte und Zahlen ist das finale Pitch-Deck vom
  20.12.2026. Ältere Abgaben (Arbeitsaufträge 1–4) sind überholt und dienen nur
  dazu, die Entwicklung in der Reflexion nachzuzeichnen.
- Keine Fakten, Zahlen oder Feedbackinhalte erfinden. Jede Zahl braucht eine
  Quelle im Literaturverzeichnis.
- Die Reflexion ist eine persönliche Leistung: Texte in der Ich-Form des Autors,
  KI-Nutzung wird in Abschnitt 8.3 offengelegt.
