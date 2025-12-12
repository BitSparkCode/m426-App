# Session 5: Unit Testing

## 🎯 Lernziele

Nach dieser Session können Sie:
- Erklären, was Unit Testing ist und warum es wichtig ist
- Unit Tests mit Jest schreiben und ausführen
- Die Arrange-Act-Assert Struktur anwenden
- Test-Doubles (Mocks, Stubs, Spies) verwenden
- Code Coverage verstehen und interpretieren
- Testbare Code-Strukturen erkennen

## 📖 Inhalt

### Was ist Unit Testing?

**Unit Testing** ist das automatisierte Testen einzelner Einheiten (Units) von Code – typischerweise Funktionen oder Methoden – isoliert vom Rest des Systems.

**Eigenschaften:**
- Testet kleine, isolierte Code-Einheiten
- Schnell ausführbar
- Automatisiert und wiederholbar
- Unabhängig von externen Systemen
- Deterministisch (gleiches Ergebnis bei gleicher Eingabe)

**Vorteile:**
- Frühe Fehlererkennung
- Dokumentation durch Tests
- Sicheres Refactoring
- Besseres Design (testbarer Code ist oft besserer Code)
- Regression Prevention
- Schnelles Feedback

### Test-Pyramide

```
        /\
       /  \
      / UI \
     /------\
    /        \
   /Integration\
  /--------------\
 /                \
/   Unit Tests     \
--------------------
```

- **Unit Tests**: Viele, schnell, isoliert
- **Integration Tests**: Weniger, testen Zusammenspiel
- **UI/E2E Tests**: Wenige, langsam, testen Gesamtsystem

### Jest Setup

Jest ist ein JavaScript-Testing-Framework von Facebook.

#### Installation
```bash
# Mit npm
npm install --save-dev jest

# Für TypeScript
npm install --save-dev jest @types/jest ts-jest

# ts-jest konfigurieren
npx ts-jest config:init
```

#### package.json konfigurieren
```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
```

#### jest.config.js (für TypeScript)
```javascript
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  roots: ['<rootDir>/src'],
  testMatch: ['**/__tests__/**/*.ts', '**/?(*.)+(spec|test).ts'],
  collectCoverageFrom: [
    'src/**/*.ts',
    '!src/**/*.d.ts',
    '!src/**/*.test.ts'
  ]
};
```

### Erster Test

#### Produktivcode (src/calculator.ts)
```typescript
export function add(a: number, b: number): number {
    return a + b;
}

export function subtract(a: number, b: number): number {
    return a - b;
}

export function multiply(a: number, b: number): number {
    return a * b;
}

export function divide(a: number, b: number): number {
    if (b === 0) {
        throw new Error("Division by zero");
    }
    return a / b;
}
```

#### Test (src/calculator.test.ts)
```typescript
import { add, subtract, multiply, divide } from './calculator';

describe('Calculator', () => {
    describe('add', () => {
        it('should add two positive numbers', () => {
            expect(add(2, 3)).toBe(5);
        });

        it('should add negative numbers', () => {
            expect(add(-2, -3)).toBe(-5);
        });

        it('should add zero', () => {
            expect(add(5, 0)).toBe(5);
        });
    });

    describe('divide', () => {
        it('should divide two numbers', () => {
            expect(divide(10, 2)).toBe(5);
        });

        it('should throw error when dividing by zero', () => {
            expect(() => divide(10, 0)).toThrow("Division by zero");
        });
    });
});
```

### Test-Struktur: Arrange-Act-Assert (AAA)

```typescript
it('should calculate total price with discount', () => {
    // Arrange: Setup
    const price = 100;
    const discount = 0.2;
    const calculator = new PriceCalculator();

    // Act: Ausführung
    const result = calculator.calculateTotal(price, discount);

    // Assert: Überprüfung
    expect(result).toBe(80);
});
```

**Alternative: Given-When-Then (BDD-Stil):**
```typescript
it('should calculate total price with discount', () => {
    // Given
    const price = 100;
    const discount = 0.2;

    // When
    const result = calculateTotal(price, discount);

    // Then
    expect(result).toBe(80);
});
```

### Jest Matchers

