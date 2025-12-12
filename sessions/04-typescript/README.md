# Session 4: TypeScript Grundlagen

## 🎯 Lernziele

Nach dieser Session können Sie:
- Den Unterschied zwischen JavaScript und TypeScript erklären
- TypeScript-Projekte einrichten und kompilieren
- Grundlegende Typen in TypeScript verwenden
- Interfaces und Type Aliases definieren
- Funktionen mit Typen versehen
- Klassen in TypeScript erstellen

## 📖 Inhalt

### Was ist TypeScript?

TypeScript ist eine von Microsoft entwickelte Programmiersprache, die auf JavaScript aufbaut und optionale statische Typisierung hinzufügt.

**Eigenschaften:**
- Superset von JavaScript (jeder JS-Code ist gültiger TS-Code)
- Kompiliert zu JavaScript
- Statische Typenprüfung zur Entwicklungszeit
- Bessere IDE-Unterstützung (Autocomplete, Refactoring)
- Moderne JavaScript-Features

**Vorteile:**
- Fehler werden früh erkannt (zur Entwicklungszeit statt zur Laufzeit)
- Bessere Code-Dokumentation durch Typen
- Sicheres Refactoring
- Verbesserte Entwicklererfahrung
- Skalierbarkeit für grosse Projekte

### Setup

#### Installation
```bash
# Node.js und npm müssen installiert sein

# TypeScript global installieren
npm install -g typescript

# Version prüfen
tsc --version

# Oder lokal im Projekt
npm init -y
npm install --save-dev typescript
```

#### TypeScript-Konfiguration
```bash
# tsconfig.json erstellen
tsc --init
```

**Wichtige tsconfig.json Optionen:**
```json
{
  "compilerOptions": {
    "target": "ES2020",           // Ziel-JavaScript-Version
    "module": "commonjs",          // Modul-System
    "lib": ["ES2020"],             // Verfügbare Bibliotheken
    "outDir": "./dist",            // Ausgabe-Verzeichnis
    "rootDir": "./src",            // Quell-Verzeichnis
    "strict": true,                // Alle strikten Checks aktivieren
    "esModuleInterop": true,       // CommonJS/ES Module Kompatibilität
    "skipLibCheck": true,          // Lib-Checks überspringen
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

#### Kompilieren
```bash
# Einzelne Datei
tsc app.ts

# Alle Dateien gemäss tsconfig.json
tsc

# Watch-Modus
tsc --watch
tsc -w
```

### Grundlegende Typen

#### Primitive Typen
```typescript
// String
let name: string = "Alice";
let greeting: string = `Hello, ${name}`;

// Number
let age: number = 25;
let price: number = 19.99;
let hex: number = 0xf00d;

// Boolean
let isActive: boolean = true;
let hasPermission: boolean = false;

// Null und Undefined
let nothing: null = null;
let notDefined: undefined = undefined;

// Any (vermeiden!)
let anything: any = "could be anything";
anything = 42;
anything = true;

// Unknown (sicherer als any)
let userInput: unknown = getUserInput();
if (typeof userInput === "string") {
    console.log(userInput.toUpperCase());
}

// Void (für Funktionen ohne Rückgabewert)
function logMessage(message: string): void {
    console.log(message);
}

// Never (für Funktionen, die nie zurückkehren)
function throwError(message: string): never {
    throw new Error(message);
}
```

#### Arrays
```typescript
// Array-Syntax
let numbers: number[] = [1, 2, 3, 4, 5];
let names: string[] = ["Alice", "Bob", "Charlie"];

// Generic-Syntax
let scores: Array<number> = [95, 87, 92];

// Mixed Arrays (Tuple)
let person: [string, number] = ["Alice", 25];
let rgb: [number, number, number] = [255, 0, 128];
```

#### Objekte
```typescript
// Objekt-Typ inline
let user: { name: string; age: number } = {
    name: "Alice",
    age: 25
};

// Optionale Properties
let config: { host: string; port?: number } = {
    host: "localhost"
    // port ist optional
};

// Readonly Properties
let point: { readonly x: number; readonly y: number } = {
    x: 10,
    y: 20
};
// point.x = 5; // Fehler!
```

### Interfaces

Interfaces definieren die Struktur von Objekten:

```typescript
// Einfaches Interface
interface User {
    id: number;
    name: string;
    email: string;
}

let user: User = {
    id: 1,
    name: "Alice",
    email: "alice@example.com"
};

// Optionale Properties
interface Config {
    host: string;
    port?: number;
    timeout?: number;
}

