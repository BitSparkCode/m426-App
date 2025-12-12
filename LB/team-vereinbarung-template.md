# Team-Vereinbarung

**Team-Name:** [Euer Team-Name]
**Datum:** [Datum]
**Projekt:** Task Manager

---

## 👥 Team-Mitglieder

| Name | Rolle | Email | Verfügbarkeit |
|------|-------|-------|---------------|
| [Name] | Product Owner | [email] | Mo-Fr 9-17 Uhr |
| [Name] | Scrum Master | [email] | Mo-Fr 9-17 Uhr |
| [Name] | Developer | [email] | Mo-Fr 9-17 Uhr |
| [Name] | Developer | [email] | Mo-Fr 10-18 Uhr |
| [Name] | Developer | [email] | Mo-Fr 9-17 Uhr |

---

## 🎯 Projekt-Ziele

1. Funktionierende Task-Management-Anwendung entwickeln
2. Scrum-Framework korrekt anwenden
3. Hohe Code-Qualität erreichen (min. 70% Test Coverage)
4. Alle Team-Mitglieder lernen und wachsen

---

## 🕐 Arbeitszeiten & Meetings

### Reguläre Arbeitszeiten
- **Kernzeit:** 10:00 - 16:00 Uhr
- **Flexible Zeiten:** Nach Absprache

### Meetings

| Meeting | Wochentag | Zeit | Dauer | Ort |
|---------|-----------|------|-------|-----|
| Daily Standup | Mo-Fr | 9:15 | 15 min | Zoom/Discord |
| Sprint Planning | Montag (Sprint-Start) | 14:00 | 2h | Zoom |
| Sprint Review | Freitag (Sprint-Ende) | 14:00 | 1h | Zoom |
| Retrospective | Freitag (Sprint-Ende) | 15:15 | 45 min | Zoom |
| Code Review Session | Mittwoch | 15:00 | 1h | Optional |

### Meeting-Regeln
- ✅ Pünktlich erscheinen (max. 5 min Verspätung)
- ✅ Kamera an (wenn möglich)
- ✅ Vorbereitet sein
- ✅ Aktiv teilnehmen
- ❌ Keine Ablenkungen (Handy, andere Tabs)
- ❌ Keine Meetings ohne Agenda

---

## 💬 Kommunikation

### Kommunikations-Kanäle

| Zweck | Tool | Response-Zeit |
|-------|------|---------------|
| Tägliche Kommunikation | Slack/Discord | < 2h während Arbeitszeit |
| Code-Diskussionen | GitHub Comments | < 24h |
| Dringende Themen | WhatsApp/Telefon | < 30 min |
| Dokumentation | GitHub Wiki | - |
| Video-Calls | Zoom/Meet | Nach Vereinbarung |

### Kommunikations-Regeln
- Respektvoller Umgangston
- Konstruktives Feedback
- Fragen sind willkommen
- Probleme früh ansprechen
- Keine Annahmen - nachfragen!

---

## 💻 Entwicklungs-Praktiken

### Git-Workflow

**Branch-Strategie:**
```
main (production)
  ↑
develop (staging)
  ↑
feature/[task-name]
bugfix/[bug-name]
```

**Branch-Naming:**
- `feature/user-authentication`
- `bugfix/login-error`
- `docs/api-documentation`

