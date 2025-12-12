# Session 3: Git in der Praxis

## 🎯 Lernziele

Nach dieser Session können Sie:
- Mit Branches arbeiten (erstellen, wechseln, mergen)
- Merge-Konflikte verstehen und lösen
- Mit Remote-Repositories arbeiten (push, pull, fetch)
- Den Unterschied zwischen merge und rebase verstehen
- Einen Git-Workflow im Team anwenden

## 📖 Inhalt

### Branching

Branches ermöglichen parallele Entwicklung ohne sich gegenseitig zu stören.

#### Branch-Befehle
```bash
# Alle Branches anzeigen
git branch
git branch -a  # Inkl. Remote-Branches

# Neuen Branch erstellen
git branch feature-login

# Zu Branch wechseln
git checkout feature-login
git switch feature-login  # Neue Syntax

# Branch erstellen und wechseln in einem Schritt
git checkout -b feature-login
git switch -c feature-login  # Neue Syntax

# Branch löschen
git branch -d feature-login  # Nur wenn gemerged
git branch -D feature-login  # Erzwingen

# Branch umbenennen
git branch -m alter-name neuer-name
```

#### Warum Branches?

**Vorteile:**
- Isolierte Entwicklung von Features
- Experimente ohne Risiko
- Paralleles Arbeiten mehrerer Entwickler
- Saubere Historie durch Feature-Branches
- Code Review vor Integration

**Typische Branch-Strategien:**
- `main`/`master`: Produktiver Code
- `develop`: Entwicklungsbranch
- `feature/*`: Neue Features
- `bugfix/*`: Bugfixes
- `hotfix/*`: Dringende Produktionsfixes

### Merging

Merging integriert Änderungen von einem Branch in einen anderen.

#### Fast-Forward Merge
Wenn keine divergierenden Commits existieren:
```bash
git checkout main
git merge feature-login
# Ergebnis: main zeigt einfach auf den neuesten Commit
```

#### Three-Way Merge
Wenn beide Branches Commits haben:
```bash
git checkout main
git merge feature-login
# Ergebnis: Ein neuer Merge-Commit wird erstellt
```

#### Merge-Konflikte

Konflikte entstehen, wenn dieselbe Stelle in einer Datei unterschiedlich geändert wurde.

**Konflikt-Marker:**
```
<<<<<<< HEAD
Code aus dem aktuellen Branch
=======
Code aus dem zu mergenden Branch
>>>>>>> feature-login
```

**Konflikt lösen:**
1. Datei öffnen und Konflikt-Marker finden
2. Entscheiden, welcher Code bleiben soll
3. Konflikt-Marker entfernen
4. Datei speichern
5. `git add <datei>` - Konflikt als gelöst markieren
6. `git commit` - Merge abschliessen

**Beispiel:**
```javascript
// Vor dem Konflikt
function greet() {
    console.log("Hello");
}

// Konflikt
<<<<<<< HEAD
function greet(name) {
    console.log("Hello " + name);
}
=======
function greet() {
    console.log("Hi there");
}
>>>>>>> feature-greeting

// Nach der Lösung
function greet(name) {
    console.log("Hi " + name);
}
```

**Merge abbrechen:**
```bash
git merge --abort
```

### Remote Repositories

Remote Repositories ermöglichen Zusammenarbeit und Backup.

#### Remote-Befehle
```bash
# Remote-Repository hinzufügen
git remote add origin https://github.com/user/repo.git

# Remotes anzeigen
git remote -v

# Remote umbenennen
git remote rename origin upstream

# Remote entfernen
git remote remove origin

# Remote-Informationen anzeigen
git remote show origin
```

#### Push, Pull, Fetch

**Push**: Lokale Commits zum Remote hochladen
```bash
# Branch pushen
git push origin main

# Branch pushen und Tracking setzen
git push -u origin feature-login

# Alle Branches pushen
git push --all

# Tags pushen
git push --tags

# Force Push (VORSICHT!)
git push --force
git push --force-with-lease  # Sicherer
```

**Fetch**: Änderungen vom Remote holen (ohne zu mergen)
```bash
# Alle Änderungen holen
git fetch origin

# Bestimmten Branch holen
git fetch origin main

# Danach manuell mergen
git merge origin/main
```

**Pull**: Fetch + Merge in einem Schritt
```bash
# Aktuellen Branch aktualisieren
git pull

# Entspricht:
git fetch origin
git merge origin/main

# Mit Rebase statt Merge
git pull --rebase
```

### Merge vs. Rebase

#### Merge
- Erstellt einen Merge-Commit
- Erhält die vollständige Historie
- Zeigt, wann Branches integriert wurden
- Kann zu "Merge-Spaghetti" führen

```bash
git checkout main
git merge feature-login
```

**Historie:**
```
      A---B---C feature-login
     /         \
D---E---F-------G main
```

#### Rebase
- Verschiebt Commits auf eine neue Basis
- Erstellt lineare Historie
- Überschreibt Historie (neue Commit-IDs)
- Sauberer, aber gefährlicher

```bash
git checkout feature-login
git rebase main
```

**Historie:**
```
              A'--B'--C' feature-login
             /
D---E---F---G main
```

**Goldene Regel des Rebase:**
> **Niemals öffentliche/gepushte Commits rebasen!**