// Readonly Properties
interface Point {
    readonly x: number;
    readonly y: number;
}

// Methoden
interface Calculator {
    add(a: number, b: number): number;
    subtract(a: number, b: number): number;
}

let calc: Calculator = {
    add: (a, b) => a + b,
    subtract: (a, b) => a - b
};

// Interface erweitern
interface Person {
    name: string;
    age: number;
}

interface Employee extends Person {
    employeeId: number;
    department: string;
}

let employee: Employee = {
    name: "Bob",
    age: 30,
    employeeId: 12345,
    department: "IT"
};
```

### Type Aliases

Type Aliases erstellen Namen für Typen:

```typescript
// Einfacher Alias
type ID = number | string;
let userId: ID = 123;
let productId: ID = "ABC-123";

// Objekt-Typ
type Point = {
    x: number;
    y: number;
};

// Union Types
type Status = "pending" | "approved" | "rejected";
let orderStatus: Status = "pending";
// orderStatus = "invalid"; // Fehler!

// Intersection Types
type Draggable = {
    drag(): void;
};

type Resizable = {
    resize(): void;
};

type UIWidget = Draggable & Resizable;

let widget: UIWidget = {
    drag() { console.log("Dragging"); },
    resize() { console.log("Resizing"); }
};
```

**Interface vs. Type Alias:**
- Interfaces können erweitert werden (extends)
- Type Aliases können Union/Intersection Types darstellen
- Interfaces können mehrfach deklariert werden (Declaration Merging)
- Für Objekte: Beide funktionieren, Interface ist idiomatischer

### Funktionen

```typescript
// Funktionsdeklaration mit Typen
function add(a: number, b: number): number {
    return a + b;
}

// Arrow Function
const multiply = (a: number, b: number): number => {
    return a * b;
};

// Optionale Parameter
function greet(name: string, greeting?: string): string {
    return `${greeting || "Hello"}, ${name}`;
}

// Default Parameter
function createUser(name: string, role: string = "user"): void {
    console.log(`${name} is a ${role}`);
}

// Rest Parameter
function sum(...numbers: number[]): number {
    return numbers.reduce((total, n) => total + n, 0);
}

// Function Type
type MathOperation = (a: number, b: number) => number;

const divide: MathOperation = (a, b) => a / b;

// Callback mit Typen
function processArray(arr: number[], callback: (n: number) => number): number[] {
    return arr.map(callback);
}

let doubled = processArray([1, 2, 3], n => n * 2);
```

### Klassen

```typescript
// Einfache Klasse
class Person {
    name: string;
    age: number;

    constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
    }

    greet(): string {
        return `Hello, I'm ${this.name}`;
    }
}

let person = new Person("Alice", 25);
console.log(person.greet());

// Access Modifiers
class BankAccount {
    public accountNumber: string;      // Überall zugreifbar
    private balance: number;            // Nur innerhalb der Klasse
    protected owner: string;            // Klasse und Subklassen

    constructor(accountNumber: string, owner: string) {
        this.accountNumber = accountNumber;
        this.owner = owner;
        this.balance = 0;
    }

    deposit(amount: number): void {
        this.balance += amount;
    }

    getBalance(): number {
        return this.balance;
    }
}

// Kurzschreibweise mit Constructor
class User {
    constructor(
        public id: number,
        public name: string,
        private password: string
    ) {}
}

// Vererbung
class Animal {
    constructor(public name: string) {}

    move(distance: number): void {
        console.log(`${this.name} moved ${distance}m`);
    }
}

class Dog extends Animal {
    bark(): void {
        console.log("Woof! Woof!");
    }
}

let dog = new Dog("Buddy");
dog.bark();
dog.move(10);

// Abstract Classes
abstract class Shape {
    abstract area(): number;
    abstract perimeter(): number;

    describe(): string {
        return `Area: ${this.area()}, Perimeter: ${this.perimeter()}`;
    }
}

class Rectangle extends Shape {
    constructor(private width: number, private height: number) {
        super();
    }

    area(): number {
        return this.width * this.height;
    }

    perimeter(): number {
        return 2 * (this.width + this.height);
    }
}

// Interface Implementation
interface Printable {
    print(): void;
}

class Document implements Printable {
    constructor(private content: string) {}

    print(): void {
        console.log(this.content);
    }
}
```

### Generics

Generics ermöglichen wiederverwendbare, typsichere Komponenten:

```typescript
// Generic Function
function identity<T>(arg: T): T {
    return arg;
}

