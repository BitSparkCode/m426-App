# Projekt-Proposal: [Projekt-Name]

**Team-Name:** [Euer Team-Name]  
**Datum:** [Datum]  
**Zur Absegnung durch:** [Name der Lehrperson]

---

## 👥 Team

| Name | Rolle | Email | GitHub Username |
|------|-------|-------|-----------------|
| [Name 1] | Product Owner | [email] | @username |
| [Name 2] | Scrum Master | [email] | @username |
| [Name 3] | Developer | [email] | @username |
| [Name 4] | Developer | [email] | @username |
| [Name 5] | Developer | [email] | @username |

---

## 📝 Projekt-Beschreibung

### Was ist das Projekt?
[2-3 Sätze: Beschreibe das Projekt und seine Hauptfunktion]

### Welches Problem löst es?
[Erkläre, welches Problem oder welchen Bedarf das Projekt adressiert]

### Warum ist es interessant?
[Begründe, warum ihr dieses Projekt gewählt habt und was ihr lernen möchtet]

---

## 🎯 Zielgruppe

**Primäre Zielgruppe:** [z.B. Studenten, Hobby-Köche, Fitness-Enthusiasten]

**Sekundäre Zielgruppe:** [Optional: weitere Nutzergruppen]

**Use Cases:**
1. [Hauptanwendungsfall 1]
2. [Hauptanwendungsfall 2]
3. [Hauptanwendungsfall 3]

---

## ⭐ Kern-Features (MVP - Minimum Viable Product)

### Must-Have Features (Sprint 1 & 2)
1. **[Feature 1]**
   - Beschreibung: [Was macht dieses Feature?]
   - Priorität: High
   
2. **[Feature 2]**
   - Beschreibung: [Was macht dieses Feature?]
   - Priorität: High
   
3. **[Feature 3]**
   - Beschreibung: [Was macht dieses Feature?]
   - Priorität: High
   
4. **[Feature 4]**
   - Beschreibung: [Was macht dieses Feature?]
   - Priorität: Medium
   
5. **[Feature 5]**
   - Beschreibung: [Was macht dieses Feature?]
   - Priorität: Medium

### Nice-to-Have Features (wenn Zeit bleibt)
- [Feature 6]
- [Feature 7]
- [Feature 8]

---

## 💻 Tech Stack

### Frontend
- **Framework:** React 18
- **Sprache:** TypeScript
- **Build Tool:** Vite
- **Styling:** TailwindCSS / CSS Modules / Styled Components
- **State Management:** React Context / Zustand / Redux
- **UI Library:** [Optional: shadcn/ui, Material-UI, etc.]

### Backend
- **Runtime:** Node.js 20
- **Framework:** Express.js
- **Sprache:** TypeScript
- **API:** REST / GraphQL
- **Authentication:** JWT / Passport.js

### Database
- **Type:** PostgreSQL / MongoDB / SQLite
- **ORM/ODM:** Prisma / TypeORM / Mongoose
- **Migrations:** [Tool für DB-Migrations]

### Testing
- **Unit Tests:** Jest
- **Integration Tests:** Supertest
- **E2E Tests:** [Optional: Playwright, Cypress]
- **Coverage Goal:** Min. 70%

### DevOps
- **Version Control:** Git + GitHub
- **CI/CD:** GitHub Actions
- **Deployment:** 
  - Frontend: Vercel / Netlify
  - Backend: Railway / Render / Heroku
- **Monitoring:** [Optional: Sentry, LogRocket]

### Tools
- **Code Quality:** ESLint, Prettier
- **Pre-commit:** Husky + lint-staged
- **Documentation:** JSDoc, Swagger/OpenAPI

---

## 📋 User Stories (Beispiele)

### Epic 1: [Epic-Name, z.B. Benutzerverwaltung]

**US-001: [User Story Titel]**
```
Als [Rolle]
möchte ich [Funktion]
damit [Nutzen]

Akzeptanzkriterien:
- [ ] Kriterium 1
- [ ] Kriterium 2
- [ ] Kriterium 3

Story Points: [1, 2, 3, 5, 8]
Priorität: [High, Medium, Low]
```

**US-002: [User Story Titel]**
```
Als [Rolle]
möchte ich [Funktion]
damit [Nutzen]

Akzeptanzkriterien:
- [ ] Kriterium 1
- [ ] Kriterium 2

Story Points: [1, 2, 3, 5, 8]
Priorität: [High, Medium, Low]
```

[Füge mindestens 10-15 User Stories hinzu]

---

## 🗓️ Sprint-Planung (grob)

### Sprint 1 (Woche 1-2)
**Sprint-Ziel:** [Kurze Beschreibung des Sprint-Ziels]

**Geplante User Stories:**
- US-001: [Titel] (5 SP)
- US-002: [Titel] (3 SP)
- US-003: [Titel] (3 SP)
- US-004: [Titel] (2 SP)

**Total:** ~13 Story Points

**Technische Tasks:**
- Projekt-Setup (Frontend & Backend)
- Database-Setup
- CI/CD-Pipeline konfigurieren
- Deployment-Setup