```typescript
// Gleichheit
expect(value).toBe(4);                    // === (Referenz)
expect(value).toEqual({ name: "Alice" }); // Deep equality
expect(value).not.toBe(5);

// Truthiness
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeUndefined();
expect(value).toBeDefined();

// Zahlen
expect(value).toBeGreaterThan(3);
expect(value).toBeGreaterThanOrEqual(3.5);
expect(value).toBeLessThan(5);
expect(value).toBeLessThanOrEqual(4.5);
expect(value).toBeCloseTo(0.3); // Für Floating Point

// Strings
expect(value).toMatch(/pattern/);
expect(value).toContain("substring");

// Arrays und Iterables
expect(array).toContain(item);
expect(array).toHaveLength(3);
expect(array).toEqual(expect.arrayContaining([1, 2]));

// Objekte
expect(obj).toHaveProperty('name');
expect(obj).toHaveProperty('name', 'Alice');
expect(obj).toMatchObject({ name: 'Alice' });

// Exceptions
expect(() => fn()).toThrow();
expect(() => fn()).toThrow(Error);
expect(() => fn()).toThrow("error message");

// Promises
await expect(promise).resolves.toBe(value);
await expect(promise).rejects.toThrow();
```

### Setup und Teardown

```typescript
describe('Database Tests', () => {
    let db: Database;

    // Vor allen Tests in dieser Suite
    beforeAll(() => {
        db = new Database();
        db.connect();
    });

    // Nach allen Tests in dieser Suite
    afterAll(() => {
        db.disconnect();
    });

    // Vor jedem Test
    beforeEach(() => {
        db.clear();
    });

    // Nach jedem Test
    afterEach(() => {
        db.cleanup();
    });

    it('should insert user', () => {
        db.insert({ name: 'Alice' });
        expect(db.count()).toBe(1);
    });

    it('should delete user', () => {
        db.insert({ name: 'Bob' });
        db.delete('Bob');
        expect(db.count()).toBe(0);
    });
});
```

### Test-Doubles

#### Mock
Ersetzt eine Abhängigkeit und erlaubt Verifikation:

```typescript
// Funktion mocken
const mockFn = jest.fn();
mockFn.mockReturnValue(42);
mockFn.mockReturnValueOnce(1).mockReturnValueOnce(2);

expect(mockFn()).toBe(1);
expect(mockFn()).toBe(2);
expect(mockFn()).toBe(42);

expect(mockFn).toHaveBeenCalled();
expect(mockFn).toHaveBeenCalledTimes(3);
expect(mockFn).toHaveBeenCalledWith(arg1, arg2);

// Modul mocken
jest.mock('./userService');
import { UserService } from './userService';

const mockGetUser = UserService.prototype.getUser as jest.Mock;
mockGetUser.mockResolvedValue({ id: 1, name: 'Alice' });
```

#### Spy
Überwacht Aufrufe ohne Verhalten zu ändern:

```typescript
const calculator = {
    add: (a: number, b: number) => a + b
};

const spy = jest.spyOn(calculator, 'add');

calculator.add(2, 3);

expect(spy).toHaveBeenCalledWith(2, 3);
expect(spy).toHaveReturnedWith(5);

spy.mockRestore(); // Original wiederherstellen
```

#### Stub
Liefert vordefinierte Antworten:

```typescript
class UserRepository {
    findById(id: number): User | null {
        // Stub: Immer gleiche Antwort
        return { id: 1, name: 'Test User' };
    }
}
```

### Testbare Code-Strukturen

#### ❌ Schlecht: Schwer testbar
```typescript
function processOrder() {
    const db = new Database(); // Direkte Abhängigkeit
    const user = db.getUser(123);
    const price = calculatePrice(user);
    sendEmail(user.email, price); // Side Effect
    return price;
}
```

#### ✅ Gut: Leicht testbar
```typescript
function processOrder(
    db: IDatabase,
    emailService: IEmailService,
    userId: number
): number {
    const user = db.getUser(userId);
    const price = calculatePrice(user);
    emailService.send(user.email, price);
    return price;
}

// Test
it('should process order', () => {
    const mockDb = { getUser: jest.fn().mockReturnValue(testUser) };
    const mockEmail = { send: jest.fn() };

    const price = processOrder(mockDb, mockEmail, 123);

    expect(price).toBe(100);
    expect(mockEmail.send).toHaveBeenCalledWith('user@test.com', 100);
});
```

**Prinzipien für testbaren Code:**
1. **Dependency Injection**: Abhängigkeiten übergeben, nicht erstellen
2. **Pure Functions**: Keine Side Effects
3. **Single Responsibility**: Eine Funktion, eine Aufgabe
4. **Interfaces**: Gegen Abstraktionen programmieren
5. **Kleine Funktionen**: Einfacher zu testen

### Code Coverage

Code Coverage misst, wie viel Code durch Tests abgedeckt ist:

```bash
# Coverage Report generieren
npm test -- --coverage
```

**Metriken:**
- **Statement Coverage**: Prozentsatz ausgeführter Anweisungen
- **Branch Coverage**: Prozentsatz getesteter Verzweigungen (if/else)
- **Function Coverage**: Prozentsatz aufgerufener Funktionen
- **Line Coverage**: Prozentsatz ausgeführter Zeilen

