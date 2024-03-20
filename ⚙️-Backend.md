
Für unser Backend haben wir uns im Rahmen unseres Projekts für das Framework NestJS entschieden. Um auf unsere Daten in der MongoDB zuzugreifen, verwenden wir das ORM Prisma.
In den folgenden Kapiteln werden die Gründe für die Verwendung dieser Technologien erläutert. 

## NestJS

Wir haben uns für NestJS als unser BackEnd Framework entschieden.
Da unser Schulplanner ein sehr komplexes Projekt wird, ist uns ein modulares und skalierbares Framework wichtig.
NestJS steht genau für Modularität und Skalierbarkeit, es macht uns möglich unser Projekt in viele kleinere, unabhängige Module zu unterteilen, dies erleichtert Wartung und Skalierung.
Dazu bietet NestJS uns eine Reihe von Funktionen und Werkzeugen an, die uns die Entwicklung erleichtert. Dazu gehören unter anderem generisches API-Framework, ein Dependency Injection-Framework und ein Testframework.
Sicherheit der Daten liegt uns natürlich auch am Herzen, NestJS bietet auch dafür eingebaute Funktionen wie zum Beispiel Authentifizierung, Autorisierung, TLS-Verschlüsselung.

NestJS besitzt ebenfalls eine herausragende Dokumentation, die für alle Funktionen des Frameworks eine Erklärung wie auch meist ein Code Beispiel besitzt.
Dazu bietet NestJS eine CLI die den Entwickler bei der Initialisierung, Entwicklung und Wartung unterstützt. Die NestJS CLI verwendet best-practice Architektur Schemata um gut strukturierte Applikationen zu fördern.

Nachteile dieses Frameworks für unser Projekt ist einerseits seine steile Lernkurve und die fehlende Erfahrung mit diesem Framework in unserem Team

## API-Dokumentation

## Prisma & MongoDB

### Erklärung Prisma:
Prisma ist ein Open-Source-ORM, das es ermöglicht, die Datenbank im Code zu definieren (Beziehungen, Attribute und Entitäten). Prisma verbessert die Lesbarkeit und unterstützt die Nutzung von TypeScript, da die Datenbank im Code definiert wird, und bietet ein typsicheres Query-Builder-System. Änderungen an den Datenstrukturen können auch direkt auf die Datenbank übertragen werden.

### Erklärung MongoDB:
Das Dokumentmodell von MongoDB Atlas ermöglicht Entwicklern, Daten in Form von JSON-ähnlichen Objekten zu speichern, die Objekten im Anwendungscode ähneln. Hierfür stehen der MongoClient und Mongoose zur Verfügung.

### Kompatibilität:

Nest.js -> [x] Prisma [x] MongoDB

MongoDB -> [x] Prisma [x] Nest.js 

Prisma -> [x] Nest.js [x] MongoDB

### Beurteilung:

Nest.js + Prisma:
Diese Kombination von Technologien ist sinnvoll, da Nest.js mit seinen Validierungspipelines und TypeScript die Typsicherheit auch auf die Datenbankebene erweitert. Prisma vereinfacht die Programmierung, da es Entitäten direkt im Code vorschlägt, was die Fehleranfälligkeit verringert. Als Alternative könnte man Mongoose verwenden, jedoch nur, wenn MongoDB Atlas verwendet wird.

MongoDB + Prisma:
Diese Verbindung ist nicht besonders sinnvoll, da Prisma relationale Datenbanken definiert, während MongoDB Atlas für dokumentenorientierte Datenbanken ausgelegt ist. Daher passen MongoDB und Prisma nicht gut zusammen und sollten nicht unbedingt gemeinsam genutzt werden. Hier wäre es sinnvoller, das Node-Paket Mongoose zu verwenden.

MongoDB Atlas:
Es ist sinnvoll, für dieses Projekt eine nicht-relationale Datenbank zu nutzen. Es bringt keinen Vorteil, eine relationale Datenbank zu verwenden, da die Beziehungen eindeutig sind. Die nicht-relationale Datenbank hat keine offensichtlichen Nachteile, außer dass die Verbindung mit Prisma nicht sinnvoll ist.

### Fazit:
Man muss sich jetzt entscheiden, ob man Prisma mit einer relationalen Datenbank wie MySQL oder PostgreSQL oder MongoDB mit Mongoose verwenden möchtest. Hinsichtlich der Typsicherheit wäre die Verwendung von Prisma erstrebenswert. Für unser Projekt wird dann im Backend Prisma als ORM genutzt mit dem Postgresql Anbieter Supabase.