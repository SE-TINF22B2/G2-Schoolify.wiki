In diesem Dokument befinden sich wichtige Informationen zur Projektorganisation.

## GitHub
In diesem Kapitel wird beschrieben, wie unser Workflow auf GitHub aussieht.

### Sprachen
Grundsätzlich wird alles in unserem Projekt auf GitHub auf Deutsch verfasst, soweit es die Sprache hergibt. Bei der Entwicklung wird hauptsächlich auf Englisch zurückgegriffen.

### Commit Messages
Bereich | Nachricht
-- | --
Dokumentation | DOC: \<nachricht>
Frontend | FE: \<nachricht>
Backend | BE: \<nachricht>

### Issues
Issues sollten immer, wenn möglich, einer oder mehreren User-Stories zugeordnet werden. 




Ordnerstruktur Frontend
```bash
├── abwesenheit
├── admin
│   ├── klassen
│   │   └── schueler
│   └── lehrer
├── components
│   ├── navbar.tsx
│   ├── notifications.tsx
│   └── weather.tsx
├── klassenbuch
├── layout.tsx
├── mensa
│   └── speiseHinzufuegen
├── noten
│   ├── lehrer
│   └── schueler
├── nutzer
│   ├── einstellungen
│   └── login
├── page.tsx
└── stundenplan
```

Ordnerstruktur Backend
```bash
├── auth
│   ├── tokens
│   └── users
├── teacher
├── class
├── student
├── admin
├── event
├── lesson
├── test
├── grade
├── meal
└── (settings)
```