# Session 6: Test-Driven Development (TDD)

## 🎯 Lernziele

Nach dieser Session können Sie:
- Den TDD-Zyklus (Red-Green-Refactor) erklären und anwenden
- Die Vorteile von TDD verstehen
- Tests vor dem Produktivcode schreiben
- Inkrementell entwickeln mit TDD
- Häufige TDD-Fehler vermeiden

## 📖 Inhalt

### Was ist Test-Driven Development?

**Test-Driven Development (TDD)** ist eine Entwicklungsmethode, bei der Tests **vor** dem Produktivcode geschrieben werden.

**Kernprinzip:**
> "Schreibe keinen Produktivcode, ohne dass ein fehlschlagender Test existiert."

### Der TDD-Zyklus: Red-Green-Refactor

```
    ┌─────────────┐
    │     RED     │  Schreibe einen fehlschlagenden Test
    │   ❌ Test   │
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │    GREEN    │  Schreibe minimalen Code, damit Test besteht
    │   ✅ Test   │
    └──────┬──────┘
           │
           ▼
    ┌─────────────┐
    │  REFACTOR   │  Verbessere den Code (Tests bleiben grün)
    │   🔧 Code   │
    └──────┬──────┘
           │
           └──────────────┐
                          │
                          ▼
                    (Wiederhole)
```

#### 1. RED - Schreibe einen fehlschlagenden Test
- Schreibe einen Test für die nächste kleine Funktionalität
- Test muss fehlschlagen (sonst testet er nichts Neues)
- Test sollte aus dem richtigen Grund fehlschlagen

#### 2. GREEN - Bringe den Test zum Laufen
- Schreibe den einfachsten Code, der den Test bestehen lässt
- Keine Optimierung, keine zusätzlichen Features
- "Fake it till you make it" ist erlaubt

#### 3. REFACTOR - Verbessere den Code
- Entferne Duplikate
- Verbessere Lesbarkeit
- Optimiere Struktur
- Tests müssen weiterhin grün bleiben

### Warum TDD?

**Vorteile:**
- **Besseres Design**: Tests zwingen zu testbarem Code
- **Dokumentation**: Tests zeigen, wie Code verwendet wird
- **Vertrauen**: Jede Zeile Code ist getestet
- **Schnelleres Feedback**: Fehler werden sofort erkannt
- **Weniger Debugging**: Fehler werden früh gefangen
- **Sicheres Refactoring**: Tests geben Sicherheit
- **Fokus**: Man implementiert nur, was wirklich gebraucht wird (YAGNI)

**Nachteile/Herausforderungen:**
- Anfangs langsamer (langfristig schneller)
- Lernkurve
- Erfordert Disziplin
- Nicht für alle Probleme geeignet (z.B. UI, Experimente)

### TDD in der Praxis: Beispiel

**Aufgabe**: Implementiere eine Funktion `fizzBuzz(n)`, die:
- "Fizz" zurückgibt, wenn n durch 3 teilbar ist
- "Buzz" zurückgibt, wenn n durch 5 teilbar ist
- "FizzBuzz" zurückgibt, wenn n durch 3 und 5 teilbar ist
- Sonst die Zahl als String zurückgibt

#### Iteration 1: RED
```typescript
// fizzBuzz.test.ts
import { fizzBuzz } from './fizzBuzz';

describe('fizzBuzz', () => {
    it('should return "1" for 1', () => {
        expect(fizzBuzz(1)).toBe("1");
    });
});
```

Test läuft nicht (Funktion existiert nicht) ❌

#### Iteration 1: GREEN
```typescript
// fizzBuzz.ts
export function fizzBuzz(n: number): string {
    return "1";
}
```

Test besteht ✅ (auch wenn die Implementierung "falsch" ist)

#### Iteration 1: REFACTOR
Nichts zu refactoren.

#### Iteration 2: RED
```typescript
it('should return "2" for 2', () => {
    expect(fizzBuzz(2)).toBe("2");
});
```

Test schlägt fehl ❌

#### Iteration 2: GREEN
```typescript
export function fizzBuzz(n: number): string {
    if (n === 1) return "1";
    return "2";
}
```

Tests bestehen ✅

#### Iteration 2: REFACTOR
```typescript
export function fizzBuzz(n: number): string {
    return n.toString();
}
```

Tests bestehen weiterhin ✅

#### Iteration 3: RED
```typescript
it('should return "Fizz" for 3', () => {
    expect(fizzBuzz(3)).toBe("Fizz");
});
```

Test schlägt fehl ❌

#### Iteration 3: GREEN
```typescript
export function fizzBuzz(n: number): string {
    if (n === 3) return "Fizz";
    return n.toString();
}
```

Tests bestehen ✅

#### Iteration 4: RED
```typescript
it('should return "Fizz" for 6', () => {
    expect(fizzBuzz(6)).toBe("Fizz");
});
```

Test schlägt fehl ❌

