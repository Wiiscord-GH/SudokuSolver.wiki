# Lerntagebuch – Sudoku-Löser

## 1. Seminar – 26.11.2026

### Projektidee
Ziel des Projekts ist die Entwicklung eines Sudoku-Lösers in C.

**Geplante Kernfunktionen:**
- **Eingabe & Lösung:** Ein bestehendes Sudoku soll direkt im Terminal an den jeweiligen Positionen eingegeben werden können. Der Algorithmus löst das Rätsel und gibt das Ergebnis visuell im Terminal aus.
- **Sudoku-Generator (Erweiterung):** Optional soll der Algorithmus selbst neue Sudokus generieren können, die anschließend entweder manuell oder automatisch gelöst werden können.

---

## 2. Seminar – 03.12.2026

### Planung
- Neues C-Projekt anlegen und auf GitHub einrichten.
- Kanban-Board (GitHub Projects) und Lerntagebuch erstellen.
- Erste Issues formulieren und einplanen.

### Herausforderungen
Die größte Schwierigkeit bestand darin, das Projekt sinnvoll zu abstrahieren und in Aufgaben zu zerlegen. Es war nicht leicht, Issues zu formulieren, die einerseits gut umsetzbar und andererseits nicht zu kleinteilig sind.

### Lösungsansätze
Bei der Erstellung der Issues habe ich mich konsequent an den konkret zu erreichenden Teilergebnissen orientiert.

### Ergebnisse
- C-Projekt in VS Code aufgesetzt und auf GitHub gepusht.
- GitHub-Projekt (Kanban-Board) sowie das Wiki eingerichtet.
- Erste Issues angelegt und das Lerntagebuch im Wiki eingepflegt.

---

## 3. Seminar – 10.12.2026

### Planung
- Erste Funktionen und Aufgaben implementieren.
- Weitere GitHub-Issues ausarbeiten und ergänzen.

### Herausforderungen
Die größte Herausforderung bestand darin, von Anfang an eine saubere und wartbare Projektstruktur aufzubauen.

### Lösungsansätze
Durch die konsequente Anwendung der gelernten Grundlagen und eine klare Modularisierung des Programms ließ sich der Code sinnvoll strukturieren.

### Ergebnisse
- Erste Funktion zur Menü-Ausgabe (*Menu Printer*) modular implementiert.

---

## 4. Seminar – 17.12.2026

### Planung
- Projektstruktur mit Header-Dateien (`.h`) und thematischen Ordnern (`display/`, `solver/`, `generator/`, `checker/`) sauber aufbauen.
- `.gitignore` vervollständigen und unnötige Dateien aus dem Repository entfernen.
- Fehlende GitHub-Issues ergänzen und bestehende Issues korrigieren.
- Wiederverwendbare Terminal-Ausgabe für das 9×9-Sudoku-Grid implementieren.

### Herausforderungen
Anfangs war unklar, wie Header-Dateien in C richtig mit mehreren `.c`-Dateien kompiliert werden und wie ein 2D-Array (`int grid[9][9]`) sauber zwischen Funktionen übergeben wird. Außerdem trat unter macOS ein Darstellungsproblem auf, bei dem `system("clear")` vor der Grid-Ausgabe das vorherige Menü im Scrollback sichtbar ließ.

### Lösungsansätze
Durch getrennte `.h`- und `.c`-Dateien mit Include-Guards, eine klare Ordnerstruktur und das Umstellen der Menü-Logik auf `switch-case` wurde der Code deutlich übersichtlicher. Das Terminal-Clear-Problem ließ sich durch direkte ANSI-Escape-Codes (`\033[2J\033[3J\033[H`) mit `fflush(stdout)` zuverlässig beheben.

