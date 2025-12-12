# Session 10: Design Patterns

## 🎯 Lernziele

Nach dieser Session können Sie:
- Erklären, was Design Patterns sind und warum sie nützlich sind
- Die wichtigsten Creational Patterns anwenden
- Structural Patterns in der Praxis einsetzen
- Behavioral Patterns verstehen und nutzen
- Wissen, wann welches Pattern angemessen ist

## 📖 Inhalt

### Was sind Design Patterns?

> "Each pattern describes a problem which occurs over and over again in our environment, and then describes the core of the solution to that problem, in such a way that you can use this solution a million times over, without ever doing it the same way twice."
> – Christopher Alexander

**Design Patterns sind:**
- Bewährte Lösungen für wiederkehrende Probleme
- Gemeinsame Sprache für Entwickler
- Best Practices aus jahrzehntelanger Erfahrung
- Keine fertigen Code-Snippets, sondern Konzepte

**Kategorien:**
1. **Creational Patterns**: Objekt-Erzeugung
2. **Structural Patterns**: Objekt-Komposition
3. **Behavioral Patterns**: Objekt-Interaktion

### Creational Patterns

#### 1. Singleton
**Problem:** Nur eine Instanz einer Klasse soll existieren.

**Lösung:**
```typescript
class Database {
    private static instance: Database;
    private connection: any;

    private constructor() {
        // Private constructor verhindert direkte Instanziierung
        this.connection = this.createConnection();
    }

    public static getInstance(): Database {
        if (!Database.instance) {
            Database.instance = new Database();
        }
        return Database.instance;
    }

    private createConnection(): any {
        console.log("Creating database connection");
        return { /* connection object */ };
    }

    public query(sql: string): any {
        console.log(`Executing: ${sql}`);
        return this.connection;
    }
}

// Verwendung
const db1 = Database.getInstance();
const db2 = Database.getInstance();
console.log(db1 === db2); // true - gleiche Instanz
```

**Wann verwenden:**
- Logger
- Configuration Manager
- Connection Pools
- Cache

**Vorsicht:**
- Kann Tests erschweren
- Globaler State
- Kann zu tight coupling führen

#### 2. Factory Method
**Problem:** Objekt-Erzeugung soll flexibel sein.

**Lösung:**
```typescript
// Product Interface
interface Button {
    render(): void;
    onClick(callback: () => void): void;
}

// Concrete Products
class WindowsButton implements Button {
    render(): void {
        console.log("Rendering Windows button");
    }

    onClick(callback: () => void): void {
        console.log("Windows button clicked");
        callback();
    }
}

class MacButton implements Button {
    render(): void {
        console.log("Rendering Mac button");
    }

    onClick(callback: () => void): void {
        console.log("Mac button clicked");
        callback();
    }
}

// Creator
abstract class Dialog {
    abstract createButton(): Button;

    render(): void {
        const button = this.createButton();
        button.render();
        button.onClick(() => console.log("Dialog closed"));
    }
}

// Concrete Creators
class WindowsDialog extends Dialog {
    createButton(): Button {
        return new WindowsButton();
    }
}

class MacDialog extends Dialog {
    createButton(): Button {
        return new MacButton();
    }
}

// Verwendung
function createDialog(os: string): Dialog {
    if (os === 'windows') {
        return new WindowsDialog();
    } else {
        return new MacDialog();
    }
}

const dialog = createDialog('mac');
dialog.render();
```

**Wann verwenden:**
- Framework-Code
- Plugin-Systeme
- Plattform-spezifische Implementierungen

#### 3. Builder
**Problem:** Komplexe Objekte mit vielen optionalen Parametern erstellen.

