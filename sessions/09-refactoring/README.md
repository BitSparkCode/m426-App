# Session 9: Refactoring

## 🎯 Lernziele

Nach dieser Session können Sie:
- Refactoring definieren und von anderen Änderungen abgrenzen
- Häufige Refactoring-Techniken anwenden
- Sicher refactoren mit Tests
- Code Smells erkennen und beheben
- Wissen, wann Refactoring sinnvoll ist

## 📖 Inhalt

### Was ist Refactoring?

> "Refactoring is a disciplined technique for restructuring an existing body of code, altering its internal structure without changing its external behavior."
> – Martin Fowler

**Refactoring bedeutet:**
- Code-Struktur verbessern
- Verhalten bleibt gleich
- Kleine, sichere Schritte
- Tests bleiben grün

**Refactoring ist NICHT:**
- Bugs fixen
- Features hinzufügen
- Performance-Optimierung (primär)
- Code neu schreiben

### Warum Refactoring?

**Vorteile:**
- Verbessert Lesbarkeit
- Reduziert Komplexität
- Erleichtert Wartung
- Macht Features einfacher hinzuzufügen
- Reduziert technische Schulden
- Verbessert Design

**Wann refactoren?**
- **Rule of Three**: Beim dritten Mal Duplikation
- **Boy Scout Rule**: Bei jeder Code-Berührung
- **Vor neuem Feature**: Design vorbereiten
- **Beim Code Review**: Verbesserungen identifizieren
- **Dedicated Refactoring**: Geplante Aufräum-Sessions

### Sicheres Refactoring

#### 1. Tests sind essentiell
```typescript
// ❌ Ohne Tests
function refactorWithoutTests() {
    // Änderungen machen
    // Hoffen, dass nichts kaputt geht
}

// ✅ Mit Tests
describe('calculateTotal', () => {
    it('should calculate total correctly', () => {
        expect(calculateTotal([1, 2, 3])).toBe(6);
    });
});

// Jetzt sicher refactoren
function calculateTotal(numbers: number[]): number {
    return numbers.reduce((sum, n) => sum + n, 0);
}
```

#### 2. Kleine Schritte
```typescript
// ❌ Zu grosse Änderung
function bigBangRefactor() {
    // Alles auf einmal ändern
    // 500 Zeilen umgeschrieben
    // Tests laufen nicht mehr
}

// ✅ Kleine Schritte
// Schritt 1: Extrahiere Funktion
// Tests laufen ✅
// Schritt 2: Benenne um
// Tests laufen ✅
// Schritt 3: Verschiebe Logik
// Tests laufen ✅
```

#### 3. Tests grün halten
```
Refactoring-Zyklus:
1. Tests sind grün ✅
2. Kleine Änderung machen
3. Tests laufen lassen
4. Grün? → Weiter
   Rot? → Rückgängig machen
```

### Refactoring-Katalog

#### 1. Extract Function
**Problem:** Code-Fragment, das zusammengehört

```typescript
// Vorher
function printOwing(invoice: Invoice): void {
    let outstanding = 0;

    console.log("***********************");
    console.log("**** Customer Owes ****");
    console.log("***********************");

    // Calculate outstanding
    for (const order of invoice.orders) {
        outstanding += order.amount;
    }

    console.log(`Name: ${invoice.customer}`);
    console.log(`Amount: ${outstanding}`);
}

// Nachher
function printOwing(invoice: Invoice): void {
    printBanner();
    const outstanding = calculateOutstanding(invoice);
    printDetails(invoice, outstanding);
}

function printBanner(): void {
    console.log("***********************");
    console.log("**** Customer Owes ****");
    console.log("***********************");
}

function calculateOutstanding(invoice: Invoice): number {
    return invoice.orders.reduce((sum, order) => sum + order.amount, 0);
}

function printDetails(invoice: Invoice, outstanding: number): void {
    console.log(`Name: ${invoice.customer}`);
    console.log(`Amount: ${outstanding}`);
}
```

#### 2. Inline Function
**Problem:** Funktion ist nicht komplexer als ihr Body

```typescript
// Vorher
function getRating(driver: Driver): number {
    return moreThanFiveLateDeliveries(driver) ? 2 : 1;
}

function moreThanFiveLateDeliveries(driver: Driver): boolean {
    return driver.numberOfLateDeliveries > 5;
}

// Nachher
function getRating(driver: Driver): number {
    return driver.numberOfLateDeliveries > 5 ? 2 : 1;
}
```

#### 3. Extract Variable
**Problem:** Komplexer Ausdruck