### Ergebnisse
- `.gitignore` erweitert und `.vscode/tasks.json` aus GitHub entfernt.
- Projekt modular in `display/` (`menu.h/.c`, `grid.h/.c`) und `solver/` strukturiert sowie Menü auf `switch-case` umgestellt.
- 9×9-Sudoku-Ausgabe (`printSudoku`) mit Unicode-Rahmen und `·` für Leerfelder (`0`) implementiert und getestet.
- GitHub-Issues bereinigt, fehlende Aufgaben angelegt und den Projektstand im Kanban-Board aktualisiert.

---

## 5. Seminar – 18.12.2026

### Planung
- `printSudoku` in `display/grid.c` überarbeiten, damit der Code auch für Einsteiger leicht verständlich ist, und kurze Kommentare ergänzen.
- Einen einfachen, gut lesbaren Sudoku-Löser in `solver/solver.h` und `solver/solver.c` mit dem bestehenden 2D-Array (`int grid[9][9]`) implementieren.
- Den Löser direkt über Menüpunkt 1 testen und verschiedene Randfälle prüfen.

### Herausforderungen
Bei der bisherigen Ausgabe-Funktion `printSudoku` waren verschachtelte Schleifen, kurze Variablennamen (`r`, `c`) und Modulo-Abfragen für die Rahmenlinien nicht sofort gut lesbar. Beim Solver bestand die Herausforderung darin, rekursives Backtracking möglichst einfach und ohne komplizierte Pointer umzusetzen und gleichzeitig fehlerhafte Start-Boards sauber abzufangen.

### Lösungsansätze
`printSudoku` wurde in kleine Hilfsfunktionen (`printCell`, `printRow`) mit sprechenden Namen (`row`, `col`, `value`) und direkten Abfragen für die 3×3-Trennlinien aufgeteilt. Für den Solver kam einfaches rekursives Backtracking zum Einsatz: `isValid` prüft Zeile, Spalte und 3×3-Block getrennt, `isBoardValid` kontrolliert vorab das Start-Grid und `solveBoard` probiert für jedes leere Feld (`0`) die Zahlen 1 bis 9 durch und setzt bei einer Sackgasse wieder auf `0` zurück.

### Ergebnisse
- `display/grid.c` lesbarer strukturiert (`printCell`, `printRow`, `printSudoku`) und mit kurzen Kommentaren versehen.
- Backtracking-Löser (`solveSudoku(int grid[9][9])`) in `solver/solver.h` und `solver/solver.c` umgesetzt und mit lösbaren, schweren, leeren, ungültigen und unlösbaren Sudokus getestet.
- Menüpunkt 1 (*Solve Sudoku* → 9×9) in `display/menu.c` vorübergehend mit einem Test-Sudoku an den Solver angebunden.
- GitHub-Issues (#4, #7, #8) und das Projekt-Board auf den aktuellen Stand gebracht.

### Aktuelle Programmstruktur

```mermaid
flowchart TD
    main["main.c: main()"]

    subgraph display["display/ (Menü und Ausgabe)"]
        menu["menu.c: displayMainMenu() / formatMenue()"]
        clear["menu.c: clearScreen()"]
        grid["grid.c: printSudoku()"]
        row["grid.c: printRow()"]
        cell["grid.c: printCell()"]

        menu --> clear
        grid --> clear
        grid --> row
        row --> cell
    end

    subgraph solverMod["solver/ (Backtracking-Löser)"]
        solve["solver.c: solveSudoku()"]
        boardValid["isBoardValid()"]
        backtrack["solveBoard() - Rekursion"]
        valid["isValid() - Zeile, Spalte, 3x3-Block"]

        solve --> boardValid
        solve --> backtrack
        boardValid --> valid
        backtrack --> valid
        backtrack -.-> backtrack
    end

    subgraph planned["Geplante Module (noch offen)"]
        checker["checker/ (Lösung prüfen)"]
        generator["generator/ (Sudoku-Generator)"]
    end

    main --> menu
    menu -->|"Option 1: Lösen"| solve
    menu -->|"Option 1 und 2: Ausgabe"| grid
    menu -.->|"geplant"| generator
    menu -.->|"geplant"| checker
```

