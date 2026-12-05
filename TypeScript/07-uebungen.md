# 07 Übungen

[Zurück zur Übersicht](README.md)

Lösen Sie die Übungen im Projekt aus [01 Projekt-Setup](01-projekt-setup.md), jede in einer eigenen Datei unter `src/`.

## Übung 1: Typen und Interfaces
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

## Übung 2: Klassen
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

## Übung 3: Generics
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