```typescript
// Vorher
function price(order: Order): number {
    return order.quantity * order.itemPrice -
        Math.max(0, order.quantity - 500) * order.itemPrice * 0.05 +
        Math.min(order.quantity * order.itemPrice * 0.1, 100);
}

// Nachher
function price(order: Order): number {
    const basePrice = order.quantity * order.itemPrice;
    const quantityDiscount = Math.max(0, order.quantity - 500) * order.itemPrice * 0.05;
    const shipping = Math.min(basePrice * 0.1, 100);
    return basePrice - quantityDiscount + shipping;
}
```

#### 4. Inline Variable
**Problem:** Variable ist nicht aussagekräftiger als Ausdruck

```typescript
// Vorher
function isExpensive(order: Order): boolean {
    const basePrice = order.basePrice;
    return basePrice > 1000;
}

// Nachher
function isExpensive(order: Order): boolean {
    return order.basePrice > 1000;
}
```

#### 5. Rename Variable/Function
**Problem:** Name ist nicht aussagekräftig

```typescript
// Vorher
function calc(a: number, b: number): number {
    return a * b * 0.19;
}

// Nachher
function calculateTaxAmount(netPrice: number, quantity: number): number {
    const TAX_RATE = 0.19;
    return netPrice * quantity * TAX_RATE;
}
```

#### 6. Introduce Parameter Object
**Problem:** Mehrere Parameter gehören zusammen

```typescript
// Vorher
function createUser(
    name: string,
    email: string,
    age: number,
    address: string
): User {
    // ...
}

// Nachher
interface UserData {
    name: string;
    email: string;
    age: number;
    address: string;
}

function createUser(userData: UserData): User {
    // ...
}
```

#### 7. Replace Conditional with Polymorphism
**Problem:** Conditional basierend auf Typ

```typescript
// Vorher
class Bird {
    constructor(public type: string) {}

    getSpeed(): number {
        switch (this.type) {
            case 'European':
                return 35;
            case 'African':
                return 40;
            case 'Norwegian':
                return 24;
            default:
                throw new Error('Unknown bird');
        }
    }
}

// Nachher
abstract class Bird {
    abstract getSpeed(): number;
}

class EuropeanBird extends Bird {
    getSpeed(): number {
        return 35;
    }
}

class AfricanBird extends Bird {
    getSpeed(): number {
        return 40;
    }
}

class NorwegianBird extends Bird {
    getSpeed(): number {
        return 24;
    }
}
```

#### 8. Replace Magic Number with Named Constant
**Problem:** Zahlen ohne Bedeutung

```typescript
// Vorher
function calculateDiscount(price: number): number {
    if (price > 100) {
        return price * 0.1;
    }
    return 0;
}

// Nachher
const DISCOUNT_THRESHOLD = 100;
const DISCOUNT_RATE = 0.1;

function calculateDiscount(price: number): number {
    if (price > DISCOUNT_THRESHOLD) {
        return price * DISCOUNT_RATE;
    }
    return 0;
}
```

#### 9. Split Loop
**Problem:** Loop macht mehrere Dinge

```typescript
// Vorher
function processUsers(users: User[]): void {
    let totalAge = 0;
    let totalSalary = 0;

    for (const user of users) {
        totalAge += user.age;
        totalSalary += user.salary;
    }

    console.log(`Average age: ${totalAge / users.length}`);
    console.log(`Average salary: ${totalSalary / users.length}`);
}

// Nachher
function processUsers(users: User[]): void {
    const averageAge = calculateAverageAge(users);
    const averageSalary = calculateAverageSalary(users);

    console.log(`Average age: ${averageAge}`);
    console.log(`Average salary: ${averageSalary}`);
}

function calculateAverageAge(users: User[]): number {
    const totalAge = users.reduce((sum, user) => sum + user.age, 0);
    return totalAge / users.length;
}

function calculateAverageSalary(users: User[]): number {
    const totalSalary = users.reduce((sum, user) => sum + user.salary, 0);
    return totalSalary / users.length;
}
```

#### 10. Replace Nested Conditional with Guard Clauses
**Problem:** Verschachtelte Conditionals

```typescript
// Vorher
function getPayAmount(employee: Employee): number {
    let result: number;
    if (employee.isSeparated) {
        result = 0;
    } else {
        if (employee.isRetired) {
            result = 0;
        } else {
            result = employee.salary;
        }
    }
    return result;
}

// Nachher
function getPayAmount(employee: Employee): number {
    if (employee.isSeparated) return 0;
    if (employee.isRetired) return 0;
    return employee.salary;
}
```

### Refactoring-Workflow

#### Beispiel: Komplexe Funktion refactoren

