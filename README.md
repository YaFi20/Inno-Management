# Seminararbeit: Reflexion zum Proposal für Timber Systems

Reflexion im Seminar „Vom Innovationsproblem zur Managemententscheidung“
(THA, WiSe 2026/27), gebaut auf der LaTeX-Vorlage der THA für Abschlussarbeiten.

- Abgabe: **19.01.2027, 12:00 Uhr** via Moodle
- Umfang: 15–20 Seiten, je Woche Vorgehen, Vorbereitung, Erkenntnisse, Feedback, Learnings

## Bauen

```sh
make        # erzeugt Seminararbeit.pdf
make clean  # löscht Hilfsdateien
```

Benötigt eine TeX-Live-Installation mit `biber` und `latexmk`. Alternativ das
PDF aus dem Artefakt der GitHub Action „PDF bauen“ laden.

## Offene Stellen

Alle Lücken sind im Text mit `\TODO{...}` markiert und erscheinen im PDF rot:

```sh
grep -rn "TODO" kapitel/ Seminararbeit.tex Literatur_Abschlussarbeit.bib i18n/de.tex
```

Arbeitsregeln für das Repository stehen in [AGENTS.md](AGENTS.md).
