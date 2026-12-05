# 03 Interfaces und Type Aliases

[Zurück zur Übersicht](README.md)

## Interfaces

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

## Type Aliases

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