#### Iteration 4: GREEN
```typescript
export function fizzBuzz(n: number): string {
    if (n % 3 === 0) return "Fizz";
    return n.toString();
}
```

Tests bestehen ✅

#### Iteration 5: RED
```typescript
it('should return "Buzz" for 5', () => {
    expect(fizzBuzz(5)).toBe("Buzz");
});
```

Test schlägt fehl ❌

#### Iteration 5: GREEN
```typescript
export function fizzBuzz(n: number): string {
    if (n % 3 === 0) return "Fizz";
    if (n % 5 === 0) return "Buzz";
    return n.toString();
}
```

Tests bestehen ✅

#### Iteration 6: RED
```typescript
it('should return "FizzBuzz" for 15', () => {
    expect(fizzBuzz(15)).toBe("FizzBuzz");
});
```

Test schlägt fehl ❌ (gibt "Fizz" zurück)

#### Iteration 6: GREEN
```typescript
export function fizzBuzz(n: number): string {
    if (n % 15 === 0) return "FizzBuzz";
    if (n % 3 === 0) return "Fizz";
    if (n % 5 === 0) return "Buzz";
    return n.toString();
}
```

Alle Tests bestehen ✅

#### Final: REFACTOR
```typescript
export function fizzBuzz(n: number): string {
    let result = "";
    if (n % 3 === 0) result += "Fizz";
    if (n % 5 === 0) result += "Buzz";
    return result || n.toString();
}
```

Alle Tests bestehen weiterhin ✅

### TDD-Strategien

#### Fake It Till You Make It
Beginne mit der einfachsten (auch "falschen") Implementierung:
```typescript
// Test
expect(add(2, 3)).toBe(5);

// Fake it
function add(a: number, b: number): number {
    return 5; // Hart kodiert
}

// Mehr Tests zwingen zur echten Implementierung
expect(add(3, 4)).toBe(7);
```

#### Triangulation
Verwende mehrere Tests, um zur Generalisierung zu kommen:
```typescript
// Test 1
expect(multiply(2, 3)).toBe(6);
// Implementierung: return 6;

// Test 2
expect(multiply(3, 4)).toBe(12);
// Implementierung: return a * b;
```

#### Obvious Implementation
Wenn die Implementierung offensichtlich ist, schreibe sie direkt:
```typescript
// Test
expect(max(5, 3)).toBe(5);

// Implementierung (offensichtlich)
function max(a: number, b: number): number {
    return a > b ? a : b;
}
```

### TDD Best Practices

#### 1. Baby Steps
Kleine, inkrementelle Schritte:
```typescript
// ❌ Zu gross
it('should handle complete user registration flow', () => { ... });

// ✅ Klein und fokussiert
it('should validate email format', () => { ... });
it('should hash password', () => { ... });
it('should save user to database', () => { ... });
```

#### 2. Test-Liste führen
Schreibe auf, was getestet werden muss:
```
[ ] Empty string returns 0
[ ] Single number returns that number
[ ] Two numbers returns sum
[ ] Multiple numbers returns sum
[ ] Negative numbers throw exception
[ ] Handle newlines as delimiters
```

#### 3. Einfachster Test zuerst
Beginne mit dem einfachsten Fall:
```typescript
// ✅ Start hier
it('should return 0 for empty array', () => {
    expect(sum([])).toBe(0);
});

// Dann komplexere Fälle
it('should sum positive numbers', () => { ... });
it('should handle negative numbers', () => { ... });
```

#### 4. Ein Test zur Zeit
Fokussiere auf einen Test:
```typescript
// ❌ Mehrere Tests gleichzeitig
it('test 1', () => { ... });
it('test 2', () => { ... }); // Beide rot
it('test 3', () => { ... }); // Alle rot

// ✅ Einer nach dem anderen
it('test 1', () => { ... }); // Rot → Grün
// Dann nächster Test
```

#### 5. Tests sollten schnell sein
```typescript
// ❌ Langsam
it('should process data', async () => {
    await sleep(1000);
    // ...
});

// ✅ Schnell
it('should process data', () => {
    // Keine echten Delays, mocke sie
});
```

### Häufige TDD-Fehler

#### 1. Zu grosse Schritte
```typescript
// ❌ Zu viel auf einmal
it('should handle complete checkout process', () => {
    // 50 Zeilen Test-Code
});

// ✅ Kleine Schritte
it('should calculate subtotal', () => { ... });
it('should apply discount', () => { ... });
it('should calculate tax', () => { ... });
```

#### 2. Tests nach dem Code schreiben
```typescript
// ❌ Kein TDD
// 1. Code schreiben
function calculate() { ... }
// 2. Test schreiben
it('should calculate', () => { ... });

// ✅ TDD
// 1. Test schreiben
it('should calculate', () => { ... });
// 2. Code schreiben
function calculate() { ... }
```