**Lösung:**
```typescript
class User {
    constructor(
        public name: string,
        public email: string,
        public age?: number,
        public address?: string,
        public phone?: string,
        public role?: string
    ) {}
}

class UserBuilder {
    private name: string = '';
    private email: string = '';
    private age?: number;
    private address?: string;
    private phone?: string;
    private role?: string;

    setName(name: string): UserBuilder {
        this.name = name;
        return this;
    }

    setEmail(email: string): UserBuilder {
        this.email = email;
        return this;
    }

    setAge(age: number): UserBuilder {
        this.age = age;
        return this;
    }

    setAddress(address: string): UserBuilder {
        this.address = address;
        return this;
    }

    setPhone(phone: string): UserBuilder {
        this.phone = phone;
        return this;
    }

    setRole(role: string): UserBuilder {
        this.role = role;
        return this;
    }

    build(): User {
        return new User(
            this.name,
            this.email,
            this.age,
            this.address,
            this.phone,
            this.role
        );
    }
}

// Verwendung
const user = new UserBuilder()
    .setName("Alice")
    .setEmail("alice@example.com")
    .setAge(25)
    .setRole("admin")
    .build();
```

**Wann verwenden:**
- Objekte mit vielen Parametern
- Schrittweise Konstruktion
- Verschiedene Repräsentationen desselben Objekts

### Structural Patterns

#### 1. Adapter
**Problem:** Inkompatible Interfaces zusammenarbeiten lassen.

**Lösung:**
```typescript
// Target Interface
interface MediaPlayer {
    play(filename: string): void;
}

// Adaptee (existierende Klasse)
class AdvancedMediaPlayer {
    playMp4(filename: string): void {
        console.log(`Playing MP4: ${filename}`);
    }

    playVlc(filename: string): void {
        console.log(`Playing VLC: ${filename}`);
    }
}

// Adapter
class MediaAdapter implements MediaPlayer {
    private advancedPlayer: AdvancedMediaPlayer;

    constructor(private audioType: string) {
        this.advancedPlayer = new AdvancedMediaPlayer();
    }

    play(filename: string): void {
        if (this.audioType === 'mp4') {
            this.advancedPlayer.playMp4(filename);
        } else if (this.audioType === 'vlc') {
            this.advancedPlayer.playVlc(filename);
        }
    }
}

// Client
class AudioPlayer implements MediaPlayer {
    play(filename: string): void {
        const extension = filename.split('.').pop();

        if (extension === 'mp3') {
            console.log(`Playing MP3: ${filename}`);
        } else if (extension === 'mp4' || extension === 'vlc') {
            const adapter = new MediaAdapter(extension);
            adapter.play(filename);
        } else {
            console.log(`Format not supported: ${extension}`);
        }
    }
}

// Verwendung
const player = new AudioPlayer();
player.play('song.mp3');
player.play('video.mp4');
player.play('movie.vlc');
```

**Wann verwenden:**
- Integration von Legacy-Code
- Verwendung von Third-Party Libraries
- Interface-Anpassung

#### 2. Decorator
**Problem:** Funktionalität dynamisch zu Objekten hinzufügen.

**Lösung:**
```typescript
// Component Interface
interface Coffee {
    cost(): number;
    description(): string;
}

// Concrete Component
class SimpleCoffee implements Coffee {
    cost(): number {
        return 5;
    }

    description(): string {
        return "Simple coffee";
    }
}

// Decorator Base
abstract class CoffeeDecorator implements Coffee {
    constructor(protected coffee: Coffee) {}

    abstract cost(): number;
    abstract description(): string;
}

// Concrete Decorators
class MilkDecorator extends CoffeeDecorator {
    cost(): number {
        return this.coffee.cost() + 2;
    }

    description(): string {
        return this.coffee.description() + ", milk";
    }
}

class SugarDecorator extends CoffeeDecorator {
    cost(): number {
        return this.coffee.cost() + 1;
    }

    description(): string {
        return this.coffee.description() + ", sugar";
    }
}

class WhippedCreamDecorator extends CoffeeDecorator {
    cost(): number {
        return this.coffee.cost() + 3;
    }

    description(): string {
        return this.coffee.description() + ", whipped cream";
    }
}

// Verwendung
let coffee: Coffee = new SimpleCoffee();
console.log(`${coffee.description()}: $${coffee.cost()}`);

coffee = new MilkDecorator(coffee);
console.log(`${coffee.description()}: $${coffee.cost()}`);

coffee = new SugarDecorator(coffee);
console.log(`${coffee.description()}: $${coffee.cost()}`);

coffee = new WhippedCreamDecorator(coffee);
console.log(`${coffee.description()}: $${coffee.cost()}`);
// Output: Simple coffee, milk, sugar, whipped cream: $11
```

