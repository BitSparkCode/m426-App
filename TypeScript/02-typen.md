# 02 Typen

[Zurück zur Übersicht](README.md)

## Was ist TypeScript?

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

## Primitive Typen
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

## Arrays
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

## Objekte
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
