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