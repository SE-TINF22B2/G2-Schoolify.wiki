
Für unser Backend haben wir uns im Rahmen unseres Projekts für das Framework NestJS entschieden. Um auf unsere Daten in der MongoDB zuzugreifen, verwenden wir das ORM Prisma.
In den folgenden Kapiteln werden die Gründe für die Verwendung dieser Technologien erläutert. 

## NestJS

Wir haben uns für NestJS als unser Backend Framework entschieden.
Da unser Schulplanner ein sehr komplexes Projekt wird, ist uns ein modulares und skalierbares Framework wichtig.
NestJS steht genau für Modularität und Skalierbarkeit, es macht uns möglich unser Projekt in viele kleinere, unabhängige Module zu unterteilen, dies erleichtert Wartung und Skalierung.
Dazu bietet NestJS uns eine Reihe von Funktionen und Werkzeugen an, die uns die Entwicklung erleichtert. Dazu gehören unter anderem generisches API-Framework, ein Dependency Injection-Framework und ein Testframework.
Sicherheit der Daten liegt uns natürlich auch am Herzen, NestJS bietet auch dafür eingebaute Funktionen wie zum Beispiel Authentifizierung, Autorisierung, TLS-Verschlüsselung.

NestJS besitzt ebenfalls eine herausragende Dokumentation, die für alle Funktionen des Frameworks eine Erklärung wie auch meist ein Code Beispiel besitzt.
Dazu bietet NestJS eine CLI die den Entwickler bei der Initialisierung, Entwicklung und Wartung unterstützt. Die NestJS CLI verwendet best-practice Architektur Schemata um gut strukturierte Applikationen zu fördern.

Nachteile dieses Frameworks für unser Projekt ist einerseits seine steile Lernkurve und die fehlende Erfahrung mit diesem Framework in unserem Team

## API-Dokumentation


## Erklärung Prisma:
Prisma ist ein Open-Source-ORM, das es ermöglicht, die Datenbank im Code zu definieren (Beziehungen, Attribute und Entitäten). Prisma verbessert die Lesbarkeit und unterstützt die Nutzung von TypeScript, da die Datenbank im Code definiert wird, und bietet ein typsicheres Query-Builder-System. Änderungen an den Datenstrukturen können auch direkt auf die Datenbank übertragen werden.

### Nest.js + Prisma:
Diese Kombination von Technologien ist sinnvoll, da Nest.js mit seinen Validierungspipelines und TypeScript die Typsicherheit auch auf die Datenbankebene erweitert. Prisma vereinfacht die Programmierung, da es Entitäten direkt im Code vorschlägt, was die Fehleranfälligkeit verringert. Als Alternative könnte man Mongoose verwenden, jedoch nur, wenn MongoDB Atlas verwendet wird.

### NoSQL + Prisma:
Diese Verbindung ist nicht besonders sinnvoll, da Prisma relationale Datenbanken definiert, während NoSQL Datenbanken nicht dafür ausgelegt sind. Daher passen NoSQL und Prisma nicht gut zusammen und sollten nicht unbedingt gemeinsam genutzt werden. Hier wäre es sinnvoller ein Node-Paket zu verwenden wie z.B. Mongoose für MongoDB Altlas

### SQL + Prisma:
Die Kombination von SQL und Prisma ist eine leistungsfähige Lösung. SQL-Datenbanken sind relationale Datenbanksysteme und Prisma ist auf solche Systeme ausgelegt. Prisma ermöglicht es, SQL-Datenbanken direkt im Code zu definieren und bietet dabei Typsicherheit. Es vereinfacht die Datenmanipulation und unterstützt komplexe Abfragen.

### Fazit:
Man muss sich jetzt entscheiden, ob man Prisma mit einer relationalen Datenbank wie MySQL oder PostgreSQL oder MongoDB mit Mongoose verwenden möchtest. Hinsichtlich der Typsicherheit wäre die Verwendung von Prisma erstrebenswert. Für unser Projekt wird dann im Backend Prisma als ORM eingesetzt was uns in unsere entscheidung für die Datenbank begrenzt.


## Hosten einer SQL Datenbank
### Supabase als Host
Supabase ist speziell für PostgreSQL-Datenbanken konzipiert und ermöglicht eine schnelle und einfache Bereitstellung. Es stellt ein benutzerfreundliches Web-Dashboard zur Verfügung und bietet Visualisierungen der Datenbeziehungen. Während seine kostenfreien Tarife für sehr große Projekte ggf. nicht ausreichend sind, ist es eine ausgezeichnete Wahl für kleine bis mittlere Projekte.

### Amazon RDS als Host
Amazon RDS (Relational Database Service) ist ein weiterer Anbieter, der Hosting-Dienste für mehrere Arten von SQL-Datenbanken, darunter PostgreSQL, MySQL, MariaDB, Oracle und SQL Server bietet. Amazon RDS ist hoch skalierbar und bietet robuste Sicherheitsfunktionen, automatisches Backup und Wiederherstellung sowie die Möglichkeit, Datenbankinstanzen automatisch nach Betriebsbedarf zu skalieren.

### Selbst Hosten
Das selbstständige Hosten einer SQL-Datenbank ist eine weitere Möglichkeit, insbesondere für größere Projekte, bei denen eine individuelle Konfiguration oder spezielle Hardware-Anforderungen erforderlich sind. Diese Option bietet maximale Kontrolle, erfordert jedoch auch eine umfangreichere Einrichtung und Wartung. Dabei kommen verschiedene Technologien wie MySQL, PostgreSQL oder Microsoft SQL Server infrage.

### Fazit
Für unser Projekt haben wir uns dazu entschieden, eine SQL-Datenbank zu nutzen, da sie in Kombination mit Prisma unsere Anforderungen an Typsicherheit und Datenstrukturierung am besten erfüllt. Nach der Auswertung der verschiedenen Möglichkeiten, haben wir uns für den Hostingdienst von Supabase entschieden. Dieser eignet sich mit seinem begrenzten, aber für unser Projekt ausreichenden, kostenfreien Angebot besonders gut. Der anschauliche und aktuelle ER-Diagramm-Generator ist zudem ein nützliches Werkzeug für die Orientierung und Weiterentwicklung der Datenstruktur.