**Ausgangscode:**
```typescript
function calculateOrderTotal(order: any): number {
    let total = 0;
    for (let i = 0; i < order.items.length; i++) {
        const item = order.items[i];
        let price = item.price;
        if (item.quantity > 10) {
            price = price * 0.9;
        }
        total += price * item.quantity;
    }
    if (order.customer.isPremium) {
        total = total * 0.95;
    }
    total = total * 1.19;
    return total;
}
```

**Schritt 1: Tests schreiben**
```typescript
describe('calculateOrderTotal', () => {
    it('should calculate total for single item', () => {
        const order = {
            items: [{ price: 10, quantity: 1 }],
            customer: { isPremium: false }
        };
        expect(calculateOrderTotal(order)).toBe(11.9); // 10 * 1.19
    });

    it('should apply bulk discount', () => {
        const order = {
            items: [{ price: 10, quantity: 11 }],
            customer: { isPremium: false }
        };
        expect(calculateOrderTotal(order)).toBe(117.81); // 10 * 0.9 * 11 * 1.19
    });

    it('should apply premium discount', () => {
        const order = {
            items: [{ price: 10, quantity: 1 }],
            customer: { isPremium: true }
        };
        expect(calculateOrderTotal(order)).toBeCloseTo(11.305); // 10 * 0.95 * 1.19
    });
});
```

**Schritt 2: Extract Variable für Magic Numbers**
```typescript
function calculateOrderTotal(order: any): number {
    const BULK_DISCOUNT_THRESHOLD = 10;
    const BULK_DISCOUNT_RATE = 0.9;
    const PREMIUM_DISCOUNT_RATE = 0.95;
    const TAX_RATE = 1.19;

    let total = 0;
    for (let i = 0; i < order.items.length; i++) {
        const item = order.items[i];
        let price = item.price;
        if (item.quantity > BULK_DISCOUNT_THRESHOLD) {
            price = price * BULK_DISCOUNT_RATE;
        }
        total += price * item.quantity;
    }
    if (order.customer.isPremium) {
        total = total * PREMIUM_DISCOUNT_RATE;
    }
    total = total * TAX_RATE;
    return total;
}
// Tests laufen ✅
```

**Schritt 3: Extract Function für Item-Preis**
```typescript
function calculateItemPrice(item: any): number {
    const BULK_DISCOUNT_THRESHOLD = 10;
    const BULK_DISCOUNT_RATE = 0.9;

    let price = item.price;
    if (item.quantity > BULK_DISCOUNT_THRESHOLD) {
        price = price * BULK_DISCOUNT_RATE;
    }
    return price * item.quantity;
}

function calculateOrderTotal(order: any): number {
    const PREMIUM_DISCOUNT_RATE = 0.95;
    const TAX_RATE = 1.19;

    let total = 0;
    for (let i = 0; i < order.items.length; i++) {
        total += calculateItemPrice(order.items[i]);
    }
    if (order.customer.isPremium) {
        total = total * PREMIUM_DISCOUNT_RATE;
    }
    total = total * TAX_RATE;
    return total;
}
// Tests laufen ✅
```

**Schritt 4: Moderne Loop-Syntax**
```typescript
function calculateOrderTotal(order: any): number {
    const PREMIUM_DISCOUNT_RATE = 0.95;
    const TAX_RATE = 1.19;

    let total = order.items.reduce(
        (sum: number, item: any) => sum + calculateItemPrice(item),
        0
    );

    if (order.customer.isPremium) {
        total = total * PREMIUM_DISCOUNT_RATE;
    }
    total = total * TAX_RATE;
    return total;
}
// Tests laufen ✅
```

**Schritt 5: Extract Functions für Discounts**
```typescript
function applyPremiumDiscount(total: number, isPremium: boolean): number {
    const PREMIUM_DISCOUNT_RATE = 0.95;
    return isPremium ? total * PREMIUM_DISCOUNT_RATE : total;
}

function applyTax(total: number): number {
    const TAX_RATE = 1.19;
    return total * TAX_RATE;
}

function calculateOrderTotal(order: any): number {
    const subtotal = order.items.reduce(
        (sum: number, item: any) => sum + calculateItemPrice(item),
        0
    );

    const withDiscount = applyPremiumDiscount(subtotal, order.customer.isPremium);
    return applyTax(withDiscount);
}
// Tests laufen ✅
```