#### 3. Zu viel auf einmal grün machen
```typescript
// ❌ Zu viel Implementierung
function fizzBuzz(n: number): string {
    // Komplette Lösung auf einmal
    if (n % 15 === 0) return "FizzBuzz";
    if (n % 3 === 0) return "Fizz";
    if (n % 5 === 0) return "Buzz";
    return n.toString();
}

// ✅ Inkrementell
// Erst: return "1";
// Dann: return n.toString();
// Dann: if (n % 3 === 0) return "Fizz"; ...
```

#### 4. Refactoring überspringen
```typescript
// ❌ Code-Duplikation ignorieren
function processA() {
    // Duplikation
    validate();
    transform();
    save();
}

function processB() {
    // Duplikation
    validate();
    transform();
    save();
}

// ✅ Refactoren
function process(data) {
    validate(data);
    transform(data);
    save(data);
}
```

#### 5. Tests nicht laufen lassen
```typescript
// ❌ Test schreiben, aber nicht ausführen
it('should work', () => {
    // Test geschrieben, aber nie ausgeführt
});

// ✅ Immer ausführen
// npm test nach jedem Test/Code-Änderung
```

### TDD und Design

TDD führt zu besserem Design:

#### Dependency Injection
```typescript
// ❌ Schwer zu testen
class OrderService {
    processOrder(order: Order) {
        const db = new Database(); // Direkte Abhängigkeit
        db.save(order);
    }
}

// ✅ Leicht zu testen
class OrderService {
    constructor(private db: IDatabase) {} // Injiziert

    processOrder(order: Order) {
        this.db.save(order);
    }
}
```

#### Single Responsibility
```typescript
// ❌ Zu viele Verantwortlichkeiten
class User {
    validateEmail() { ... }
    hashPassword() { ... }
    sendWelcomeEmail() { ... }
    saveToDatabase() { ... }
}

// ✅ Getrennte Verantwortlichkeiten
class EmailValidator { ... }
class PasswordHasher { ... }
class EmailService { ... }
class UserRepository { ... }
```

### Wann TDD verwenden?

**Gut geeignet für:**
- Business-Logik
- Algorithmen
- Utilities und Helper-Funktionen
- APIs und Services
- Datenverarbeitung

**Weniger geeignet für:**
- Prototypen und Experimente
- UI-Layout (besser: E2E-Tests)
- Sehr einfache CRUD-Operationen
- Spike-Solutions (Technologie-Evaluation)

## 🔨 Übungen

### Übung 1: String Calculator (TDD Kata)
Implementiere einen String Calculator mit TDD:

**Anforderungen (Schritt für Schritt):**
1. Leerer String → 0
2. Ein Zahl → die Zahl
3. Zwei Zahlen (komma-getrennt) → Summe
4. Beliebig viele Zahlen → Summe
5. Newline als Delimiter
6. Negative Zahlen werfen Exception

```typescript
// Starte hier
describe('StringCalculator', () => {
    it('should return 0 for empty string', () => {
        expect(add("")).toBe(0);
    });

    // Füge Tests hinzu, einer nach dem anderen
});
```

### Übung 2: Bowling Score Calculator
Implementiere Bowling-Score-Berechnung mit TDD:

**Regeln:**
- 10 Frames
- Strike: Alle Pins im ersten Wurf
- Spare: Alle Pins in zwei Würfen
- Score: Summe + Boni für Strikes/Spares

```typescript
describe('BowlingGame', () => {
    let game: BowlingGame;

    beforeEach(() => {
        game = new BowlingGame();
    });

    it('should score 0 for gutter game', () => {
        rollMany(20, 0);
        expect(game.score()).toBe(0);
    });

    // Weitere Tests...
});
```

### Übung 3: Roman Numerals Converter
Konvertiere arabische Zahlen in römische Zahlen:

**Beispiele:**
- 1 → "I"
- 5 → "V"
- 9 → "IX"
- 27 → "XXVII"

```typescript
describe('RomanNumerals', () => {
    it('should convert 1 to I', () => {
        expect(toRoman(1)).toBe("I");
    });

    // Weitere Tests...
});
```

## 📚 Ressourcen

- [Test Driven Development: By Example (Kent Beck)](https://www.amazon.com/Test-Driven-Development-Kent-Beck/dp/0321146530)
- [TDD Kata Catalog](http://codingdojo.org/kata/)
- [Growing Object-Oriented Software, Guided by Tests](https://www.amazon.com/Growing-Object-Oriented-Software-Guided-Tests/dp/0321503627)
- [Clean Code (Robert C. Martin)](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)

## ✅ Checkpoint

Bevor Sie zur nächsten Session übergehen, stellen Sie sicher, dass Sie:
- [ ] Den Red-Green-Refactor Zyklus erklären können
- [ ] Tests vor dem Produktivcode schreiben können
- [ ] Inkrementell in kleinen Schritten entwickeln können
- [ ] Die Vorteile von TDD verstehen
- [ ] Häufige TDD-Fehler vermeiden können
- [ ] Mindestens ein TDD Kata durchgeführt haben