#### Wann was verwenden?

**Merge:**
- Für Integration von Feature-Branches in main
- Wenn Historie wichtig ist
- Bei öffentlichen Branches

**Rebase:**
- Für lokale Commits vor dem Push
- Um Feature-Branch aktuell zu halten
- Für saubere, lineare Historie

### Git Workflows

#### Feature Branch Workflow

1. Branch für Feature erstellen
```bash
git checkout -b feature-user-profile
```

2. Arbeiten und committen
```bash
git add .
git commit -m "Add user profile page"
```

3. Feature-Branch aktuell halten
```bash
git checkout main
git pull
git checkout feature-user-profile
git rebase main
```

4. Feature fertigstellen
```bash
git checkout main
git merge feature-user-profile
git push
```

5. Branch löschen
```bash
git branch -d feature-user-profile
```

#### GitHub Flow

1. `main` ist immer deploybar
2. Erstelle Branch für neue Arbeit
3. Committe regelmässig
4. Öffne Pull Request
5. Code Review
6. Merge nach main
7. Deploy

#### GitFlow

Komplexerer Workflow mit mehreren Branch-Typen:
- `main`: Produktionscode
- `develop`: Entwicklung
- `feature/*`: Features
- `release/*`: Release-Vorbereitung
- `hotfix/*`: Produktionsfixes

### Nützliche Tipps

#### Stash - Änderungen temporär speichern
```bash
# Änderungen stashen
git stash
git stash save "WIP: User authentication"

# Stash-Liste anzeigen
git stash list

# Stash anwenden
git stash apply
git stash pop  # Apply und löschen

# Bestimmten Stash anwenden
git stash apply stash@{1}

# Stash löschen
git stash drop
git stash clear  # Alle löschen
```

#### Cherry-Pick - Einzelne Commits übernehmen
```bash
# Commit von anderem Branch übernehmen
git cherry-pick <commit-hash>
```

#### Tags - Versionen markieren
```bash
# Tag erstellen
git tag v1.0.0
git tag -a v1.0.0 -m "Version 1.0.0"

# Tags anzeigen
git tag

# Tag pushen
git push origin v1.0.0
git push --tags
```

## 🔨 Übungen

### Übung 1: Branching und Merging
```bash
# 1. Erstelle ein Repository
git init merge-uebung
cd merge-uebung
echo "# Project" > README.md
git add README.md
git commit -m "Initial commit"

# 2. Erstelle Feature-Branch
git checkout -b feature-a
echo "Feature A" >> README.md
git commit -am "Add feature A"

# 3. Zurück zu main, neuer Branch
git checkout main
git checkout -b feature-b
echo "Feature B" >> README.md
git commit -am "Add feature B"

# 4. Merge feature-a
git checkout main
git merge feature-a

# 5. Merge feature-b (Konflikt!)
git merge feature-b
# Konflikt lösen, dann:
git add README.md
git commit -m "Merge feature-b"
```

### Übung 2: Remote Repository
```bash
# 1. Erstelle Repository auf GitHub (im Browser)

# 2. Verbinde lokales Repo
git remote add origin https://github.com/username/repo.git

# 3. Push
git push -u origin main

# 4. Erstelle Branch und push
git checkout -b feature-test
echo "Test" > test.txt
git add test.txt
git commit -m "Add test file"
git push -u origin feature-test

# 5. Auf GitHub: Erstelle Pull Request
```

### Übung 3: Rebase
```bash
# 1. Setup
git checkout main
echo "Main 1" > main.txt
git add main.txt
git commit -m "Main commit 1"

git checkout -b feature
echo "Feature 1" > feature.txt
git add feature.txt
git commit -m "Feature commit 1"

git checkout main
echo "Main 2" >> main.txt
git commit -am "Main commit 2"

# 2. Rebase feature auf main
git checkout feature
git rebase main

# 3. Vergleiche mit Merge
git checkout -b feature-merge
git checkout main
git merge feature-merge
```

### Übung 4: Konflikt lösen
```bash
# 1. Setup mit Konflikt
git checkout main
echo "Version A" > conflict.txt
git add conflict.txt
git commit -m "Add conflict.txt"

git checkout -b branch-a
echo "Change from A" > conflict.txt
git commit -am "Change in branch A"

git checkout main
git checkout -b branch-b
echo "Change from B" > conflict.txt
git commit -am "Change in branch B"

# 2. Merge und Konflikt lösen
git checkout main
git merge branch-a
git merge branch-b  # Konflikt!
# Datei bearbeiten, Konflikt lösen
git add conflict.txt
git commit -m "Resolve conflict"
```

## 📚 Ressourcen

- [Git Branching Model](https://nvie.com/posts/a-successful-git-branching-model/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials)
- [Oh Shit, Git!?!](https://ohshitgit.com/) - Hilfe bei Git-Problemen

## ✅ Checkpoint

Bevor Sie zur nächsten Session übergehen, stellen Sie sicher, dass Sie:
- [ ] Branches erstellen und wechseln können
- [ ] Branches mergen können
- [ ] Merge-Konflikte lösen können
- [ ] Mit Remote-Repositories arbeiten können (push, pull, fetch)
- [ ] Den Unterschied zwischen merge und rebase verstehen
- [ ] Einen einfachen Git-Workflow anwenden können
