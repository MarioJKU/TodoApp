# TodoApp - Meine Todo-Liste für SE
Einfache Aufgabenverwaltung für Übung 4.

---

## Beantwortung der Fragen (Übung 4 - Git)

### Szenario 1: Ein neüs Projekt erstellen
- **Unterschied Working Directory, Staging Area und Repository:** Working Directory ist der lokale Arbeitsordner, Staging Area (Index) ist der Zwischenspeicher für den nächsten Commit, und das Repository (.git) speichert daürhaft alle Commits und die Historie.
- **Warum git add vor git commit?** Damit gezielt ausgewählt werden kann, welche Änderungen in den nächsten Commit kommen und logische Einheiten getrennt bleiben.
- **Was wird in einem Commit gespeichert?** Ein SHA-1-Hash, ein Snapshot der gestagten Dateien, Verweise auf Vorgänger-Commits, Autor, Zeitstempel und Commit-Nachricht.

### Szenario 2: Änderungen nachvollziehen
- **Was zeigt git diff?** Die zeilenweisen Unterschiede (+ / -) zwischen Working Directory und Staging Area bzw. letztem Commit.
- **Unterschied git diff vs. git diff --staged:** git diff zeigt ungestagte Änderungen, git diff --staged zeigt bereits mit git add vorgemerkte Änderungen.
- **Warum aussagekräftige Commit-Nachrichten?** Damit man später schnell versteht, was und warum geändert wurde, wichtig für Code-Reviews, Fehlersuche und Rollbacks.

### Szenario 3: Einen Fehler rückgängig machen
- **Unterschied git restore vs. git restore --staged:** git restore verwirft lokale Änderungen im Working Directory, git restore --staged entfernt Änderungen aus der Staging Area, behält sie aber im Arbeitsverzeichnis.
- **Welche Änderungen gehen verloren?** Bei git restore gehen alle nicht committeten und nicht gestagten Änderungen der Datei im Working Directory verloren.

### Szenario 4: Ein neüs Feature entwickeln (Branching)
- **Warum Branches?** Um Features, Fixes oder Experimente isoliert zu entwickeln, ohne den Hauptbranch (main) zu stören.
- **Was passiert beim Branch-Wechsel mit Dateien?** Git passt die Dateien im Working Directory an den Stand des letzten Commits auf dem Ziel-Branch an.
- **Vorteile eigener Branches:** main bleibt stabil, paralleles Arbeiten im Team ist möglich und unfertige Features können getrennt getestet werden.

### Szenario 5: Das neü Feature integrieren (Merge)
- **Was passiert bei einem Merge?** Git führt die Änderungen und Historie eines Branches in den Ziel-Branch zusammen.
- **Was ist ein Fast-Forward-Merge?** Wenn main seit dem Abzweigen keine neün Commits hat, wird der main-Zeiger einfach direkt auf den neüsten Commit des Feature-Branches geschoben.
- **Warum Branch nach Merge löschen?** Weil alle Änderungen nun in main enthalten sind; das Löschen räumt nur den Zeiger auf, die Commits bleiben erhalten.

### Szenario 6: Einen Merge-Konflikt lösen
- **Wann entsteht ein Merge-Konflikt?** Wenn auf zwei Branches dieselben Zeilen derselben Datei unterschiedlich geändert wurden und Git nicht automatisch entscheiden kann.
- **Wie kennzeichnet Git Konflikte?** Mit <<<<<<< HEAD, ======= und >>>>>>> <branch> direkt in der Datei.
- **Wie löst man einen Konflikt?** Datei manüll bereinigen/zusammenführen, Marker entfernen, mit git add vormerken und mit git commit abschliessen.

### Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren
- **Wie funktioniert git revert?** Es erstellt einen neün Gegen-Commit, der die Änderungen eines früheren Commits rückgängig macht.
- **Warum neür Commit statt Historie umschreiben?** Damit die bestehende Historie, besonders bei geteilten/gepushten Branches, konsistent und nachvollziehbar bleibt.
- **Unterschied git revert vs. git reset:** git revert hängt einen korrigierenden Commit an (sicher für geteilte Branches), git reset setzt den Branch-Zeiger zurück und verwirft nachfolgende Commits.

### Szenario 8: Änderungen vorübergehend sichern (Stashing)
- **Wozu dient git stash?** Sichert unfertige Änderungen zwischen und setzt das Working Directory auf den sauberen Stand zurück.
- **Wann sinnvoll?** Wenn man schnell den Branch wechseln oder pullen muss, aber noch nicht committen möchte.
- **Unterschied git stash apply vs. git stash pop:** apply wendet den Stash an und behält ihn auf dem Stapel, pop wendet ihn an und löscht ihn danach vom Stapel.

### Szenario 9: Mit einem Remote-Repository arbeiten
- **Unterschied lokales vs. Remote-Repository:** Lokal liegt auf dem eigenen Rechner, Remote auf einem Server (z. B. GitHub/GitLab) als zentrale Sicherung und Austauschplattform.
- **Unterschied git fetch vs. git pull:** git fetch lädt nur Infos/Commits herunter ohne lokale Dateien zu ändern; git pull macht fetch und merge direkt hintereinander.
- **Was passiert bei git push?** Überträgt lokale Commits eines Branches auf das Remote-Repository.

### Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Reqüsts)
- **Wie arbeiten mehrere Entwickler gleichzeitig?** Über eigene Feature-Branches, regelmässiges pushen/pullen und Zusammenführen auf main.
- **Aufgabe von Pull/Merge Reqüsts:** Ermöglichen Code-Reviews, Diskussionen und automatisierte Checks vor dem Merge in den Ziel-Branch.
- **Warum Hauptbranch stabil halten?** main repräsentiert den lauffähigen/auslieferbaren Stand und bildet die Basis für alle anderen Branches.


Team-Notiz von Entwickler B - Teil 

Team-Notiz von Entwickler B - Teil 

Team-Notiz von Entwickler B - Teil 