let num = identity<number>(42);
let str = identity<string>("hello");
let auto = identity(true); // Type inference

// Generic Array Function
function firstElement<T>(arr: T[]): T | undefined {
    return arr[0];
}

// Generic Interface
interface Box<T> {
    value: T;
}

let numberBox: Box<number> = { value: 42 };
let stringBox: Box<string> = { value: "hello" };

// Generic Class
class Stack<T> {
    private items: T[] = [];

    push(item: T): void {
        this.items.push(item);
    }

    pop(): T | undefined {
        return this.items.pop();
    }

    peek(): T | undefined {
        return this.items[this.items.length - 1];
    }
}

let numberStack = new Stack<number>();
numberStack.push(1);
numberStack.push(2);

// Generic Constraints
interface HasLength {
    length: number;
}

function logLength<T extends HasLength>(arg: T): void {
    console.log(arg.length);
}

logLength("hello");      // OK
logLength([1, 2, 3]);    // OK
// logLength(42);        // Fehler: number hat keine length
```

## 🔨 Übungen

### Übung 1: Setup
```bash
# 1. Projekt erstellen
mkdir typescript-uebung
cd typescript-uebung
npm init -y

# 2. TypeScript installieren
npm install --save-dev typescript

# 3. tsconfig.json erstellen
npx tsc --init

# 4. Verzeichnisse erstellen
mkdir src dist

# 5. Erste TypeScript-Datei
# src/index.ts erstellen
```

### Übung 2: Typen und Interfaces
```typescript
// Erstelle ein Interface für einen Benutzer
interface User {
    id: number;
    username: string;
    email: string;
    isActive: boolean;
    role?: "admin" | "user" | "guest";
}

// Erstelle Funktionen
function createUser(username: string, email: string): User {
    return {
        id: Math.floor(Math.random() * 1000),
        username,
        email,
        isActive: true
    };
}

function isAdmin(user: User): boolean {
    return user.role === "admin";
}

// Teste die Funktionen
let user = createUser("alice", "alice@example.com");
console.log(user);
console.log(isAdmin(user));
```

### Übung 3: Klassen
```typescript
// Erstelle eine Klasse für ein Bankkonto
class BankAccount {
    private balance: number = 0;

    constructor(
        public accountNumber: string,
        public owner: string
    ) {}

    deposit(amount: number): void {
        if (amount > 0) {
            this.balance += amount;
        }
    }

    withdraw(amount: number): boolean {
        if (amount > 0 && amount <= this.balance) {
            this.balance -= amount;
            return true;
        }
        return false;
    }

    getBalance(): number {
        return this.balance;
    }
}

// Teste die Klasse
let account = new BankAccount("123456", "Alice");
account.deposit(1000);
console.log(account.getBalance()); // 1000
account.withdraw(300);
console.log(account.getBalance()); // 700
```

### Übung 4: Generics
```typescript
// Erstelle eine generische Queue-Klasse
class Queue<T> {
    private items: T[] = [];

    enqueue(item: T): void {
        this.items.push(item);
    }

    dequeue(): T | undefined {
        return this.items.shift();
    }

    peek(): T | undefined {
        return this.items[0];
    }

    size(): number {
        return this.items.length;
    }

    isEmpty(): boolean {
        return this.items.length === 0;
    }
}

// Teste die Queue
let numberQueue = new Queue<number>();
numberQueue.enqueue(1);
numberQueue.enqueue(2);
numberQueue.enqueue(3);
console.log(numberQueue.dequeue()); // 1
console.log(numberQueue.size());    // 2

let stringQueue = new Queue<string>();
stringQueue.enqueue("hello");
stringQueue.enqueue("world");
```

## 🔨 Praktische Übung

- [Hello, TypeScript!](hello-typescript.md) - Vollständiges Setup-Tutorial mit Projekt, Testing und Debugging

## 📚 Ressourcen

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [TypeScript Playground](https://www.typescriptlang.org/play)
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/)
- [Effective TypeScript](https://effectivetypescript.com/)

## ✅ Checkpoint

Bevor Sie zur nächsten Session übergehen, stellen Sie sicher, dass Sie:
- [ ] TypeScript installieren und konfigurieren können
- [ ] Grundlegende Typen verwenden können
- [ ] Interfaces und Type Aliases erstellen können
- [ ] Funktionen mit Typen versehen können
- [ ] Klassen in TypeScript erstellen können
- [ ] Den Nutzen von Generics verstehen
