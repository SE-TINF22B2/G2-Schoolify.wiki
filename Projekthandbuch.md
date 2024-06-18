In diesem Dokument befinden sich wichtige Informationen zur Projektorganisation.
# Inhalt
- [Projektorganisation](#projektorganisation)
- [Unser Repository auf Github](#gitHub)
- [Prozesse der Softwareentwicklung](#Prozesse-der-Softwareentwicklung)
---

## Projektorganisation
In diesem Kapitel Vorgehensweisen im Projekt definiert.

### Arbeitszeiterfassung
Jedes Mitglied kümmert sich selber darum, wie die Zeit erfasst wird. In jedem Issue steht der _estimated_ effort, sollte ein Issue fertig bearbeitet sein, muss der _actual_ effort auch eingetragen werden.

### Projektmitglieder
Unser Team besteht aus 6 Mitgliedern: 
- Til Weber (Designer & Full Stack Developer)
- Jeremie Bents (HR, Datenbankadministrator)
- Marvin Lindner (Designer & Full Stack Developer)
- Lara Langnau (Designer & Full Stack Developer)
- Yannis Moser (SCRUM Master, Datenbankadministrator)
- Gerrit Grätz (Product Owner)

### Statusreport
Der wöchentliche Statusreport wird in den Discussions angelegt: [Statusreports](https://github.com/SE-TINF22B2/G2-Schoolify/discussions/categories/status-berichte)

### Wöchentliche Meetings
Wöchentlich wird ein Meeting mit allen Mitgliedern gehalten, um sich gegenseitig auf den aktuellsten Stand zu bringen. Zusätzlich gibt es auch untereinander immer wieder Absprachen, die über WhatsApp oder Teams gehalten werden.

### Prozesse
Da in unserem Projekt keine gesonderten Use Case Diagramme verwendet werden, um den Flow der Anwendung darzustellen, soll im Folgenden unser Prozess zur Abbildung von Use Cases klargestellt werden. Unser Ziel ist es dabei, den Zusammenhang zwischen den verschiedenen Komponenten (Big Picture, Anforderungen usw.) und deren schrittweise Aufgliederung zu verdeutlichen, da genau dieser Verlauf in Kombination mit der wachsenden Aufgliederung unsere Use Cases und den Flow der Anwendung darstellt.

Der Prozess lässt sich in vier Ebenen einteilen:

**1. Big Picture:**
Das Big Picture bietet als oberste Ebene einen groben Überblick über unser Projekt und definiert seine Ziele und wichtigsten Merkmale. Hier werden die sechs Kernfunktionen unserer Lösung präsentiert. Diese Kernfunktionen können als Obergruppen der weiteren Aufgliederung gesehen werden, sie teilen die Anwendung sozusagen in sechs große Themengebiete ein, in welchen sich die verschiedenen Use Cases bewegen. Aus diesen Kernfunktionen im Big Picture lassen sich die funktionalen Anforderungen ableiten.

**2. Funktionale Anforderungen:**
Die funktionalen Anforderungen sind nach den Kernfunktionen aus dem Big Picture organisiert. Sie führen diese weiter aus. Für jeden Bereich werden konkrete Funktionen beschrieben, die das fertige Projekt in Bezug auf diesen Bereich bieten soll. Um sie möglichst konkret darzustellen werden Formulierungsschablonen verwendet und Mockups zu den Beschreibungen hinzugefügt. 
Dafür werden die funktionalen Anforderungen im Team erarbeitet und diskutiert. Änderungsvorschläge werden in Teamsitzungen behandelt. 

Aus den einzelnen funktionalen Anforderungen jeder Kernfunktion werden mehrere User Stories entwickelt. Dabei kann es zu einer funktionalen Anforderung auch mehrere User Stories geben, beispielsweise aus der Sicht verschiedener Nutzer.

**3. User Stories:**
Die User Stories dienen dazu, konkrete Beispiele für einzelne Funktionen aus Anwendersicht zu geben. Sie helfen dabei zu verstehen, warum bestimmte Funktionalitäten für welche Nutzer nützlich sind. Im Titel einer User Story ist jeweils eine Zuordnung zu einer Kernfunktionalität angegeben, um wieder einen Bezug zum Big Picture zu erstellen. Inhaltlich bezieht sich eine User Story auf eine funktionale Anforderung und versuchen diese Anwendungsfälle zu ergänzen. 

Zu jeder User Story gibt es wiederum mehrere Issues zur Implementierung. Diese werden extra bei der User Story verlinkt, um den genauen Zusammenhang zu kennzeichnen. 

**4. Erstellung von Issues mit Labels:**
Es werden (zum Teil mehrere) separate Issues für das Frontend und das Backend pro User Story erstellt. Die Issues werden dabei klein und detailliert beschrieben, damit diese einzeln bearbeitet werden können. So werden die Use Cases, die über die vorherigen Stufen bereits entstanden sind, weiter aufgefächert und um konkrete Vorstellungen zu Design, Funktionsweise und Architektur ergänzt. 
In den Issues wird, ebenso wie in der User Story, ein Zusammenhang zu den anderen Ebenen hergestellt, indem immer die zugehörige User Story verlinkt ist und die Kernfunktion im Titel steht.
Unsere Labels bieten dabei eine klare Kategorisierung der Issues. Dadurch können Backend- und Frontend-Entwickler effizienter arbeiten, da sie nach Labels filtern können. 


Insgesamt bildet die gestaffelte Aufgliederung der Kernfunktionen aus dem Big Picture bis hin zu den Issues für jedes Issue einen klaren Verlauf, dessen Abschnitte schlussendlich zusammen den Use Case darstellen und mit jeder Stufe weiter ausführen und ergänzen.

### Prozesse für Change Requests oder neuen Anforderungen
Sollte ein Mitglied eine Änderung fordern oder eine neue Anforderung erkennen, wird dies mit allen Mitgliedern abgesprochen. Das kann einerseits in den wöchentlichen Meetings, aber auch zwischendurch per WhatsApp oder Teams passieren.

### Projektscope
Im laufe des Projekts musste definiert werden, welche Teile im Scope sind und welche rausfallen. Damit wird definiert, was letztlich im Projekt wirklich umgesetzt (implementiert) werden soll, und was nicht berücksichtigt wird. Dafür wurde jede User-Story gemeinsam evaluiert und entweder mit dem label _Scope_ oder _NoScope_ versehen. Zudem wurde bei allen User-Stories, die nicht zum Scope dazugehören, die entsprechenden Issues geschlossen, damit diese nicht ausversehen bearbeitet werden. Der Projektscope kann daher zum einen bei den User-Stories nachgesehen werden, zum anderen aber wird auch sichergestellt, dass alle Offenen Issues definitiv zum Scope gehören und implementiert werden sollen.

### Labels
Unsere Issues beinhalten einige Labels. Um diese zu verstehen werden sie hier aufgelistet und erläutert.
Name | Bedeutung
-- | --
Backend | Bezieht sich auf das Backend
Frontend | Bezieht sich auf das Frontend
Bug | Der aktuelle Stand beinhaltet Fehler, die geändert werden müssen
Conditional | Das Issue ist abhängig von einem anderen Issue
Documentation | Etwas muss (genauer) dokumentiert werden
Duplicate | Es gibt bereits ein Issue mit genau diesem Inhalt. Klarheit muss geschafft werden und die Duplikate werden gelöscht.
Enhancement | Erweiterung einer bereits bestehenden Funktionalität/Dokumentation
Essential | Es ist wichtig für das Projekt und muss getan werden
Good First Issue | Für den Einstieg empfehlenswert
Help wanted | Suche nach jemandem der einem Hilft
Invalid | Issues, die nicht mehr gültig sind und nach Absprache gelöscht werden
Nachfrage | Es gibt Unklarheiten im Issue, die geklärt werden müssen
NeedsReconsideration | Das Issue muss überarbeitet werden und soll deshalb erst übersprungen werden
Scope | Diese Funktionalität gehört in unseren Scope und muss getan werden
NoScope | Diese Funktionalität ist nicht (mehr) in unserem Scope und wird vorerst ignoriert
Optional | Kann getan werden, muss aber nicht
Question | Weitere Informationen werden zur Bearbeitung benötigt
User-Story | Dieses Issue bezieht sich auf eine Userstory
Wontfix | Es wird nicht weiter daran gearbeitet
Admin | Dieses Issue beeinflusst die Rolle Admin
Lehrer | Dieses Issue beeinflusst die Rolle Lehrer
Schüler | Dieses Issue beeinflusst die Rolle Schüler
Schüler/Lehrer/Admin | Dieses Issue beeinflusst die Rollen Schüler, Lehrer und Admin
Schüler/Lehrer | Dieses Issue beeinflusst die Rollen Schüler und Lehrer

### CI/CD-Workflow
Wir haben kein CI/CD Workflow und werden diesen in dem Projekt nicht berücksichtigen.

---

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

### Tests
In unserem Projekt schreiben wir Unit tests für alle Komponenten, um deren Funktionalität jederzeit prüfen zu können. Dafür verwenden wir das bei NestJS eingebaute _TestingModule_, welches das Jest framework verwendet. Dadurch können externe Funktionen gemocked werden und die Unit tests testen auch wirklich nur die Funktion in ihrer selbstständigen Funktionalität.

Für das Frontend werden erstmal keine Tests vorgesehen, da während der Entwicklung ständig getestet wird, ob alles so aussieht und funktioniert wie geplant. 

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
### Nutzung Backend / Script
npx prisma generate => Generiert den Prisma client um Prisma Funktionen zu nutzten <br>
npm run migrate:dev => Migrates die ERM in die Datenbank <br>
npm start => startet die Anwendung ohne extra Mock Daten <br>
npm start:mock => startet die Anwendung mit extra Mock Daten / Überschreiben der existierende <br>

---

## Prozesse der Softwareentwicklung
In diesem Kapitel sind alle Prozesse der Softwareentwicklung beschrieben, damit alle sich an ein Konzept halten.

### Test-Driven Development
Wir verfolgen bei der Entwicklung das Konzept des Test-Driven Developments. D.h. bei neuen Features werden zuerst Unit-Tests für jede Komponente geschrieben, damit z.B. In- und Output klar definiert ist. Danach geht es dann an die eigentliche Entwicklung, die über die Unit Tests zu jedem Zeitpunkt überprüft werden kann. Tests werden dabei natürlich auch angepasst und sinnvoll erweitert.

### Richtlinien für die Implementierung
Grundsätzlich ist jeder Entwickler frei und unabhängig von bestimmten Richtlinien. Es sollen aber z.B. sinnvolle Funktionsnamen, gewählt werden. Zudem haben wir ein Skript _npm run lint_ das vor jedem Merge ausgeführt werden muss, damit z.B. Einrückungen etc. einheitlich sind. Es gibt natürlich, wie im anderen Kapitel bereits erwähnt, eine klare Ordnerstruktur an die sich alle Entwickler halten müssen, damit z.B. die Architektur auch eingehalten wird.