**Commit-Messages:**
```
Type: Short description (max 50 chars)

Longer description if needed (wrap at 72 chars)

Fixes #123
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### Code Review

**Regeln:**
- Jeder PR braucht min. 1 Approval
- Review innerhalb 24h
- Konstruktives Feedback
- Keine persönlichen Angriffe
- "Approve" nur wenn wirklich ok

**Checkliste:**
- [ ] Code funktioniert
- [ ] Tests vorhanden und grün
- [ ] Keine Code Smells
- [ ] Dokumentation aktualisiert
- [ ] Commit-Messages klar

### Definition of Done

Ein Task ist "Done" wenn:
- [ ] Code geschrieben und funktioniert
- [ ] Unit Tests geschrieben (min. 80% Coverage für neue Code)
- [ ] Code Review durchgeführt und approved
- [ ] Dokumentation aktualisiert (README, JSDoc)
- [ ] In develop Branch gemerged
- [ ] Deployed auf Staging
- [ ] Akzeptanzkriterien erfüllt
- [ ] Product Owner hat abgenommen

### Coding Standards

**Allgemein:**
- TypeScript für alle Code
- ESLint-Regeln befolgen
- Prettier für Formatierung
- Keine `any` Types (ausser begründet)

**Naming:**
- `camelCase` für Variablen und Funktionen
- `PascalCase` für Klassen und Interfaces
- `UPPER_CASE` für Konstanten
- Aussagekräftige Namen

**Testing:**
- Jest für Unit Tests
- AAA-Pattern (Arrange-Act-Assert)
- Ein Test = Ein Konzept
- Beschreibende Test-Namen

---

## 🚀 Sprint-Prozess

### Sprint-Länge
- **2 Wochen** (10 Arbeitstage)

### Sprint-Zyklus
1. **Sprint Planning** (Tag 1)
   - Sprint Goal definieren
   - User Stories auswählen
   - Tasks schätzen und verteilen

2. **Daily Standups** (Täglich)
   - Was habe ich gestern gemacht?
   - Was mache ich heute?
   - Gibt es Impediments?

3. **Sprint Review** (Letzter Tag)
   - Features demonstrieren
   - Feedback einholen
   - Product Backlog anpassen

4. **Retrospective** (Letzter Tag)
   - Was lief gut?
   - Was kann verbessert werden?
   - Action Items definieren

### Schätzung
- **Planning Poker** mit Fibonacci (1, 2, 3, 5, 8, 13)
- Konsens im Team
- Bei Uneinigkeit: Diskussion und erneute Schätzung

---

## 🎭 Rollen & Verantwortlichkeiten

### Product Owner
- Product Backlog pflegen
- User Stories priorisieren
- Akzeptanzkriterien definieren
- Sprint Review leiten
- Stakeholder-Kommunikation

### Scrum Master
- Scrum-Prozess sicherstellen
- Meetings facilitieren
- Impediments beseitigen
- Team schützen
- Retrospektiven leiten

### Development Team
- User Stories implementieren
- Tests schreiben
- Code Reviews durchführen
- Technische Entscheidungen treffen
- Selbstorganisation

### Rollen-Rotation
- Optional nach jedem Sprint
- Fördert Verständnis für alle Rollen
- Wird im Sprint Planning besprochen

---

## ⚠️ Konfliktlösung

### Bei technischen Meinungsverschiedenheiten:
1. Diskussion im Team (max. 15 min)
2. Wenn kein Konsens: Abstimmung
3. Bei Gleichstand: Scrum Master entscheidet
4. Entscheidung dokumentieren (ADR)

### Bei persönlichen Konflikten:
1. Direkt ansprechen (1-on-1)
2. Wenn nicht gelöst: Scrum Master einbeziehen
3. Wenn nötig: Dozent/Mediator hinzuziehen

### Bei Impediments:
1. Im Daily Standup ansprechen
2. Scrum Master versucht zu lösen
3. Wenn nicht möglich: Eskalation

---

## 📊 Qualitäts-Standards

### Code-Qualität
- **Min. 70% Test Coverage** (Ziel: 80%)
- **Keine kritischen Code Smells** (SonarQube)
- **ESLint-Fehler:** 0
- **TypeScript-Fehler:** 0

### Performance
- **Ladezeit:** < 3 Sekunden
- **API-Response:** < 500ms
- **Lighthouse-Score:** > 80

### Sicherheit
- Keine Secrets im Code
- Input-Validierung
- SQL-Injection-Prevention
- XSS-Protection

---

## 🎓 Lern-Ziele

### Team-Ziele
- Scrum erfolgreich anwenden
- Hohe Code-Qualität erreichen
- Effektiv zusammenarbeiten
- Vollständige Dokumentation

### Individuelle Ziele

**[Name 1]:**
- TypeScript vertiefen
- Testing lernen

**[Name 2]:**
- React Hooks meistern
- Clean Code anwenden

**[Name 3]:**
- Backend-Architektur verstehen
- TDD praktizieren

**[Name 4]:**
- DevOps-Skills ausbauen
- Git-Workflows meistern

**[Name 5]:**
- Scrum-Prozess verstehen
- Code Reviews verbessern

---

## 🎉 Team-Kultur

### Unsere Werte
- **Respekt:** Wir respektieren uns gegenseitig
- **Offenheit:** Wir kommunizieren offen und ehrlich
- **Mut:** Wir trauen uns, Fehler zu machen und daraus zu lernen
- **Fokus:** Wir konzentrieren uns auf unsere Sprint-Ziele
- **Commitment:** Wir halten unsere Zusagen ein

### Celebrations
- 🎉 Sprint erfolgreich abgeschlossen
- 🎂 Team-Mitglied Geburtstag
- 🏆 Meilensteine erreicht
- ☕ Virtuelle Kaffee-Pausen

### Fun
- Emoji-Reactions in Slack
- GIF-Battles bei Erfolgen
- Team-Name und Logo
- Playlist für Coding-Sessions

---

## ✍️ Unterschriften

Wir haben diese Vereinbarung gelesen, verstanden und akzeptieren sie:

| Name | Unterschrift | Datum |
|------|--------------|-------|
| [Name 1] | | |
| [Name 2] | | |
| [Name 3] | | |
| [Name 4] | | |
| [Name 5] | | |

---

## 📝 Änderungen

Diese Vereinbarung kann bei Bedarf angepasst werden. Änderungen müssen vom gesamten Team akzeptiert werden.

| Datum | Änderung | Grund |
|-------|----------|-------|
| | | |

---

**Version:** 1.0
**Erstellt:** [Datum]
**Nächste Review:** Nach Sprint 1
