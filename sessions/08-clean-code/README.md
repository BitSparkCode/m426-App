# Session 8: Clean Code

## 🎯 Lernziele

Nach dieser Session können Sie:
- Die Prinzipien von Clean Code erklären
- Aussagekräftige Namen wählen
- Funktionen sauber strukturieren
- Code-Kommentare richtig einsetzen
- Code Smells erkennen
- SOLID-Prinzipien anwenden

## 📖 Inhalt

### Was ist Clean Code?

> "Clean code is code that has been taken care of. Someone has taken the time to keep it simple and orderly."
> – Robert C. Martin

**Clean Code ist:**
- Lesbar und verständlich
- Einfach und direkt
- Wartbar und erweiterbar
- Getestet
- Ohne Duplikation

**Warum Clean Code?**
- Code wird häufiger gelesen als geschrieben
- Wartungskosten sind höher als Entwicklungskosten
- Technische Schulden vermeiden
- Produktivität erhalten
- Bugs reduzieren

### Aussagekräftige Namen

#### Prinzipien
1. **Intention-Revealing**: Name sagt, was er tut
2. **Pronounceable**: Aussprechbar
3. **Searchable**: Suchbar
4. **No Mental Mapping**: Keine Übersetzung nötig
5. **Consistent**: Konsistent im ganzen Projekt

#### Variablen
```typescript
// ❌ Schlecht
let d: number; // elapsed time in days
let list: any[];

// ✅ Gut
let elapsedTimeInDays: number;
let accounts: Account[];
```

#### Funktionen
```typescript
// ❌ Schlecht
function calc(a: number, b: number): number {
    return a * b * 0.19;
}

// ✅ Gut
function calculateTaxAmount(netPrice: number, quantity: number): number {
    const TAX_RATE = 0.19;
    return netPrice * quantity * TAX_RATE;
}
```

#### Klassen
```typescript
// ❌ Schlecht
class Data { }
class Manager { }
class Info { }

// ✅ Gut
class Customer { }
class OrderProcessor { }
class UserAccount { }
```

#### Booleans
```typescript
// ❌ Schlecht
let flag: boolean;
let check: boolean;

// ✅ Gut
let isActive: boolean;
let hasPermission: boolean;
let canEdit: boolean;
let shouldUpdate: boolean;
```

#### Konstanten
```typescript
// ❌ Schlecht
const x = 86400;

// ✅ Gut
const SECONDS_PER_DAY = 86400;
const MAX_RETRY_ATTEMPTS = 3;
const DEFAULT_TIMEOUT_MS = 5000;
```

### Funktionen

#### Klein halten
```typescript
// ❌ Schlecht: Zu lang
function processOrder(order: Order): void {
    // 100 Zeilen Code
    // Validierung
    // Berechnung
    // Speicherung
    // Email
    // Logging
}

// ✅ Gut: Kleine, fokussierte Funktionen
function processOrder(order: Order): void {
    validateOrder(order);
    const total = calculateTotal(order);
    saveOrder(order, total);
    sendConfirmationEmail(order);
    logOrderProcessed(order);
}
```

#### Eine Aufgabe
```typescript
// ❌ Schlecht: Macht zu viel
function saveUser(user: User): void {
    validateEmail(user.email);
    hashPassword(user.password);
    db.save(user);
    sendWelcomeEmail(user);
    logUserCreated(user);
}

// ✅ Gut: Jede Funktion eine Aufgabe
function createUser(user: User): void {
    const validatedUser = validateUser(user);
    const hashedUser = hashUserPassword(validatedUser);
    return saveUser(hashedUser);
}

function onUserCreated(user: User): void {
    sendWelcomeEmail(user);
    logUserCreated(user);
}
```

#### Wenige Parameter
```typescript
// ❌ Schlecht: Zu viele Parameter
function createUser(
    name: string,
    email: string,
    password: string,
    age: number,
    address: string,
    phone: string,
    role: string
): User {
    // ...
}

// ✅ Gut: Objekt als Parameter
interface CreateUserDto {
    name: string;
    email: string;
    password: string;
    age: number;
    address: string;
    phone: string;
    role: string;
}

function createUser(userData: CreateUserDto): User {
    // ...
}
```

