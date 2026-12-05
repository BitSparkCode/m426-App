# 05 Klassen

[Zurück zur Übersicht](README.md)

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
