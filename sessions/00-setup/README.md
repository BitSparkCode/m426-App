# Session 0: Setup & Vorbereitung

## 🎯 Lernziele

Nach dieser Session haben Sie:
- Git installiert und konfiguriert
- Node.js und npm installiert
- TypeScript global installiert
- Ihre Entwicklungsumgebung eingerichtet

## 📋 Voraussetzungen

Bevor Sie mit dem Modul beginnen, müssen Sie folgende Tools installieren und konfigurieren.

## 🔧 Git

Falls Sie es noch nicht gemacht haben: installieren Sie Git von [git-scm.com](https://git-scm.com/downloads) für Ihr Betriebssystem.

### Installation prüfen

Öffnen Sie ein Terminal (Git Bash unter Windows) und führen Sie folgenden Befehl aus:

```bash
git --version
```

Dieser sollte `git version 2.48.1` oder eine ähnliche Nummer (`2.x.y`) ausgeben.

### Konfiguration

Konfigurieren Sie Git mit Ihrem Namen und Ihrer E-Mail-Adresse:

```bash
git config --global user.email "vorname.nachname@example.com"
git config --global user.name "Vorname Nachname"
```

**Wichtig:** Verwenden Sie Ihre echte E-Mail-Adresse und Ihren echten Namen.

### Konfiguration prüfen

```bash
git config --global --list
```

## 📦 Node.js und npm

Installieren Sie eine aktuelle LTS-Version von [Node.js](https://nodejs.org/en/) mit den vorgeschlagenen Standardeinstellungen.

### Installation prüfen

Führen Sie folgende Befehle aus:

```bash
node --version
```

Dieser sollte `v22.13.1` oder eine höhere Nummer ausgeben.

```bash
npm --version
```

Dieser sollte `10.9.2` oder eine höhere Nummer ausgeben.

## 📘 TypeScript

Installieren Sie die aktuelle Version von TypeScript **global**:

```bash
npm install --global typescript
```

### Installation prüfen

```bash
tsc --version
```

Dieser sollte `Version 5.7.3` oder eine höhere Nummer ausgeben.

## 💻 Code-Editor

Wir empfehlen [Visual Studio Code](https://code.visualstudio.com/) als Code-Editor.

### Empfohlene VS Code Extensions

- **Prettier** - Code-Formatierung
- **ESLint** - Code-Qualität
- **GitLens** - Git-Integration
- **Jest** - Testing-Support

## ✅ Checkliste

Stellen Sie sicher, dass alles funktioniert:

- [ ] Git ist installiert (`git --version`)
- [ ] Git ist konfiguriert (Name und E-Mail)
- [ ] Node.js ist installiert (`node --version`)
- [ ] npm ist installiert (`npm --version`)
- [ ] TypeScript ist installiert (`tsc --version`)
- [ ] Code-Editor ist installiert (z.B. VS Code)

## 🚀 Nächste Schritte

Wenn alle Tools installiert sind, können Sie mit [Session 1: Einstieg in die agile Softwareentwicklung](../01-einstieg/) beginnen!

## 💡 Troubleshooting

### Git Bash unter Windows

Unter Windows empfehlen wir die Verwendung der Git Bash statt der Windows-Kommandozeile oder PowerShell.

### npm-Berechtigungen unter macOS/Linux

Falls Sie Berechtigungsprobleme bei der globalen Installation von npm-Paketen haben, konsultieren Sie die [offizielle npm-Dokumentation](https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally).

### TypeScript-Version

Stellen Sie sicher, dass Sie mindestens TypeScript 5.7 installiert haben, da wir moderne Features verwenden.

---

**Sie sind bereit! Viel Erfolg im Modul! 🎉**
