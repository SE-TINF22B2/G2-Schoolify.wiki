In diesem Dokument befinden sich wichtige Informationen zur Projektorganisation.

## GitHub
In diesem Kapitel wird beschrieben, wie unser Workflow auf GitHub aussieht.

### Sprachen
Grundsätzlich wird alles in unserem Projekt auf GitHub auf Deutsch verfasst, soweit es die Sprache hergibt. Bei der Entwicklung wird hauptsächlich auf Englisch zurückgegriffen.

### Branches
Wenn für ein Issue eine Branch erstellt werden, sollte diesem folgenden Format entsprechen:
````
<Ticket_Nummer>-<Ticket-Name>
````

### Commit Messages
Commit Messages werden klar und deutlich gehalten, nicht zu viele Sachen gleichzeitig commiten.

### Issues
Issues sollten immer, wenn möglich, einer oder mehreren User-Stories zugeordnet werden. 
Für jedes Issue, werden aus GitHub dann branches erstellt, in denen entwickelt wird. Zudem muss in jedem Issue die einzelnen Tasks dafür festgehalten werden, damit auch andere ein Issue bearbeiten können, die das nicht erstellt haben.

### Estimated effort
Der erwartete Aufwand wird in Personenstunden angegeben. Jedes Mitglied muss, sobald er sich ein Issue assigned, diesen angeben. Dabei beschränken wir uns auf Primzahlen, da ab einem gewissen Aufwand die Abweichung nichtmehr genau bestimmt werden kann.

### PR-Vorgehen
Es müssen immer 1 andere Mitglieder des Teams ein PR mergen. Wir werden 3er Teams bilden, die sich gegenseitig bei den PR kontrollieren, damit immer alle wissen, wer was getan hat. Tests sind pflicht, sollten aber eher grob gehalten werden und müssen nicht jede kleinste Use-case abdecken (aber die wichtigsten müssen abgedeckt werden!). Pro issues wird auch nur ein PR aufgemacht, um die Übersicht zu behalten. Ausnahmen von der Regel sind möglich, müssen aber im Team besprochen werden.
|Team 1 | Team 2|
|---------|--------|
|Jere| Yannis|
|Til| Marvin|
|Gerrit|Lara|

⚠️ Bei kleinen Änderungen, die für andere notwendig sind, kann dieses Vorgehen umgangen werden, sollte aber mit mindestens einer anderen Person abgesprochen sein und den anderen Mitgliedern mitgeteilt werden!

### Ordnerstruktur Frontend
```bash
├── absence
├── admin
│   ├── courses
│   │   └── students
│   └── teacher
├── components
│   ├── navbar.tsx
│   ├── notifications.tsx
│   └── weather.tsx
├── classbook
├── layout.tsx
├── food
│   └── addFood
├── grades
│   ├── teacher
│   └── students
├── user
│   ├── settings
│   └── login
├── page.tsx
└── timetable
```

### Ordnerstruktur Backend
```bash
├──prisma
│   ├── data
│   │   └──  mockdata
│   └── schema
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
#### Nutzung Backend / Script
npx prisma generate => Generiert den Prisma client um Prisma Funktionen zu nutzten <br>
npm run migrate:dev => Migrates die ERM in die Datenbank <br>
npm start => startet die Anwendung ohne extra Mock Daten <br>
npm start:mock => startet die Anwendung mit extra Mock Daten / Überschreiben der existierende <br>


## Allgemeines
In diesem Kapitel sind weitere Vorgehensweisen in unserem Projekt definiert.

### Arbeitszeiterfassung
Jedes Mitglied kümmert sich selber darum, wie die Zeit erfasst wird. In jedem Issue steht der estimated effort, sollte ein Issue fertig bearbeitet sein, muss der actual effort auch eingetragen werden.

### Projektmitglieder
Die einzelnen Projektmitglieder und deren Rollen sind in auf folgender Seite definiert: [Mitglieder](https://github.com/SE-TINF22B2/G2-Schoolify/wiki/Mitglieder)

### Statusreport
Der wöchentliche Statusreport wird in den Discussions angelegt: [Statusreports](https://github.com/SE-TINF22B2/G2-Schoolify/discussions/categories/status-berichte)
