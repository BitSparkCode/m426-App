# Session 7: Pair Programming

## 🎯 Lernziele

Nach dieser Session können Sie:
- Das Konzept von Pair Programming erklären
- Die Rollen Driver und Navigator verstehen und ausführen
- Verschiedene Pair Programming Stile anwenden
- Die Vorteile und Herausforderungen von Pair Programming kennen
- Effektiv im Pair arbeiten

## 📖 Inhalt

### Was ist Pair Programming?

**Pair Programming** ist eine agile Entwicklungsmethode, bei der zwei Entwickler gemeinsam an einem Computer an derselben Aufgabe arbeiten.

**Grundprinzip:**
> Zwei Köpfe denken besser als einer.

**Kernidee:**
- Zwei Personen, ein Computer
- Kontinuierliche Code Review
- Gemeinsames Problemlösen
- Wissensaustausch in Echtzeit

### Die zwei Rollen

#### Driver (Fahrer)
**Verantwortlichkeiten:**
- Schreibt den Code
- Bedient Tastatur und Maus
- Fokus auf taktische Details
- Implementiert die Lösung
- Denkt laut

**Mindset:**
- "Wie implementiere ich das?"
- "Welche Syntax brauche ich?"
- "Was ist der nächste Schritt?"

#### Navigator
**Verantwortlichkeiten:**
- Überblick behalten
- Strategisch denken
- Code reviewen
- Fehler erkennen
- Nächste Schritte planen

**Mindset:**
- "Ist das der richtige Ansatz?"
- "Was könnte schiefgehen?"
- "Gibt es eine bessere Lösung?"
- "Was kommt als Nächstes?"

### Rollenwechsel

**Regelmässig wechseln:**
- Alle 15-30 Minuten
- Nach Abschluss einer Aufgabe
- Bei Ermüdung
- Nach einem Commit

**Warum wechseln?**
- Beide bleiben engagiert
- Beide Perspektiven nutzen
- Vermeidet Dominanz
- Fördert Gleichberechtigung

### Pair Programming Stile

#### 1. Driver-Navigator (Klassisch)
**Beschreibung:**
- Klare Rollentrennung
- Driver schreibt, Navigator reviewt
- Regelmässiger Wechsel

**Gut für:**
- Anfänger und Experte
- Komplexe Probleme
- Code Review während Entwicklung

**Beispiel:**
```
Navigator: "Lass uns zuerst die Validierung implementieren."
Driver: "Ok, ich schreibe eine validate-Funktion..."
Navigator: "Vergiss nicht den Edge Case für leere Strings."
Driver: "Stimmt, ich füge einen Check hinzu."
```

#### 2. Ping-Pong (mit TDD)
**Ablauf:**
1. Person A schreibt einen fehlschlagenden Test
2. Person B implementiert den Code, um Test zu bestehen
3. Person B refactored
4. Person B schreibt nächsten Test
5. Person A implementiert
6. Wiederholen

**Gut für:**
- TDD-Praxis
- Gleichberechtigte Partner
- Lernzwecke

**Beispiel:**
```typescript
// Person A schreibt Test
it('should add two numbers', () => {
    expect(add(2, 3)).toBe(5);
});

// Person B implementiert
export function add(a: number, b: number): number {
    return a + b;
}

// Person B schreibt nächsten Test
it('should handle negative numbers', () => {
    expect(add(-2, 3)).toBe(1);
});

// Person A prüft und erweitert bei Bedarf
```

#### 3. Strong-Style Pairing
**Regel:**
> "Damit eine Idee vom Kopf in den Computer kommt, MUSS sie durch die Hände von jemand anderem gehen."

**Ablauf:**
- Navigator hat die Idee
- Driver implementiert nach Anweisung
- Fördert Kommunikation
- Navigator muss klar artikulieren

**Gut für:**
- Wissenstransfer
- Onboarding
- Lernen neuer Technologien

**Beispiel:**
```
Navigator: "Erstelle eine Klasse namens User."
Driver: "Ok." (schreibt: class User {})
Navigator: "Füge einen Constructor mit name und email hinzu."
Driver: (implementiert)
Navigator: "Jetzt eine Methode validate, die prüft ob email ein @ enthält."
```

#### 4. Mob Programming
**Beschreibung:**
- Ganze Team arbeitet zusammen
- Ein Driver, mehrere Navigatoren
- Rotation alle 5-10 Minuten