**Schritt 6: Typen hinzufügen**
```typescript
interface OrderItem {
    price: number;
    quantity: number;
}

interface Customer {
    isPremium: boolean;
}

interface Order {
    items: OrderItem[];
    customer: Customer;
}

function calculateItemPrice(item: OrderItem): number {
    const BULK_DISCOUNT_THRESHOLD = 10;
    const BULK_DISCOUNT_RATE = 0.9;

    const price = item.quantity > BULK_DISCOUNT_THRESHOLD
        ? item.price * BULK_DISCOUNT_RATE
        : item.price;

    return price * item.quantity;
}

function applyPremiumDiscount(total: number, isPremium: boolean): number {
    const PREMIUM_DISCOUNT_RATE = 0.95;
    return isPremium ? total * PREMIUM_DISCOUNT_RATE : total;
}

function applyTax(total: number): number {
    const TAX_RATE = 1.19;
    return total * TAX_RATE;
}

function calculateOrderTotal(order: Order): number {
    const subtotal = order.items.reduce(
        (sum, item) => sum + calculateItemPrice(item),
        0
    );

    const withDiscount = applyPremiumDiscount(subtotal, order.customer.isPremium);
    return applyTax(withDiscount);
}
// Tests laufen ✅
```

### Refactoring-Patterns

#### 1. Strangler Fig Pattern
Alten Code schrittweise ersetzen:

```typescript
// Alt (Legacy)
function oldCalculation(data: any): number {
    // Komplexe, alte Logik
}

// Neu
function newCalculation(data: Data): number {
    // Saubere, neue Logik
}

// Übergang
function calculation(data: any): number {
    if (useNewImplementation()) {
        return newCalculation(data);
    }
    return oldCalculation(data);
}
```

#### 2. Branch by Abstraction
Grosse Änderungen hinter Abstraktion:

```typescript
// Abstraktion
interface DataStore {
    save(data: any): void;
    load(id: string): any;
}

// Alt
class OldDatabase implements DataStore {
    save(data: any): void { /* old way */ }
    load(id: string): any { /* old way */ }
}

// Neu
class NewDatabase implements DataStore {
    save(data: any): void { /* new way */ }
    load(id: string): any { /* new way */ }
}

// Verwendung
class Service {
    constructor(private store: DataStore) {}
    // Kann zwischen Alt und Neu wechseln
}
```

### Wann NICHT refactoren?

1. **Deadline steht bevor**: Refactoring später einplanen
2. **Code wird bald gelöscht**: Keine Zeit investieren
3. **Komplett neu schreiben ist besser**: Manchmal ist Rewrite sinnvoller
4. **Keine Tests vorhanden**: Erst Tests schreiben
5. **Nicht verstanden**: Erst verstehen, dann refactoren

## 🔨 Übungen

### Übung 1: Extract Function
Refactore diese Funktion:

```typescript
function printInvoice(invoice: any): void {
    console.log(`Invoice for ${invoice.customer}`);
    console.log(`Date: ${invoice.date}`);

    let total = 0;
    for (const item of invoice.items) {
        console.log(`${item.name}: ${item.price}`);
        total += item.price;
    }

    console.log(`Total: ${total}`);
    console.log(`Tax: ${total * 0.19}`);
    console.log(`Grand Total: ${total * 1.19}`);
}
```

### Übung 2: Replace Conditional with Polymorphism
Refactore diese Klasse:

```typescript
class Shape {
    constructor(public type: string, public width: number, public height: number) {}

    area(): number {
        if (this.type === 'rectangle') {
            return this.width * this.height;
        } else if (this.type === 'circle') {
            return Math.PI * this.width * this.width;
        } else if (this.type === 'triangle') {
            return 0.5 * this.width * this.height;
        }
        return 0;
    }
}
```

### Übung 3: Komplettes Refactoring
Refactore diesen Code komplett:

```typescript
function process(data: any): any {
    let r = [];
    for (let i = 0; i < data.length; i++) {
        if (data[i].a > 18 && data[i].s === 'active') {
            let x = data[i].p * 0.9;
            if (data[i].m) {
                x = x * 0.95;
            }
            r.push({ n: data[i].n, t: x });
        }
    }
    return r;
}
```

## 📚 Ressourcen

- [Refactoring (Martin Fowler)](https://refactoring.com/)
- [Refactoring Catalog](https://refactoring.guru/refactoring/catalog)
- [Working Effectively with Legacy Code (Michael Feathers)](https://www.amazon.com/Working-Effectively-Legacy-Michael-Feathers/dp/0131177052)
- [Refactoring to Patterns (Joshua Kerievsky)](https://www.amazon.com/Refactoring-Patterns-Joshua-Kerievsky/dp/0321213351)

## ✅ Checkpoint

Bevor Sie zur nächsten Session übergehen, stellen Sie sicher, dass Sie:
- [ ] Refactoring von anderen Code-Änderungen unterscheiden können
- [ ] Häufige Refactoring-Techniken anwenden können
- [ ] Mit Tests sicher refactoren können
- [ ] Wissen, wann Refactoring sinnvoll ist
- [ ] Mindestens eine grössere Refactoring-Übung durchgeführt haben
