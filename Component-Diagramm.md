Übersicht
=============================
- [Top Level View](#top-level)
- [Top Level Detailed](#top-level-detailed) 
- [Sektions Architektur F.A.](#sektions-architektur-fa)
    - [Informationssystem](#informationssystem)
    - [Kontoverwaltung](#kontoverwaltung)
    - [Notenverwaltung](#notenverwaltung)
    - [Stundenplan](#stundenplan)
    - [Mensaplan](#mensaplan)

---


## Top Level 
![Komponenten Diagramm](https://github.com/SE-TINF22B2/G2-Schoolify/assets/87710293/39dbf49a-0b79-4893-85b2-37a30cb2470c)
Das Top-Level Komponentendiagramm veranschaulicht die Struktur des Projektes oberflächlich. Die Struktur wird in zwei Hauptteile unterteilt: den WEB-Client und den Server. Der WEB-Client besteht aus drei Hauptkomponenten, darunter die grafische Benutzeroberfläche (GUI), die eine direkte Interaktion mit dem Benutzer ermöglicht. Der Kontroller fungiert als Vermittler und steuert die Kommunikation zwischen GUI und Server, während es eine externe API-Anbindung für das Anzeigen des Wetters zuständig ist und mit dem Kontroller zusammenarbeitet.

Auf der Serverseite befinden sich ebenfalls drei Schlüsselkomponenten: die Authentifizierungslogik, welche die Benutzeridentität überprüft, die Logik, in der Geschäftsregeln und -logik implementiert sind, sowie das Datenmanagement bzw. das Object-Relational Mapping (ORM), das die Kommunikation mit der Datenbank verwaltet. Eine API fungiert als Schnittstelle zwischen dem Server und dem WEB-Client, wodurch eine effiziente Kommunikation und Datenübertragung ermöglicht wird.

## Top Level Detailed 
![Component Diagram - Detailed Detailed View](https://github.com/SE-TINF22B2/G2-Schoolify/assets/87710293/c5f36f83-d965-4971-a7df-7b3ef876f2a2)


Das vorliegende Diagramm ist eine detailliertere Ansicht im Vergleich zu dem zuvor gezeigten Diagramm. Es umfasst bereits die Grundstrukturen, nach denen unsere Anwendung unterteilt ist und die Unterkomponenten der einzelnen Hauptkomponenten.

Die detaillierte Ansicht zeigt die verschiedenen Schichten und Module unserer Architektur auf, die die Interaktionen und Abhängigkeiten zwischen den Komponenten verdeutlichen. Die Unterteilung ist nach dem Vorbild unsere [Funktionale Anforderungen](https://github.com/SE-TINF22B2/G2-Schoolify/wiki/Funktionale-Anforderungen-&-Rollen) entstanden. Diese sind größtenteils unabhängig voneinander. Funktionen die für alle Sektionen wichtig sind ist zum Beispiel die Autorisierung und Authentifizierung.

Auf der Client-Seite sind die Hauptkomponenten für die Kommunikation und die Darstellung der Daten aus den verschiedenen jeweiligen Sektionen verantwortlich. Auf der Server-Seite sind die Hauptkomponenten in die gleichen Untergruppen gegliedert wie auf der Client-Seite. Die Server-Komponenten kümmern sich um die verschiedenen Anwendungsgruppen und senden die Daten und Berechnungen zurück an die entsprechenden Schnittstellen der Client-Seite.

Durch diese detaillierte Darstellung soll eine grundlegende Vorstellung davon vermittelt werden, wie die verschiedenen Teile der Anwendung zusammenarbeiten und welche spezifischen Aufgaben sie erfüllen. 

## Sektions Architektur F.A. 
### Informationssystem
![Component Diagram - Informationssystem](https://github.com/SE-TINF22B2/G2-Schoolify/assets/87710293/40b31ff3-6bd3-4a44-8eed-e215d3601f24)
Das Informationssystem wird in 3 verschiedene Komponenten unterteilt. Kalender und News sind Funktionen die von unserem Backend und Datenbank übernommen werden. Das Wetter ist eine externe API die uns die Informationen des Wetters mitteilt. 
### Kontoverwaltung 
![Kontoverwaltung Image](https://github.com/SE-TINF22B2/G2-Schoolify/assets/87710293/69e46f21-e2e4-426c-9cf1-be645e426e64)
### Notenverwaltung
![Component Diagram - Notenverwaltung](https://github.com/SE-TINF22B2/G2-Schoolify/assets/87710293/5100b914-2620-4f43-9548-8dec0d1b49bb)
### Stundenplan
![Component Diagram - Stundenplan](https://github.com/SE-TINF22B2/G2-Schoolify/assets/87710293/9d17c03c-6dd9-4df2-8caf-482f578aefaf)
### Mensaplan
![Component Diagram - Mensaplan](https://github.com/SE-TINF22B2/G2-Schoolify/assets/87710293/1c4757f5-c325-493d-bf24-6ce0c85d1887)