#### Keine Side Effects
```typescript
// ❌ Schlecht: Unerwarteter Side Effect
function checkPassword(password: string): boolean {
    if (isValid(password)) {
        initializeSession(); // Side Effect!
        return true;
    }
    return false;
}

// ✅ Gut: Explizit
function checkPassword(password: string): boolean {
    return isValid(password);
}

function loginUser(password: string): boolean {
    if (checkPassword(password)) {
        initializeSession();
        return true;
    }
    return false;
}
```

#### Command-Query Separation
```typescript
// ❌ Schlecht: Macht beides
function setAndReturnName(name: string): string {
    this.name = name;
    return this.name;
}

// ✅ Gut: Getrennt
function setName(name: string): void {
    this.name = name;
}

function getName(): string {
    return this.name;
}
```

### Kommentare

> "Don't comment bad code—rewrite it."
> – Brian Kernighan

#### Gute Kommentare
```typescript
// ✅ Legal Comments
// Copyright (c) 2024 Company Name

// ✅ Informative Comments
// Returns an instance of the Responder being tested
function makeResponder(): Responder {
    return new Responder();
}

// ✅ Explanation of Intent
// We decided to use a simple hash instead of a secure one
// because performance is critical here and security is not

// ✅ Warning of Consequences
// Don't run this test in production - it deletes all data!

// ✅ TODO Comments
// TODO: Implement caching mechanism
// TODO: Handle edge case for negative numbers

// ✅ Public API Documentation
/**
 * Calculates the total price including tax
 * @param netPrice - The price without tax
 * @param taxRate - Tax rate as decimal (e.g., 0.19 for 19%)
 * @returns Total price including tax
 */
function calculateGrossPrice(netPrice: number, taxRate: number): number {
    return netPrice * (1 + taxRate);
}
```

#### Schlechte Kommentare
```typescript
// ❌ Redundant
// Get the name
function getName(): string {
    return this.name;
}

// ❌ Misleading
// Check if user is admin (actually checks if user is active)
function isAdmin(user: User): boolean {
    return user.isActive;
}

// ❌ Commented-Out Code
function processData(data: any): void {
    // const oldWay = transform(data);
    // return oldWay;
    return newWay(data);
}

// ❌ Noise Comments
// The day of the month
let dayOfMonth: number;

// ❌ Closing Brace Comments
if (condition) {
    // ...
    // ...
} // end if

// ❌ Attribution Comments
// Added by John on 2024-01-15
function feature() { }
```

#### Besser: Self-Documenting Code
```typescript
// ❌ Braucht Kommentar
// Check if employee is eligible for full benefits
if ((employee.flags & HOURLY_FLAG) && (employee.age > 65)) {
    // ...
}

// ✅ Code erklärt sich selbst
if (employee.isEligibleForFullBenefits()) {
    // ...
}
```

### Code Smells

#### 1. Duplicated Code
```typescript
// ❌ Smell
function calculateNetPriceForProduct(product: Product): number {
    return product.price * (1 - product.discount);
}

function calculateNetPriceForService(service: Service): number {
    return service.price * (1 - service.discount);
}

// ✅ Refactored
interface Priceable {
    price: number;
    discount: number;
}

function calculateNetPrice(item: Priceable): number {
    return item.price * (1 - item.discount);
}
```

#### 2. Long Function
```typescript
// ❌ Smell: 50+ Zeilen
function processOrder(order: Order): void {
    // Viel zu lang...
}

// ✅ Refactored: Extrahiere Funktionen
function processOrder(order: Order): void {
    validateOrder(order);
    calculateTotals(order);
    applyDiscounts(order);
    saveOrder(order);
    notifyCustomer(order);
}
```

#### 3. Large Class
```typescript
// ❌ Smell: God Class
class User {
    // User properties
    // Authentication logic
    // Authorization logic
    // Email logic
    // Logging logic
    // Database logic
    // 500+ Zeilen
}

// ✅ Refactored: Separate Concerns
class User {
    // Nur User properties und Verhalten
}

class AuthenticationService { }
class AuthorizationService { }
class EmailService { }
class UserRepository { }
```