**Gut für:**
- Komplexe Probleme
- Architekturentscheidungen
- Wissensverteilung im Team

### Vorteile von Pair Programming

#### 1. Code-Qualität
- Kontinuierliche Code Review
- Weniger Bugs
- Besseres Design
- Einhaltung von Standards

#### 2. Wissenstransfer
- Schnelles Onboarding
- Verbreitung von Best Practices
- Gemeinsames Code-Ownership
- Reduktion von Wissenssilos

#### 3. Fokus und Produktivität
- Weniger Ablenkungen
- Höhere Konzentration
- Schnellere Problemlösung
- Weniger Blockaden

#### 4. Zusammenarbeit
- Teambuilding
- Bessere Kommunikation
- Gemeinsame Verantwortung
- Soziale Interaktion

### Herausforderungen

#### 1. Ermüdung
**Problem:** Pair Programming ist intensiv und ermüdend.

**Lösung:**
- Regelmässige Pausen (Pomodoro: 25 min Arbeit, 5 min Pause)
- Nicht den ganzen Tag pairen
- Wechsel zwischen Pair und Solo-Arbeit

#### 2. Persönlichkeitsunterschiede
**Problem:** Unterschiedliche Arbeitsstile und Persönlichkeiten.

**Lösung:**
- Offene Kommunikation
- Respekt für verschiedene Ansätze
- Kompromisse finden
- Pairing-Vereinbarungen treffen

#### 3. Ungleiche Erfahrung
**Problem:** Grosser Skill-Gap zwischen Partnern.

**Lösung:**
- Strong-Style Pairing verwenden
- Experte als Navigator
- Geduld und Erklärungen
- Lernziele setzen

#### 4. Remote Pairing
**Problem:** Schwieriger ohne physische Präsenz.

**Lösung:**
- Screen-Sharing Tools (VS Code Live Share, Tuple, Pop)
- Gute Audio-Qualität
- Klare Kommunikation
- Regelmässige Video-Checks

### Best Practices

#### 1. Kommunikation
```
✅ Gut:
"Ich würde gerne erst die Validierung implementieren, 
bevor wir zur Datenbank-Logik kommen. Was denkst du?"

❌ Schlecht:
(Schweigend Code schreiben)
```

#### 2. Denke laut
```
✅ Gut (Driver):
"Ok, ich erstelle jetzt eine Funktion... 
sie braucht zwei Parameter... 
ich nenne sie calculateTotal..."

❌ Schlecht:
(Tippt schweigend)
```

#### 3. Respektiere deinen Partner
```
✅ Gut:
"Ich sehe, was du meinst. Lass uns beide Ansätze kurz 
diskutieren und dann entscheiden."

❌ Schlecht:
"Das ist falsch. Mach es so wie ich sage."
```

#### 4. Mache Pausen
```
✅ Gut:
"Lass uns eine 5-Minuten-Pause machen. 
Ich brauche einen Kaffee."

❌ Schlecht:
(4 Stunden durcharbeiten ohne Pause)
```

#### 5. Setze klare Ziele
```
✅ Gut:
"In dieser Session wollen wir die User-Authentifizierung 
fertigstellen. Einverstanden?"

❌ Schlecht:
"Lass uns irgendwas machen."
```

### Pairing-Vereinbarung (Pairing Contract)

Vor dem Pairing klären:

```markdown
## Unsere Pairing-Vereinbarung

### Zeitplan
- Start: 10:00 Uhr
- Ende: 12:00 Uhr
- Pausen: Alle 25 Minuten (5 min)

### Rollen
- Wechsel alle 20 Minuten
- Timer verwenden

### Stil
- Ping-Pong mit TDD

### Kommunikation
- Denke laut
- Frage bei Unklarheiten
- Respektiere Meinungen

### Umgebung
- Mein Computer
- Dein bevorzugter Editor
- Keine Notifications

### Ziel
- User Registration Feature fertigstellen
- Alle Tests grün
- Code reviewed und committed
```

### Remote Pair Programming

#### Tools
- **VS Code Live Share**: Kollaboratives Editing
- **Tuple**: Pair Programming Tool für Mac
- **Pop**: Screen Sharing mit niedrige Latenz
- **Zoom/Meet**: Video-Konferenz
- **Slack/Discord**: Kommunikation

#### Setup
```bash
# VS Code Live Share
# 1. Extension installieren
code --install-extension ms-vsliveshare.vsliveshare

# 2. Session starten
# Command Palette: "Live Share: Start Collaboration Session"

# 3. Link teilen
# Partner kann beitreten und gemeinsam editieren
```

