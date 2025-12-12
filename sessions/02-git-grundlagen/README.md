# Session 2: Git Grundlagen

## 🎯 Lernziele

Nach dieser Session können Sie:
- Erklären, warum Versionskontrolle wichtig ist
- Die Grundkonzepte von Git verstehen (Repository, Commit, Branch)
- Ein lokales Git-Repository erstellen und verwalten
- Änderungen committen und die Historie nachvollziehen
- Die Staging Area verstehen und nutzen
- Mit `.gitignore` arbeiten

## 📖 Inhalt

### Warum Versionskontrolle?

**Probleme ohne Versionskontrolle:**
- `projekt_final.zip`, `projekt_final_v2.zip`, `projekt_final_wirklich_final.zip`
- Keine Nachvollziehbarkeit: Wer hat was wann geändert?
- Schwierige Zusammenarbeit: Wie integriert man Änderungen mehrerer Personen?
- Kein Zurück: Wie macht man Änderungen rückgängig?
- Keine Experimente: Angst, etwas kaputt zu machen

**Vorteile mit Versionskontrolle:**
- Vollständige Historie aller Änderungen
- Nachvollziehbarkeit durch Commit-Messages
- Paralleles Arbeiten durch Branches
- Einfaches Zurückrollen zu früheren Versionen
- Sicheres Experimentieren

### Was ist Git?

Git ist ein **verteiltes Versionskontrollsystem**, entwickelt von Linus Torvalds (2005) für die Entwicklung des Linux-Kernels.

**Eigenschaften:**
- Verteilt: Jeder hat die vollständige Historie lokal
- Schnell: Die meisten Operationen sind lokal
- Branching: Extrem leichtgewichtig und schnell
- Integrität: Alles wird über SHA-1 Hashes gesichert

### Git Grundkonzepte

#### Repository
Ein Repository (Repo) ist ein Verzeichnis, das von Git verwaltet wird. Es enthält:
- Alle Dateien und Ordner des Projekts
- Die vollständige Historie aller Änderungen
- Metadaten im `.git` Ordner

#### Commit
Ein Commit ist ein Snapshot des Projekts zu einem bestimmten Zeitpunkt:
- Enthält alle Änderungen seit dem letzten Commit
- Hat eine eindeutige ID (SHA-1 Hash)
- Enthält Metadaten: Autor, Datum, Message
- Ist unveränderlich

#### Staging Area (Index)
Die Staging Area ist ein Zwischenschritt zwischen Working Directory und Repository:
- Hier werden Änderungen vorbereitet, bevor sie committet werden
- Ermöglicht selektives Committen von Änderungen
- `git add` fügt Änderungen zur Staging Area hinzu

#### Branch
Ein Branch ist ein Zeiger auf einen Commit:
- Ermöglicht parallele Entwicklung
- Der Standard-Branch heisst `main` (früher `master`)
- Branches sind extrem leichtgewichtig in Git

### Die drei Zustände in Git

```
Working Directory  →  Staging Area  →  Repository
     (modified)         (staged)        (committed)
```

1. **Modified**: Datei wurde geändert, aber noch nicht staged
2. **Staged**: Datei wurde für den nächsten Commit markiert
3. **Committed**: Datei ist sicher im Repository gespeichert

### Wichtige Git-Befehle

#### Repository initialisieren
```bash
# Neues Repository erstellen
git init

# Bestehendes Repository klonen
git clone <url>
```

#### Status und Informationen
```bash
# Status des Working Directory anzeigen
git status

# Commit-Historie anzeigen
git log
git log --oneline
git log --graph --oneline --all

# Änderungen anzeigen
git diff              # Änderungen im Working Directory
git diff --staged     # Änderungen in der Staging Area
```

#### Änderungen hinzufügen und committen
```bash
# Datei zur Staging Area hinzufügen
git add <datei>
git add .             # Alle Änderungen hinzufügen

# Commit erstellen
git commit -m "Beschreibung der Änderung"

# Add und Commit in einem Schritt (nur für bereits getrackte Dateien)
git commit -am "Beschreibung"
```

#### Änderungen rückgängig machen
```bash
# Änderungen im Working Directory verwerfen
git restore <datei>
git checkout -- <datei>  # Alte Syntax

# Datei aus Staging Area entfernen (aber Änderungen behalten)
git restore --staged <datei>
git reset HEAD <datei>   # Alte Syntax

# Letzten Commit rückgängig machen (Änderungen bleiben)
git reset --soft HEAD~1

# Letzten Commit rückgängig machen (Änderungen verwerfen)
git reset --hard HEAD~1  # VORSICHT: Datenverlust!
```

