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
Für jedes Issue, werden aus GitHub dann branches erstellt, in denen entwickelt wird.

### PR-Vorgehen
Es müssen immer 2 andere Mitglieder des Teams ein PR mergen. Wir werden 3er Teams bilden, die sich gegenseitig bei den PR kontrollieren, damit immer alle wissen, wer was getan hat. Tests sind pflicht, sollten aber eher grob gehalten werden und müssen nicht jede kleinste Use-case abdecken (aber die wichtigsten müssen abgedeckt werden!). Pro issues wird auch nur ein PR aufgemacht, um die Übersicht zu behalten.
Die Teams werden in kürze festgelegt.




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