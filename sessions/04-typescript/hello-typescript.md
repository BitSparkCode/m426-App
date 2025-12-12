# Übung: Hello, TypeScript!

Diese Übung zeigt, wie man ein TypeScript-Projekt mit Kompilierung, Formatierung, Linting und Testing aufsetzt.

## 📋 Voraussetzungen

Stellen Sie sicher, dass Sie [Session 0: Setup](../00-setup/) abgeschlossen haben:

- Git installiert und konfiguriert
- Node.js >= 22 installiert
- TypeScript >= 5.7 installiert

Prüfen Sie die Versionen:

```bash
node --version    # v22.14.0 oder höher
tsc --version     # Version 5.7.3 oder höher
```

Falls TypeScript nicht installiert ist:

```bash
npm install --global typescript@~5.7.3
```

Das `~`-Zeichen vor der Versionsnummer bewirkt, dass auch eine neuere Patch-Version installiert werden kann.

## 🚀 Projekt erstellen

### 1. Verzeichnis erstellen

Öffnen Sie ein Terminal und navigieren Sie in das Verzeichnis für Ihre Übungen:

```bash
mkdir hello-typescript
cd hello-typescript
```

### 2. Node-Projekt initialisieren

```bash
npm init --yes
```

Hierdurch wird eine Datei `package.json` erstellt. Ersetzen Sie in dieser bei der Angabe `type` den Wert `commonjs` durch `module`:

```json
{
  ...
  "type": "module"
}
```

Dadurch wird das Modulsystem von ECMAScript und nicht dasjenige von Node.js verwendet.

### 3. Verzeichnisstruktur

Erstellen Sie zwei Verzeichnisse namens `src` und `dist` mit je einer leeren Datei namens `.keep`:

```bash
mkdir src dist
touch src/.keep dist/.keep
```

Dadurch können die (sonst leeren) Verzeichnisse mit Git verwaltet werden.

## 📦 Git-Repository

### Repository initialisieren

```bash
git init
```

### Erste Dateien hinzufügen

```bash
git add package.json src dist
git commit -m 'initial commit: project setup'
```

### .gitignore erstellen

Legen Sie eine Datei namens `.gitignore` mit folgendem Inhalt an:

```
dist/**/*.js
node_modules/
```

Fügen Sie die Datei zum Repository hinzu:

```bash
git add .gitignore
git commit -m 'ignore compiled JavaScript code'
```

## 📘 TypeScript konfigurieren

### tsconfig.json erstellen

Erstellen Sie eine Datei namens `tsconfig.json` mit folgendem Inhalt:

```json
{
  "compilerOptions": {
    "target": "ES2024",
    "outDir": "./dist",
    "rootDir": "./src",
    "module": "esnext",
    "moduleResolution": "node",
    "esModuleInterop": true
  }
}
```

**Erklärung:**
- `target`: Der resultierende Code verwendet ECMAScript 2024
- `outDir`: Kompilierter Code landet in `dist/`
- `rootDir`: Quellcode liegt in `src/`
- `module`: Neuestes ECMAScript-Modulsystem
- `moduleResolution` & `esModuleInterop`: Kompatibilität mit Node.js

### Ersten TypeScript-Code schreiben

Erstellen Sie eine Datei `src/index.ts`:

```typescript
let lang: string = "TypeScript";
let greeting: string = `Hello, ${lang}!`;
console.log(greeting);
```

Der TypeScript-Code reichert JavaScript um **Typannotationen** an (`: string`).

### Kompilieren

```bash
tsc
```

Dadurch sollte eine Datei `dist/index.js` erstellt worden sein:

```javascript
let lang = "TypeScript";
let greeting = `Hello, ${lang}!`;
console.log(greeting);
```

Die Typannotationen sind verschwunden.

### Ausführen

```bash
node dist/index.js
```

**Ausgabe:**
```
Hello, TypeScript!
```

### Build-Skript in package.json

Fügen Sie in `package.json` ein Build-Skript hinzu:

```json
{
  ...
  "scripts": {
    "build": "tsc"
  },
  ...
}
```

Jetzt können Sie kompilieren mit:

```bash
npm run build
```

## 🎨 Formatierung mit Prettier

### Installation

```bash
npm install --global prettier@^3.5.3
```

### Code formatieren

```bash
prettier -w .
```

Dadurch wird der Code einheitlich formatiert.

### Änderungen committen

```bash
git add src/index.ts tsconfig.json
git commit -m 'TypeScript config and demo code'
```

## 🔍 Linting mit ESLint

### Installation

```bash
npm install --save-dev eslint@^9.22.0
```

### Konfiguration

```bash
npm init @eslint/config@latest
```

Beantworten Sie die Fragen folgendermassen:
- ✅ Syntaxprüfung und Problemfindung
- ✅ JavaScript-Module (`import`/`export`)
- ✅ Kein Framework
- ✅ TypeScript verwenden
- ✅ Code läuft mit Node
- ✅ Abhängigkeiten installieren
- ✅ npm als Paketmanager

### ESLint ausführen

```bash
npx eslint src/index.ts
```

Korrigieren Sie die gemeldeten Probleme, sodass ESLint nichts mehr zu beanstanden hat.

### Änderungen committen

```bash
git add package.json package-lock.json eslint.config.mjs src/index.ts
git commit -m 'installed, configured, and applied ESLint'
```

## 🧪 Testing mit Jest

### Installation

```bash
npm install --save-dev jest@^29.7.0 ts-jest@^29.2.6 @types/jest@^29.5.14
```

### Jest konfigurieren

Erstellen Sie eine Datei `jest.config.js`:

