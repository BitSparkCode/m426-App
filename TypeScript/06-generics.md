# 06 Generics

[Zurück zur Übersicht](README.md)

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