#### 4. Long Parameter List
```typescript
// ❌ Smell
function createReport(
    title: string,
    author: string,
    date: Date,
    format: string,
    includeCharts: boolean,
    includeData: boolean,
    orientation: string
): Report { }

// ✅ Refactored
interface ReportOptions {
    title: string;
    author: string;
    date: Date;
    format: string;
    includeCharts: boolean;
    includeData: boolean;
    orientation: string;
}

function createReport(options: ReportOptions): Report { }
```

#### 5. Feature Envy
```typescript
// ❌ Smell: Funktion interessiert sich mehr für andere Klasse
class Order {
    items: Item[];
}

class OrderPrinter {
    print(order: Order): void {
        let total = 0;
        for (const item of order.items) {
            total += item.price * item.quantity;
        }
        console.log(`Total: ${total}`);
    }
}

// ✅ Refactored: Verschiebe Logik
class Order {
    items: Item[];

    getTotal(): number {
        return this.items.reduce(
            (sum, item) => sum + item.price * item.quantity,
            0
        );
    }
}

class OrderPrinter {
    print(order: Order): void {
        console.log(`Total: ${order.getTotal()}`);
    }
}
```

#### 6. Magic Numbers
```typescript
// ❌ Smell
function calculateDiscount(price: number): number {
    if (price > 100) {
        return price * 0.1;
    }
    return 0;
}

// ✅ Refactored
const DISCOUNT_THRESHOLD = 100;
const DISCOUNT_RATE = 0.1;

function calculateDiscount(price: number): number {
    if (price > DISCOUNT_THRESHOLD) {
        return price * DISCOUNT_RATE;
    }
    return 0;
}
```

### SOLID-Prinzipien

#### S - Single Responsibility Principle
> Eine Klasse sollte nur einen Grund haben, sich zu ändern.

```typescript
// ❌ Verletzt SRP
class User {
    name: string;
    email: string;

    save(): void {
        // Database logic
    }

    sendEmail(): void {
        // Email logic
    }

    generateReport(): void {
        // Report logic
    }
}

// ✅ Folgt SRP
class User {
    name: string;
    email: string;
}

class UserRepository {
    save(user: User): void { }
}

class EmailService {
    sendEmail(user: User): void { }
}

class ReportGenerator {
    generateReport(user: User): void { }
}
```

#### O - Open/Closed Principle
> Offen für Erweiterung, geschlossen für Modifikation.

```typescript
// ❌ Verletzt OCP
class PaymentProcessor {
    process(type: string, amount: number): void {
        if (type === 'credit') {
            // Credit card logic
        } else if (type === 'paypal') {
            // PayPal logic
        } else if (type === 'bitcoin') {
            // Bitcoin logic
        }
    }
}

// ✅ Folgt OCP
interface PaymentMethod {
    process(amount: number): void;
}

class CreditCardPayment implements PaymentMethod {
    process(amount: number): void {
        // Credit card logic
    }
}

class PayPalPayment implements PaymentMethod {
    process(amount: number): void {
        // PayPal logic
    }
}

class PaymentProcessor {
    process(method: PaymentMethod, amount: number): void {
        method.process(amount);
    }
}
```

#### L - Liskov Substitution Principle
> Subtypen müssen durch ihre Basistypen ersetzbar sein.

```typescript
// ❌ Verletzt LSP
class Bird {
    fly(): void {
        console.log("Flying");
    }
}

class Penguin extends Bird {
    fly(): void {
        throw new Error("Penguins can't fly!");
    }
}

// ✅ Folgt LSP
interface Bird {
    move(): void;
}

class FlyingBird implements Bird {
    move(): void {
        this.fly();
    }

    private fly(): void {
        console.log("Flying");
    }
}

class Penguin implements Bird {
    move(): void {
        this.swim();
    }

    private swim(): void {
        console.log("Swimming");
    }
}
```

#### I - Interface Segregation Principle
> Clients sollten nicht von Interfaces abhängen, die sie nicht nutzen.

```typescript
// ❌ Verletzt ISP
interface Worker {
    work(): void;
    eat(): void;
    sleep(): void;
}

class Robot implements Worker {
    work(): void { }
    eat(): void { } // Robots don't eat!
    sleep(): void { } // Robots don't sleep!
}

// ✅ Folgt ISP
interface Workable {
    work(): void;
}

interface Eatable {
    eat(): void;
}

interface Sleepable {
    sleep(): void;
}

class Human implements Workable, Eatable, Sleepable {
    work(): void { }
    eat(): void { }
    sleep(): void { }
}

class Robot implements Workable {
    work(): void { }
}
```