**Erwartetes Ergebnis:**
- Grundfunktionalität implementiert
- User kann [Hauptfunktion 1]
- Basis-UI vorhanden
- Deployed auf Staging

---

### Sprint 2 (Woche 3-4)
**Sprint-Ziel:** [Kurze Beschreibung des Sprint-Ziels]

**Geplante User Stories:**
- US-005: [Titel] (5 SP)
- US-006: [Titel] (3 SP)
- US-007: [Titel] (3 SP)
- US-008: [Titel] (2 SP)

**Total:** ~13 Story Points

**Technische Tasks:**
- Performance-Optimierung
- UI-Verbesserungen
- Erweiterte Tests
- Dokumentation

**Erwartetes Ergebnis:**
- Alle Must-Have Features implementiert
- Product Release bereit
- Min. 70% Test Coverage
- Vollständige Dokumentation

---

## 🏗️ Architektur (grob)

```
┌─────────────────────┐
│   React Frontend    │
│    (TypeScript)     │
│   Port: 5173        │
└──────────┬──────────┘
           │ HTTP/REST
           ▼
┌─────────────────────┐
│  Express Backend    │
│    (TypeScript)     │
│   Port: 3000        │
└──────────┬──────────┘
           │ ORM/ODM
           ▼
┌─────────────────────┐
│   PostgreSQL DB     │
│   Port: 5432        │
└─────────────────────┘
```

**Wichtige Entscheidungen:**
- [Architektur-Entscheidung 1]
- [Architektur-Entscheidung 2]
- [Architektur-Entscheidung 3]

---

## ⚠️ Risiken & Mitigation

| Risiko | Wahrscheinlichkeit | Impact | Mitigation |
|--------|-------------------|--------|------------|
| Team-Mitglied fällt aus | Mittel | Hoch | Pair Programming, Wissenstransfer, Dokumentation |
| Technologie-Problem | Niedrig | Mittel | Spike-Solutions, Alternativen recherchieren |
| Scope zu gross | Mittel | Hoch | Priorisierung, MVP-Fokus, Nice-to-Haves streichen |
| Merge-Konflikte | Hoch | Niedrig | Kleine PRs, häufige Syncs, klare Verantwortlichkeiten |
| Deployment-Probleme | Niedrig | Mittel | Früh deployen, CI/CD testen |

---

## 📊 Erfolgs-Kriterien

### Funktional
- [ ] Alle Must-Have Features implementiert
- [ ] Anwendung funktioniert fehlerfrei
- [ ] User Stories erfüllt
- [ ] Product Release deployed

### Technisch
- [ ] Min. 70% Test Coverage
- [ ] Keine kritischen Bugs
- [ ] Clean Code Prinzipien befolgt
- [ ] CI/CD-Pipeline funktioniert

### Prozess
- [ ] 2 Sprints durchgeführt
- [ ] Sprint Reviews dokumentiert
- [ ] 2 Retrospektiven mit Lessons Learned
- [ ] Product Backlog gepflegt
- [ ] GitHub-Historie zeigt Kollaboration

### Dokumentation
- [ ] README mit Setup-Anleitung
- [ ] API-Dokumentation
- [ ] Sprint-Dokumentation vollständig
- [ ] Abschlussbericht erstellt

---

## 🎓 Lern-Ziele

### Team-Ziele
- Scrum erfolgreich in der Praxis anwenden
- Kollaborativ mit Git arbeiten
- Hohe Code-Qualität erreichen
- Vollständige Dokumentation erstellen

### Individuelle Lern-Ziele

**[Name 1]:**
- [Lern-Ziel 1]
- [Lern-Ziel 2]

**[Name 2]:**
- [Lern-Ziel 1]
- [Lern-Ziel 2]

**[Name 3]:**
- [Lern-Ziel 1]
- [Lern-Ziel 2]

---

## 📅 Timeline

| Woche | Sprint | Aktivitäten |
|-------|--------|-------------|
| 1 | Vorbereitung | Projekt-Proposal, Team-Bildung, Setup |
| 2-3 | Sprint 1 | Planning, Development, Review, Retro |
| 4-5 | Sprint 2 | Planning, Development, Review, Retro |
| 6 | Abschluss | Dokumentation, Präsentation, Abgabe |

---

## 📚 Referenzen & Inspiration

- [Link zu ähnlichen Projekten]
- [Technische Dokumentation]
- [Design-Inspiration]

---

## ✅ Absegnung

**Status:** ⏳ Wartet auf Absegnung

**Feedback von Lehrperson:**
```
[Wird von Lehrperson ausgefüllt]
```

**Absegnung:**
- [ ] Projekt ist abgesegnet
- [ ] Änderungen erforderlich (siehe Feedback)
- [ ] Projekt abgelehnt (siehe Feedback)

**Unterschrift Lehrperson:** ________________  
**Datum:** ________________

---

**Version:** 1.0  
**Erstellt:** [Datum]  
**Letzte Änderung:** [Datum]