**Wann verwenden:**
- Funktionalität zur Laufzeit hinzufügen
- Alternative zu Vererbung
- Kombination mehrerer Erweiterungen

#### 3. Facade
**Problem:** Vereinfachte Schnittstelle zu komplexem Subsystem.

**Lösung:**
```typescript
// Complex Subsystem
class CPU {
    freeze(): void {
        console.log("CPU: Freezing");
    }

    jump(position: number): void {
        console.log(`CPU: Jumping to ${position}`);
    }

    execute(): void {
        console.log("CPU: Executing");
    }
}

class Memory {
    load(position: number, data: string): void {
        console.log(`Memory: Loading ${data} at ${position}`);
    }
}

class HardDrive {
    read(sector: number, size: number): string {
        console.log(`HardDrive: Reading sector ${sector}, size ${size}`);
        return "boot data";
    }
}

// Facade
class ComputerFacade {
    private cpu: CPU;
    private memory: Memory;
    private hardDrive: HardDrive;

    constructor() {
        this.cpu = new CPU();
        this.memory = new Memory();
        this.hardDrive = new HardDrive();
    }

    start(): void {
        console.log("Computer: Starting...");
        this.cpu.freeze();
        const bootData = this.hardDrive.read(0, 1024);
        this.memory.load(0, bootData);
        this.cpu.jump(0);
        this.cpu.execute();
        console.log("Computer: Started!");
    }
}

// Verwendung
const computer = new ComputerFacade();
computer.start(); // Einfacher Aufruf statt komplexer Subsystem-Interaktion
```

**Wann verwenden:**
- Vereinfachung komplexer APIs
- Entkopplung von Subsystemen
- Layered Architecture

### Behavioral Patterns

#### 1. Observer
**Problem:** Objekte sollen über Änderungen benachrichtigt werden.

**Lösung:**
```typescript
// Subject Interface
interface Subject {
    attach(observer: Observer): void;
    detach(observer: Observer): void;
    notify(): void;
}

// Observer Interface
interface Observer {
    update(subject: Subject): void;
}

// Concrete Subject
class NewsAgency implements Subject {
    private observers: Observer[] = [];
    private news: string = '';

    attach(observer: Observer): void {
        this.observers.push(observer);
    }

    detach(observer: Observer): void {
        const index = this.observers.indexOf(observer);
        if (index > -1) {
            this.observers.splice(index, 1);
        }
    }

    notify(): void {
        for (const observer of this.observers) {
            observer.update(this);
        }
    }

    setNews(news: string): void {
        this.news = news;
        this.notify();
    }

    getNews(): string {
        return this.news;
    }
}

// Concrete Observers
class NewsChannel implements Observer {
    constructor(private name: string) {}

    update(subject: Subject): void {
        if (subject instanceof NewsAgency) {
            console.log(`${this.name} received news: ${subject.getNews()}`);
        }
    }
}

// Verwendung
const agency = new NewsAgency();

const channel1 = new NewsChannel("Channel 1");
const channel2 = new NewsChannel("Channel 2");

agency.attach(channel1);
agency.attach(channel2);

agency.setNews("Breaking: Design Patterns are awesome!");
// Output:
// Channel 1 received news: Breaking: Design Patterns are awesome!
// Channel 2 received news: Breaking: Design Patterns are awesome!

agency.detach(channel1);
agency.setNews("Update: TypeScript is great!");
// Output:
// Channel 2 received news: Update: TypeScript is great!
```

**Wann verwenden:**
- Event-Handling
- Model-View Synchronisation
- Publish-Subscribe Systeme

#### 2. Strategy
**Problem:** Algorithmen austauschbar machen.

