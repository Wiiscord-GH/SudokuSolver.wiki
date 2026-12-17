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
