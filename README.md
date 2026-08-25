# Git Shell Hausaufgabe

Dieses Repository enthält ein kleines Bash-Skript für einfache Aufgaben im IT-Support. Das Skript begrüßt den Benutzer mit seinem Namen und bietet ein Menü, mit dem Systeminformationen angezeigt, der Speicherplatz geprüft oder das Programm beendet werden kann.

## Verwendung

Das Skript kann im Terminal gestartet werden:

```bash
chmod +x support_tool.sh
./support_tool.sh
```

Danach werden ein Name und eine Menüauswahl eingegeben. Gültige Auswahlmöglichkeiten sind `1`, `2` und `3`; bei anderen Eingaben erscheint eine Fehlermeldung.

## Verwendete Git-Befehle

- `git clone`: Repository auf den lokalen Rechner kopieren
- `git status`: aktuellen Zustand des Arbeitsverzeichnisses prüfen
- `git add`: Änderungen für einen Commit vormerken
- `git commit`: einen neuen Stand in der Historie speichern
- `git push`: Commits und Branches zu GitHub hochladen
- `git branch`: Branches anzeigen und verwalten
- `git checkout`: zwischen Branches wechseln oder einen neuen Branch erstellen
- `git merge`: Änderungen eines Branches in `master` übernehmen

## Theoriefragen

### 1. Was ist ein Merge-Konflikt?

Ein Merge-Konflikt entsteht, wenn Git Änderungen aus verschiedenen Branches nicht automatisch zusammenführen kann. Git hält den Merge dann an und verlangt, dass ein Mensch entscheidet, welche Version richtig ist.

### 2. Warum entsteht ein Merge-Konflikt meistens dann, wenn zwei Branches dieselbe Stelle in derselben Datei verändert haben?

Wenn zwei Branches dieselben Zeilen unterschiedlich verändern, kann Git nicht erkennen, welche Änderung übernommen werden soll. Beide Versionen sind aus Sicht von Git gültig, deshalb ist eine manuelle Entscheidung nötig.

### 3. Warum haben Sie in dieser Aufgabe keinen Merge-Konflikt bekommen?

Die Branches wurden genau in der vorgegebenen Reihenfolge erstellt und jeweils zuerst in `master` gemergt. Jeder neue Branch basierte dadurch auf dem aktuellen Stand von `master`, sodass keine widersprüchlichen parallelen Änderungen entstanden.

### 4. Was zeigt Git in einer Datei an, wenn ein Merge-Konflikt entsteht?

Git fügt Konfliktmarkierungen wie `<<<<<<<`, `=======` und `>>>>>>>` in die betroffene Datei ein. Zwischen diesen Markierungen stehen die unterschiedlichen Versionen der beiden Branches.

### 5. Welche Schritte muss man grundsätzlich durchführen, um einen Merge-Konflikt sauber zu lösen?

Zuerst öffnet man die betroffenen Dateien und entscheidet, welche Änderungen bleiben oder kombiniert werden sollen. Danach entfernt man die Konfliktmarkierungen, testet das Ergebnis und markiert die Dateien mit `git add` als gelöst. Zum Schluss beendet man den Vorgang mit einem Commit.

### 6. Warum sollte man nach dem Lösen eines Merge-Konflikts das Programm oder Skript noch einmal testen?

Beim manuellen Zusammenführen können versehentlich Zeilen gelöscht, doppelt übernommen oder falsch kombiniert werden. Ein erneuter Test zeigt, ob das Programm weiterhin korrekt funktioniert und ob die Lösung fachlich sinnvoll ist.

### 7. Was macht `git merge`?

`git merge` führt die Änderungen eines Branches in den aktuell ausgecheckten Branch ein. Wenn beide Branches eigene neue Commits besitzen, erstellt Git dabei normalerweise einen Merge-Commit.

### 8. Was macht `git rebase`?

`git rebase` setzt die Commits eines Branches auf einen neuen Ausgangspunkt. Dabei werden die betroffenen Commits neu geschrieben und erhalten neue Commit-IDs.

### 9. Was ist der wichtigste Unterschied zwischen `merge` und `rebase`?

`merge` verbindet zwei Entwicklungsverläufe und bewahrt ihre bestehende Historie. `rebase` schreibt die Commits eines Branches so um, als wären sie direkt auf dem aktuellen Ziel-Branch entstanden.

### 10. Warum bleibt bei `merge` oft besser sichtbar, wann ein Branch zusammengeführt wurde?

Ein Merge-Commit dokumentiert ausdrücklich, dass zwei Branches zusammengeführt wurden. In der Git-Historie bleiben dadurch die Verzweigung und der Zeitpunkt des Zusammenführens sichtbar.

### 11. Warum kann `rebase` die Git-Historie sauberer aussehen lassen?

Durch Rebase werden Commits hintereinander auf eine gemeinsame Linie gesetzt. Die Historie enthält dann häufig keine zusätzlichen Merge-Commits und lässt sich leichter von oben nach unten lesen.

### 12. Warum sollte man mit `rebase` vorsichtig sein, wenn ein Branch bereits mit anderen geteilt wurde?

Rebase verändert bestehende Commits und ihre IDs. Wenn andere Personen bereits auf diesen Commits weitergearbeitet haben, können doppelte Commits, schwierige Konflikte und ein erzwungener Push entstehen.

### 13. Wann würden Sie eher `merge` verwenden?

Ich würde `merge` verwenden, wenn ein Branch bereits geteilt wurde oder die tatsächliche Entwicklungsgeschichte erhalten bleiben soll. Für die Zusammenarbeit im Team ist das oft die sicherere und nachvollziehbarere Wahl.

### 14. Wann könnte `rebase` sinnvoll sein?

Rebase kann sinnvoll sein, um einen eigenen, noch nicht geteilten Feature-Branch auf den neuesten Stand von `master` zu bringen. So kann man lokale Commits vor dem Teilen ordnen und eine lineare Historie erzeugen.