**Lösung:**
```typescript
// Strategy Interface
interface PaymentStrategy {
    pay(amount: number): void;
}

// Concrete Strategies
class CreditCardPayment implements PaymentStrategy {
    constructor(
        private cardNumber: string,
        private cvv: string
    ) {}

    pay(amount: number): void {
        console.log(`Paid $${amount} with credit card ${this.cardNumber}`);
    }
}

class PayPalPayment implements PaymentStrategy {
    constructor(private email: string) {}

    pay(amount: number): void {
        console.log(`Paid $${amount} via PayPal (${this.email})`);
    }
}

class BitcoinPayment implements PaymentStrategy {
    constructor(private walletAddress: string) {}

    pay(amount: number): void {
        console.log(`Paid $${amount} with Bitcoin to ${this.walletAddress}`);
    }
}

// Context
class ShoppingCart {
    private items: { name: string; price: number }[] = [];

    addItem(name: string, price: number): void {
        this.items.push({ name, price });
    }

    getTotal(): number {
        return this.items.reduce((sum, item) => sum + item.price, 0);
    }

    checkout(paymentStrategy: PaymentStrategy): void {
        const total = this.getTotal();
        paymentStrategy.pay(total);
    }
}

// Verwendung
const cart = new ShoppingCart();
cart.addItem("Book", 20);
cart.addItem("Pen", 5);

// Verschiedene Zahlungsmethoden
cart.checkout(new CreditCardPayment("1234-5678", "123"));
cart.checkout(new PayPalPayment("user@example.com"));
cart.checkout(new BitcoinPayment("1A2B3C4D"));
```

**Wann verwenden:**
- Verschiedene Varianten eines Algorithmus
- Vermeidung von Conditionals
- Runtime-Auswahl von Verhalten

#### 3. Command
**Problem:** Requests als Objekte kapseln.

**Lösung:**
```typescript
// Command Interface
interface Command {
    execute(): void;
    undo(): void;
}

// Receiver
class Light {
    on(): void {
        console.log("Light is ON");
    }

    off(): void {
        console.log("Light is OFF");
    }
}

// Concrete Commands
class LightOnCommand implements Command {
    constructor(private light: Light) {}

    execute(): void {
        this.light.on();
    }

    undo(): void {
        this.light.off();
    }
}

class LightOffCommand implements Command {
    constructor(private light: Light) {}

    execute(): void {
        this.light.off();
    }

    undo(): void {
        this.light.on();
    }
}

// Invoker
class RemoteControl {
    private history: Command[] = [];

    executeCommand(command: Command): void {
        command.execute();
        this.history.push(command);
    }

    undo(): void {
        const command = this.history.pop();
        if (command) {
            command.undo();
        }
    }
}

// Verwendung
const light = new Light();
const lightOn = new LightOnCommand(light);
const lightOff = new LightOffCommand(light);

const remote = new RemoteControl();
remote.executeCommand(lightOn);  // Light is ON
remote.executeCommand(lightOff); // Light is OFF
remote.undo();                   // Light is ON
```

**Wann verwenden:**
- Undo/Redo Funktionalität
- Queuing von Operationen
- Logging von Requests
- Transaktionen

#### 4. Template Method
**Problem:** Algorithmus-Skelett definieren, Details in Subklassen.

**Lösung:**
```typescript
abstract class DataProcessor {
    // Template Method
    process(): void {
        this.readData();
        this.processData();
        this.saveData();
    }

    abstract readData(): void;
    abstract processData(): void;
    abstract saveData(): void;
}

class CSVProcessor extends DataProcessor {
    readData(): void {
        console.log("Reading data from CSV file");
    }

    processData(): void {
        console.log("Processing CSV data");
    }

    saveData(): void {
        console.log("Saving processed CSV data");
    }
}

class JSONProcessor extends DataProcessor {
    readData(): void {
        console.log("Reading data from JSON file");
    }

    processData(): void {
        console.log("Processing JSON data");
    }

    saveData(): void {
        console.log("Saving processed JSON data");
    }
}

// Verwendung
const csvProcessor = new CSVProcessor();
csvProcessor.process();

const jsonProcessor = new JSONProcessor();
jsonProcessor.process();
```

**Wann verwenden:**
- Gemeinsamer Algorithmus mit variablen Schritten
- Code-Duplikation vermeiden
- Framework-Design

