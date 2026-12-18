# Lernprotokoll

## 26.11.2026
- Projektideen gesammelt
- Thema festgelegt: Labyrinth-Solver
- Feedback vom Lehrer: zuerst DFS und BFS umsetzen,
  Dijkstra und A* optional, wenn Zeit bleibt

## 03.12.2026
- Repo, Project und Wiki eingerichtet
- Projektbeschreibung erstellt

## 10.12.2026
- Projekt Top-Down durchgegangen und in Blöcke zerlegt
- Blöcke in Tasks mit Subtasks umgeschrieben und ins GitHub-Board übertragen
- Dateiformat festgelegt: # Wand, . frei, S Start, Z Ziel
- Gelernt: 2D-Array, Struct, Stack, Queue

## 17.12.2026

**Erledigt**
- Entwicklungsumgebung aufgeräumt (VS Code lokal + Codespaces getestet)
- Repo umbenannt in labyrinth_solver_c, Ordnerstruktur bereinigt
- .gitignore angelegt, README ausgefüllt
- Task 1: Labyrinth als Struct gespeichert und ausgegeben

**Gelernt**
- Git-Ablauf: pull → ändern → add → commit → push
- Warum ein Push abgelehnt wird (Remote hat neuere Commits) und wie man es löst
- Struct = Bauplan, Variable = konkretes Objekt
- 2D-Array, #define für Konstanten, strcpy

**Entscheidungen**
- Labyrinth mit Eingang/Ausgang am Rand (S/Z)
- Maximalgröße 100x100, tatsächliche Größe über width/height
- Code-Namen auf Englisch

**Nächster Schritt**
- Ausgabe in Funktion print_maze() auslagern

## 18.12.2026

**Erledigt**
- Task 1 abgeschlossen: Ausgabe in eigene Funktion `printMaze()` ausgelagert (zwei verschachtelte Schleifen, Zeichen für Zeichen)
- Task 2 abgeschlossen: Funktion `validateMaze()` findet Start (S) und Ende (E) und prüft das Labyrinth

**Gelernt**
- Pointer statt Kopie übergeben (`struct Maze *maze`, Zugriff mit `->`), damit die Funktion das Original ändern kann
- Warum eine `void`-Funktion trotzdem Ergebnisse liefern kann (schreibt über den Pointer direkt ins Struct)
- `exit(1)` beendet das ganze Programm, `return` nur die Funktion
- Indizes starten bei 0
- Git: Push abgelehnt, weil README online geändert wurde → Dateien nur noch lokal ändern; Commit & Sync in VS Code

**Entscheidungen**
- Ausgang heißt jetzt `E` (End) statt `Z`, damit alles einheitlich Englisch ist
- Namensstil camelCase wie in der Vorlesung (`printMaze`)
- Geplant war nur, S und E zu prüfen. Beim Programmieren gemerkt: Da sowieso jedes Feld durchlaufen wird, kann ohne großen Aufwand auch die syntaktische Gültigkeit geprüft werden (nur `#` `.` `S` `E` erlaubt). Funktion deshalb von `findStartEnd` in `validateMaze` umbenannt.
- Lösbarkeit (semantisch) wird bewusst NICHT vorab geprüft: Das erkennt der Suchalgorithmus (DFS/BFS) selbst, eine Vorab-Prüfung wäre doppelte Arbeit.
- Erst Labyrinth ausgeben, dann prüfen: So sieht man den Fehler direkt im Labyrinth.

**Nächster Schritt**
- Task 3: Stack (Start mit `struct Position`)