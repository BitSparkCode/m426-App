# 04 Funktionen

[Zurück zur Übersicht](README.md)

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