**Beispiel:**
```
File           | % Stmts | % Branch | % Funcs | % Lines |
---------------|---------|----------|---------|---------|
calculator.ts  |   100   |   100    |   100   |   100   |
userService.ts |   85.7  |   75     |   80    |   85.7  |
```

**Wichtig:**
- 100% Coverage ≠ perfekte Tests
- Coverage ist ein Indikator, keine Garantie
- Qualität der Tests > Quantität
- Fokus auf kritischen Code

### Best Practices

1. **Test-Namen sind Dokumentation**
   ```typescript
   // ❌ Schlecht
   it('test1', () => { ... });

   // ✅ Gut
   it('should return null when user is not found', () => { ... });
   ```

2. **Ein Konzept pro Test**
   ```typescript
   // ❌ Schlecht: Testet zu viel
   it('should handle user operations', () => {
       expect(createUser()).toBeDefined();
       expect(deleteUser()).toBe(true);
       expect(updateUser()).not.toThrow();
   });

   // ✅ Gut: Fokussiert
   it('should create user', () => { ... });
   it('should delete user', () => { ... });
   it('should update user', () => { ... });
   ```

3. **Keine Logik in Tests**
   ```typescript
   // ❌ Schlecht
   it('should calculate sum', () => {
       let sum = 0;
       for (let i = 0; i < numbers.length; i++) {
           sum += numbers[i];
       }
       expect(calculateSum(numbers)).toBe(sum);
   });

   // ✅ Gut
   it('should calculate sum', () => {
       expect(calculateSum([1, 2, 3])).toBe(6);
   });
   ```

4. **Tests sind unabhängig**
   ```typescript
   // ❌ Schlecht: Tests beeinflussen sich
   let counter = 0;
   it('test 1', () => { counter++; });
   it('test 2', () => { expect(counter).toBe(1); }); // Fragil!

   // ✅ Gut: Unabhängig
   it('test 1', () => {
       let counter = 0;
       counter++;
       expect(counter).toBe(1);
   });
   ```

5. **Testen Sie das Verhalten, nicht die Implementierung**
   ```typescript
   // ❌ Schlecht: Implementierungsdetail
   it('should call helper function', () => {
       const spy = jest.spyOn(obj, 'helperFunction');
       obj.mainFunction();
       expect(spy).toHaveBeenCalled();
   });

   // ✅ Gut: Verhalten
   it('should return correct result', () => {
       expect(obj.mainFunction()).toBe(expectedResult);
   });
   ```

## 🔨 Übungen

### Übung 1: String-Utilities testen
```typescript
// src/stringUtils.ts
export function capitalize(str: string): string {
    if (!str) return '';
    return str.charAt(0).toUpperCase() + str.slice(1).toLowerCase();
}

export function reverse(str: string): string {
    return str.split('').reverse().join('');
}

export function isPalindrome(str: string): boolean {
    const cleaned = str.toLowerCase().replace(/[^a-z0-9]/g, '');
    return cleaned === cleaned.split('').reverse().join('');
}

// Schreibe Tests für diese Funktionen!
```

### Übung 2: User Service mit Mocks
```typescript
// src/userService.ts
interface IDatabase {
    findUser(id: number): User | null;
    saveUser(user: User): void;
}

export class UserService {
    constructor(private db: IDatabase) {}

    getUser(id: number): User | null {
        return this.db.findUser(id);
    }

    createUser(name: string, email: string): User {
        const user = { id: Date.now(), name, email };
        this.db.saveUser(user);
        return user;
    }
}

// Schreibe Tests mit gemockter Database!
```

### Übung 3: Shopping Cart
```typescript
// Implementiere und teste eine Shopping Cart Klasse
// - addItem(item, quantity)
// - removeItem(itemId)
// - getTotal()
// - applyDiscount(percentage)
// - clear()
```

## 📚 Ressourcen

- [Jest Documentation](https://jestjs.io/docs/getting-started)
- [Testing JavaScript](https://testingjavascript.com/)
- [Test Driven Development by Example (Kent Beck)](https://www.amazon.com/Test-Driven-Development-Kent-Beck/dp/0321146530)

## ✅ Checkpoint

Bevor Sie zur nächsten Session übergehen, stellen Sie sicher, dass Sie:
- [ ] Jest installieren und konfigurieren können
- [ ] Unit Tests mit AAA-Struktur schreiben können
- [ ] Jest Matchers verwenden können
- [ ] Test-Doubles (Mocks, Spies) einsetzen können
- [ ] Code Coverage interpretieren können
- [ ] Testbaren Code erkennen können