#### Remote Best Practices
1. **Gute Audio-Qualität**: Investiere in ein gutes Mikrofon
2. **Video an**: Hilft bei Kommunikation
3. **Screen-Sharing**: Beide sollten Bildschirm sehen können
4. **Klare Kommunikation**: Noch wichtiger als vor Ort
5. **Regelmässige Checks**: "Siehst du meinen Bildschirm?"

### Wann Pair Programming?

**Gut geeignet für:**
- Komplexe Probleme
- Kritischer Code
- Neue Technologien
- Onboarding
- Wissenstransfer
- Architekturentscheidungen

**Weniger geeignet für:**
- Triviale Tasks
- Gut verstandene Probleme
- Experimentieren/Prototyping
- Recherche
- Individuelle Lernzeit

### Häufige Fehler

#### 1. Cargo Cult Pairing
```
❌ Problem:
Zwei Personen sitzen am Computer, aber nur einer arbeitet.
Der andere schaut auf sein Handy.

✅ Lösung:
Beide aktiv beteiligen. Navigator reviewt und denkt mit.
```

#### 2. Dominanz
```
❌ Problem:
Eine Person übernimmt komplett, die andere wird passiv.

✅ Lösung:
Regelmässige Rollenwechsel. Strong-Style Pairing.
```

#### 3. Keine Pausen
```
❌ Problem:
Stundenlang ohne Pause pairen führt zu Erschöpfung.

✅ Lösung:
Pomodoro-Technik. Regelmässige Pausen.
```

#### 4. Kein Ziel
```
❌ Problem:
Ziellos herumprogrammieren ohne klare Richtung.

✅ Lösung:
Vor dem Pairing Ziele definieren. Task-Liste führen.
```

## 🔨 Übungen

### Übung 1: Ping-Pong TDD
Arbeitet zu zweit an der String Calculator Kata:

**Setup:**
1. Person A schreibt ersten Test
2. Person B macht ihn grün
3. Person B schreibt nächsten Test
4. Person A macht ihn grün
5. Wiederholen

**Regeln:**
- Wechsel nach jedem grünen Test
- Kommuniziert laut
- Refactored gemeinsam

### Übung 2: Strong-Style Pairing
Implementiert eine Todo-Liste:

**Setup:**
1. Navigator beschreibt, was zu tun ist
2. Driver implementiert nach Anweisung
3. Wechsel alle 10 Minuten

**Features:**
- Todo hinzufügen
- Todo als erledigt markieren
- Todos filtern (alle/aktiv/erledigt)
- Todo löschen

### Übung 3: Code Review Pairing
Nehmt existierenden Code und reviewt ihn gemeinsam:

**Ablauf:**
1. Driver zeigt Code
2. Navigator reviewt und stellt Fragen
3. Gemeinsam Verbesserungen identifizieren
4. Driver implementiert Änderungen
5. Wechsel

**Fokus:**
- Code-Qualität
- Lesbarkeit
- Testabdeckung
- Best Practices

### Übung 4: Remote Pairing
Probiert Remote Pair Programming:

**Setup:**
1. VS Code Live Share installieren
2. Session starten
3. Partner einladen
4. Gemeinsam an Task arbeiten

**Task:**
Implementiert ein einfaches REST API mit Express:
- GET /users
- POST /users
- GET /users/:id
- PUT /users/:id
- DELETE /users/:id

## 📚 Ressourcen

- [Pair Programming Illuminated (Laurie Williams)](https://www.amazon.com/Pair-Programming-Illuminated-Laurie-Williams/dp/0201745763)
- [On Pair Programming (Martin Fowler)](https://martinfowler.com/articles/on-pair-programming.html)
- [Tuple's Pair Programming Guide](https://tuple.app/pair-programming-guide/)
- [VS Code Live Share](https://visualstudio.microsoft.com/services/live-share/)

## ✅ Checkpoint

Bevor Sie zur nächsten Session übergehen, stellen Sie sicher, dass Sie:
- [ ] Die Rollen Driver und Navigator verstehen
- [ ] Verschiedene Pairing-Stile kennen
- [ ] Mindestens eine Pairing-Session durchgeführt haben
- [ ] Die Vorteile von Pair Programming erklären können
- [ ] Best Practices für effektives Pairing kennen
- [ ] Remote Pairing Tools ausprobiert haben