### Anti-Patterns

**Häufige Fehler:**

#### 1. Pattern Overuse
```typescript
// ❌ Zu viel Pattern
class SingletonFactoryBuilderAdapter {
    // Unnötig komplex
}

// ✅ Keep it simple
class UserService {
    // Einfach und direkt
}
```

#### 2. Golden Hammer
```typescript
// ❌ Alles mit Singleton lösen
class Logger extends Singleton { }
class Config extends Singleton { }
class Cache extends Singleton { }
// Zu viele Singletons!

// ✅ Dependency Injection
class Service {
    constructor(
        private logger: Logger,
        private config: Config
    ) {}
}
```

## 🔨 Übungen

### Übung 1: Singleton Logger
Implementiere einen Logger als Singleton:

```typescript
class Logger {
    // Implementiere Singleton Pattern
    // Methoden: info(), warn(), error()
}

// Test
const logger1 = Logger.getInstance();
const logger2 = Logger.getInstance();
console.log(logger1 === logger2); // true
```

### Übung 2: Strategy Pattern für Sortierung
Implementiere verschiedene Sortier-Strategien:

```typescript
interface SortStrategy {
    sort(data: number[]): number[];
}

class BubbleSort implements SortStrategy {
    // Implementiere Bubble Sort
}

class QuickSort implements SortStrategy {
    // Implementiere Quick Sort
}

class Sorter {
    constructor(private strategy: SortStrategy) {}

    sort(data: number[]): number[] {
        return this.strategy.sort(data);
    }
}
```

### Übung 3: Observer Pattern für Chat
Implementiere ein Chat-System mit Observer Pattern:

```typescript
// ChatRoom (Subject) benachrichtigt User (Observers)
// Wenn eine Nachricht gesendet wird, erhalten alle User sie
```

### Übung 4: Decorator für Text-Formatierung
Implementiere Decorators für Text:

```typescript
interface Text {
    getContent(): string;
}

class PlainText implements Text {
    constructor(private content: string) {}
    getContent(): string {
        return this.content;
    }
}

// Implementiere Decorators:
// - BoldDecorator: **text**
// - ItalicDecorator: *text*
// - UnderlineDecorator: _text_
```

## 📚 Ressourcen

- [Design Patterns: Elements of Reusable Object-Oriented Software (Gang of Four)](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612)
- [Head First Design Patterns](https://www.amazon.com/Head-First-Design-Patterns-Brain-Friendly/dp/0596007124)
- [Refactoring Guru - Design Patterns](https://refactoring.guru/design-patterns)
- [Patterns.dev](https://www.patterns.dev/)

## ✅ Checkpoint

Bevor Sie das Lernmaterial abschliessen, stellen Sie sicher, dass Sie:
- [ ] Verstehen, was Design Patterns sind und warum sie nützlich sind
- [ ] Mindestens 3 Creational Patterns kennen und anwenden können
- [ ] Mindestens 3 Structural Patterns verstehen
- [ ] Mindestens 3 Behavioral Patterns implementieren können
- [ ] Wissen, wann Patterns angemessen sind und wann nicht
- [ ] Mindestens 2 Pattern-Übungen durchgeführt haben

---

## 🎓 Abschluss

Herzlichen Glückwunsch! Sie haben alle 10 Sessions durchgearbeitet und ein solides Fundament in agiler Softwareentwicklung aufgebaut.

**Was Sie gelernt haben:**
- Agile Prinzipien und kritisches Denken
- Git für Versionskontrolle
- TypeScript für typsichere Entwicklung
- Unit Testing und TDD
- Pair Programming
- Clean Code Prinzipien
- Refactoring-Techniken
- Design Patterns

**Nächste Schritte:**
- Wenden Sie das Gelernte in echten Projekten an
- Vertiefen Sie Themen, die Sie besonders interessieren
- Teilen Sie Ihr Wissen mit anderen
- Bleiben Sie neugierig und lernen Sie weiter

**Remember:**
> "The only way to go fast is to go well." – Robert C. Martin

Viel Erfolg auf Ihrer weiteren Reise als Software Craftsperson! 🚀
