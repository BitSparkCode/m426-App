# Session 05: Versionsverwaltung mit Git und GitHub

DI 12.01.2027, 18:00–21:15. Remote über MS Teams. Vier Lektionen.<br>
DO 14.01.2027, 18:00–21:15. SOL. Vier Lektionen.

[Zur Kursübersicht](../README.md)

## Ablauf

| Termin | Zeit | Inhalt |
|---|---|---|
| DI 12.01. | 18:00–18:45 | Teile 1 und 2: warum Versionsverwaltung, Grundkonzepte (Aufgabe 1) |
| | 18:45–19:30 | Teil 3: Grundbefehle (Aufgabe 2) |
| | 19:45–20:30 | Teile 4 und 5: Remote Repository und Änderungen (Aufgaben 3 und 4) |
| | 20:30–21:15 | Teil 6: Branches (Aufgabe 5) |
| DO 14.01. | 18:00–18:45 | Teil 7: Merge-Konflikte (Aufgabe 6) |
| | 18:45–19:30 | Teil 8: Pull Requests (Aufgabe 7) |
| | 19:45–20:30 | Teile 9 und 10: Best Practices und Teamarbeit (Aufgaben 8 und 9) |
| | 20:30–21:15 | Teil 11: Troubleshooting (Aufgabe 10) |

Teil 12 ist freiwillig. Lösen Sie das Arbeitsblatt in einem Übungs-Repository. Aufgabe 9 lösen Sie zu zweit mit einer Person aus Ihrem Projektteam. Laden Sie sie dafür unter Settings, Collaborators in Ihr Übungs-Repository ein.

## Lernziele

Sie können:

- Verstehen: Den Nutzen von Versionsverwaltung im Team erklären.
- Verstehen: Zentrale und dezentrale Versionsverwaltung unterscheiden.
- Anwenden: Den Ablauf add, commit, push, pull ausführen.
- Anwenden: Mit Branches arbeiten und Merge-Konflikte lösen.
- Anwenden: Einen Pull Request erstellen, prüfen und mergen.

## Theorie

**Drei Bereiche.** Arbeitsverzeichnis (Ihre Dateien), Staging Area (vorgemerkte Änderungen), lokales Repository (gespeicherte Commits). Dazu kommt das Remote Repository auf GitHub.

| Befehl | Wirkung |
|---|---|
| `git init` / `git clone URL` | Repository anlegen oder kopieren |
| `git status` | Zustand der Dateien anzeigen |
| `git add datei` | Änderung in die Staging Area übernehmen |
| `git commit -m "Text"` | Commit im lokalen Repository speichern |
| `git push` / `git pull` | Commits hochladen oder holen |
| `git checkout -b name` | Branch erstellen und wechseln |
| `git merge name` | Branch in den aktuellen Branch übernehmen |
| `git log --oneline` | Historie anzeigen |

**Merge-Konflikt.** Zwei Branches ändern dieselbe Zeile. Git markiert die Stelle mit `<<<<<<<`, `=======` und `>>>>>>>`. Sie entscheiden, was bleibt, entfernen die Markierungen und committen.

**Pull Request.** Antrag, einen Branch in `main` zu übernehmen. Eine zweite Person prüft die Änderung, bevor gemergt wird.

## Material

- [Arbeitsblatt zum Ausfüllen (Word)](Session%2005%20Arbeitsblatt.docx)
- [Git herunterladen](https://git-scm.com/downloads)
- [Pro Git (Deutsch)](https://git-scm.com/book/de/v2)

## Abgabe

Ausgefülltes Arbeitsblatt mit Link zum Repository in Teams bis SA 16.01.2027, 08:30.