#### D - Dependency Inversion Principle
> Abhängigkeiten auf Abstraktionen, nicht auf Konkretionen.

```typescript
// ❌ Verletzt DIP
class MySQLDatabase {
    save(data: any): void { }
}

class UserService {
    private db = new MySQLDatabase(); // Direkte Abhängigkeit

    saveUser(user: User): void {
        this.db.save(user);
    }
}

// ✅ Folgt DIP
interface Database {
    save(data: any): void;
}

class MySQLDatabase implements Database {
    save(data: any): void { }
}

class MongoDatabase implements Database {
    save(data: any): void { }
}

class UserService {
    constructor(private db: Database) { } // Abhängigkeit injiziert

    saveUser(user: User): void {
        this.db.save(user);
    }
}
```

### Boy Scout Rule

> "Leave the code cleaner than you found it."

```typescript
// Vorher
function calc(a, b) {
    return a*b*0.19;
}

// Nachher (bei Arbeit an dieser Datei)
function calculateTaxAmount(netPrice: number, quantity: number): number {
    const TAX_RATE = 0.19;
    return netPrice * quantity * TAX_RATE;
}
```

## 🔨 Übungen

### Übung 1: Namen verbessern
Refactore diesen Code mit besseren Namen:

```typescript
function f(a: number, b: number): number {
    let c = a * b;
    let d = c * 0.19;
    return c + d;
}

let x = f(100, 2);
```

### Übung 2: Funktion aufteilen
Teile diese lange Funktion auf:

```typescript
function processOrder(order: Order): void {
    // Validate
    if (!order.items || order.items.length === 0) {
        throw new Error("No items");
    }
    for (const item of order.items) {
        if (item.price < 0) {
            throw new Error("Invalid price");
        }
    }

    // Calculate
    let subtotal = 0;
    for (const item of order.items) {
        subtotal += item.price * item.quantity;
    }
    const tax = subtotal * 0.19;
    const total = subtotal + tax;

    // Save
    const db = new Database();
    db.connect();
    db.save(order);
    db.disconnect();

    // Email
    const email = new EmailService();
    email.send(order.customerEmail, `Total: ${total}`);
}
```

### Übung 3: Code Smells finden
Identifiziere und behebe Code Smells:

```typescript
class OrderManager {
    processOrder(o: any): void {
        // Validate
        if (!o.i || o.i.length === 0) throw new Error("No items");

        // Calculate
        let t = 0;
        for (let i = 0; i < o.i.length; i++) {
            t += o.i[i].p * o.i[i].q;
        }
        t = t * 1.19;

        // Save
        const db = new Database();
        db.connect();
        db.query("INSERT INTO orders VALUES ('" + o.id + "', " + t + ")");
        db.disconnect();

        // Email
        const e = new EmailService();
        e.send(o.ce, "Your order total is: " + t);
    }
}
```

### Übung 4: SOLID anwenden
Refactore diese Klasse nach SOLID-Prinzipien:

```typescript
class ReportGenerator {
    generatePDF(data: any): void {
        // PDF generation logic
        // Database access
        // Email sending
        // Logging
    }

    generateExcel(data: any): void {
        // Excel generation logic
        // Database access
        // Email sending
        // Logging
    }
}
```

## 📚 Ressourcen

- [Clean Code (Robert C. Martin)](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
- [Refactoring (Martin Fowler)](https://refactoring.com/)
- [Code Complete (Steve McConnell)](https://www.amazon.com/Code-Complete-Practical-Handbook-Construction/dp/0735619670)
- [Clean Code Cheat Sheet](https://www.planetgeek.ch/wp-content/uploads/2014/11/Clean-Code-V2.4.pdf)

## ✅ Checkpoint

Bevor Sie zur nächsten Session übergehen, stellen Sie sicher, dass Sie:
- [ ] Aussagekräftige Namen wählen können
- [ ] Funktionen klein und fokussiert halten können
- [ ] Code Smells erkennen können
- [ ] SOLID-Prinzipien verstehen und anwenden können
- [ ] Die Boy Scout Rule befolgen
- [ ] Wissen, wann Kommentare sinnvoll sind