### .gitignore

Die `.gitignore` Datei definiert, welche Dateien Git ignorieren soll:

```gitignore
# Kommentare beginnen mit #

# Bestimmte Dateien ignorieren
secrets.txt
config.local.json

# Alle Dateien mit bestimmter Endung
*.log
*.tmp

# Ordner ignorieren
node_modules/
.vscode/
build/
dist/

# Ausnahmen definieren
!important.log

# Patterns
**/temp/        # temp Ordner überall
*.py[cod]       # .pyc, .pyo, .pyd
```

**Typische Inhalte für .gitignore:**
- Build-Artefakte (`dist/`, `build/`, `*.o`)
- Dependencies (`node_modules/`, `vendor/`)
- IDE-Konfigurationen (`.vscode/`, `.idea/`)
- Temporäre Dateien (`*.tmp`, `*.swp`)
- Logs (`*.log`)
- Secrets und Credentials (`*.env`, `secrets.json`)
- OS-spezifische Dateien (`.DS_Store`, `Thumbs.db`)

### Gute Commit-Messages

Eine gute Commit-Message folgt diesem Format:

```
Kurze Zusammenfassung (max. 50 Zeichen)

Detailliertere Beschreibung, falls nötig. Erkläre das "Warum",
nicht das "Was" (das sieht man im Code). Umbruch bei ca. 72 Zeichen.

- Aufzählungen sind ok
- Verwende Imperativ: "Add feature" nicht "Added feature"
- Referenziere Issues: "Fixes #123"
```

**Beispiele:**

✅ Gut:
```
Add user authentication

Implement JWT-based authentication for API endpoints.
Users can now register, login, and access protected routes.

Fixes #42
```

❌ Schlecht:
```
changes
```

```
Fixed stuff
```

```
WIP
```

### Best Practices

1. **Committe oft**: Kleine, logische Einheiten
2. **Aussagekräftige Messages**: Erkläre das "Warum"
3. **Ein Commit = Eine Änderung**: Nicht mehrere unabhängige Änderungen mischen
4. **Teste vor dem Commit**: Code sollte funktionieren
5. **Verwende .gitignore**: Keine generierten Dateien oder Secrets committen
6. **Synchronisiere regelmässig**: Pull und Push oft

## 🔨 Übungen

### Übung 1: Erstes Repository
```bash
# 1. Erstelle ein neues Verzeichnis
mkdir git-uebung
cd git-uebung

# 2. Initialisiere Git
git init

# 3. Erstelle eine README.md
echo "# Mein erstes Git-Projekt" > README.md

# 4. Füge hinzu und committe
git add README.md
git commit -m "Add README"

# 5. Schaue dir die Historie an
git log
```

### Übung 2: Arbeiten mit Staging Area
```bash
# 1. Erstelle mehrere Dateien
echo "console.log('Hello');" > app.js
echo "body { margin: 0; }" > style.css
echo "node_modules/" > .gitignore

# 2. Schaue dir den Status an
git status

# 3. Füge nur app.js hinzu
git add app.js
git status

# 4. Committe app.js
git commit -m "Add application logic"

# 5. Füge die restlichen Dateien hinzu und committe
git add .
git commit -m "Add styles and gitignore"
```

### Übung 3: Änderungen rückgängig machen
```bash
# 1. Ändere app.js
echo "console.log('World');" >> app.js

# 2. Schaue dir die Änderungen an
git diff

# 3. Mache die Änderung rückgängig
git restore app.js

# 4. Ändere app.js erneut und stage sie
echo "console.log('Test');" >> app.js
git add app.js

# 5. Entferne aus Staging Area
git restore --staged app.js
```

### Übung 4: Git Log erkunden
```bash
# Verschiedene Log-Ansichten
git log
git log --oneline
git log --graph --oneline --all
git log --stat
git log -p  # Zeigt Diffs
git log --author="Dein Name"
```

## 📚 Ressourcen

- [Pro Git Book (kostenlos)](https://git-scm.com/book/de/v2)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [Learn Git Branching (interaktiv)](https://learngitbranching.js.org/)
- [gitignore.io](https://www.toptal.com/developers/gitignore) - .gitignore Generator

## ✅ Checkpoint

Bevor Sie zur nächsten Session übergehen, stellen Sie sicher, dass Sie:
- [ ] Ein Git-Repository initialisieren können
- [ ] Dateien zur Staging Area hinzufügen können
- [ ] Commits mit aussagekräftigen Messages erstellen können
- [ ] Die Git-Historie anzeigen können
- [ ] Eine .gitignore Datei erstellen und verwenden können
- [ ] Änderungen rückgängig machen können