```javascript
export const roots = ["src"];
export const transform = { "^.+\\.tsx?$": "ts-jest" };
```

### Testbare Funktion erstellen

Erstellen Sie `src/rounding.ts`:

```typescript
export function roundTo(x: number, granularity: number): number {
  const factor = 1.0 / granularity;
  return Math.round(x * factor) / factor;
}
```

Die Funktion rundet eine gegebene Zahl `x` auf eine gewünschte Genauigkeit.  
Beispiel: `roundTo(10/3, 0.05)` ergibt `3.35`.

### Test schreiben

Erstellen Sie `src/rounding.test.ts`:

```typescript
import { roundTo } from "./rounding";

test("check round to nickels", () => {
  expect(roundTo(10.0 / 3.0, 0.05)).toBe(3.35);
});
```

### Test ausführen

```bash
npx jest
```

### Test-Skript hinzufügen

In `package.json`:

```json
{
  ...
  "scripts": {
    "build": "tsc",
    "test": "npx jest"
  },
  ...
}
```

Jetzt können Sie Tests ausführen mit:

```bash
npm run test
```

### Weitere Tests schreiben

Schreiben Sie zwei weitere Testfälle:

```typescript
test("check round to cents", () => {
  expect(roundTo(10.0 / 3.0, 0.01)).toBe(3.33);
});

test("check round to dimes", () => {
  expect(roundTo(10.0 / 3.0, 0.1)).toBe(3.3);
});
```

Führen Sie die Tests aus und stellen Sie sicher, dass alle grün sind.

## 🐛 Debugger mit Source Maps

### Source Maps aktivieren

Fügen Sie in `tsconfig.json` hinzu:

```json
{
  "compilerOptions": {
    ...
    "sourceMap": true
  }
}
```

### Kompilieren

```bash
tsc
```

Jetzt werden auch `.js.map` Dateien generiert:

```bash
ls dist/*.map
# dist/index.js.map
# dist/rounding.js.map
# dist/rounding.test.js.map
```

### .gitignore erweitern

```
dist/**/*.js
dist/**/*.js.map
node_modules/
```

### Debugger verwenden

Fügen Sie in `src/index.ts` ein `debugger`-Statement hinzu:

```typescript
const lang: string = "TypeScript";
const greeting: string = `Hello, ${lang}!`;
debugger;
console.log(greeting);
```

Kompilieren und mit Debugger ausführen:

```bash
tsc
node inspect dist/index.js
```

Mit `c` wird die Ausführung bis zum Breakpoint fortgesetzt. Variablen inspizieren:

```
> exec('lang')
'TypeScript'
> exec('greeting')
'Hello, TypeScript!'
```

Entfernen Sie den Breakpoint wieder und committen Sie:

```bash
git add .gitignore tsconfig.json
git commit -m 'generate (and ignore) source maps'
```

## 💻 Visual Studio Code

Das Setup funktioniert unabhängig von einer IDE. Für mehr Komfort empfehlen wir [Visual Studio Code](https://code.visualstudio.com/).

### Empfohlene Extensions

- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [Jest](https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest)

Diese Extensions arbeiten mit den installierten Node-Packages zusammen.

## 🎯 Zusatzaufgabe: Pythagoräische Tripel

### Aufgabe 1: isTriplet-Funktion

Erstellen Sie `src/pythagoras.ts` mit einer Funktion `isTriplet`:

```typescript
export function isTriplet(a: number, b: number, c: number): boolean {
  return a * a + b * b === c * c;
}
```

Die Funktion soll `true` zurückgeben, wenn die Gleichung `a²+b²=c²` erfüllt ist.

### Aufgabe 2: Tests schreiben

Erstellen Sie `src/pythagoras.test.ts`:

```typescript
import { isTriplet } from "./pythagoras";

test("check valid triplet", () => {
  expect(isTriplet(3, 4, 5)).toBe(true);
});

test("check invalid triplet", () => {
  expect(isTriplet(1, 2, 3)).toBe(false);
});
```

Führen Sie die Tests aus:

```bash
npm run test
```

### Aufgabe 3: Triplets finden

Passen Sie `src/index.ts` an, um pythagoräische Triplets zu finden:

```typescript
import { isTriplet } from "./pythagoras";

console.log("Pythagoräische Triplets bis 20:");

for (let a = 1; a <= 20; a++) {
  for (let b = a; b <= 20; b++) {
    for (let c = b; c <= 20; c++) {
      if (isTriplet(a, b, c)) {
        console.log(`${a}² + ${b}² = ${c}²`);
      }
    }
  }
}
```

Kompilieren und ausführen:

```bash
npm run build
node dist/index.js
```

**Erwartete Ausgabe:**
```
Pythagoräische Triplets bis 20:
3² + 4² = 5²
5² + 12² = 13²
6² + 8² = 10²
8² + 15² = 17²
9² + 12² = 15²
12² + 16² = 20²
```

## ✅ Abschluss

Fügen Sie alle Dateien zum Repository hinzu:

```bash
git add .
git commit -m 'complete hello-typescript exercise'
```

Optional: Pushen Sie auf GitHub:

```bash
git remote add origin <your-repo-url>
git push -u origin main
```

## 📚 Zusammenfassung

Sie haben gelernt:
- ✅ TypeScript-Projekt aufsetzen
- ✅ Code kompilieren (`tsc`)
- ✅ Code formatieren (Prettier)
- ✅ Code linten (ESLint)
- ✅ Tests schreiben (Jest)
- ✅ Debuggen mit Source Maps
- ✅ Git-Workflow anwenden

---

**Zurück zu:** [Session 4: TypeScript Grundlagen](README.md)
