Übersicht
=============================
- [Top Level View](#top-level)
- [Top Level Detailed](#top-level-detailed) 
- [Sektions Architektur F.A.](#sektions-architektur-fa)
    - [Informationssystem](#informationssystem)
    - [Kontoverwaltung](#kontoverwaltung)
    - [Notenverwaltung](#notenverwaltung)

---


## Top Level 
![1](https://github.com/SE-TINF22B2/G2-Schoolify/assets/87710293/64357b79-e908-41cb-b7a8-2ebbe2830e97)
Das Top-Level Komponentendiagramm veranschaulicht die Struktur des Projektes oberflächlich. Die Struktur wird in zwei Hauptteile unterteilt: den WEB-Client und den Server. Der WEB-Client besteht aus drei Hauptkomponenten, darunter die grafische Benutzeroberfläche (GUI), die eine direkte Interaktion mit dem Benutzer ermöglicht. Der Controller fungiert als Vermittler und steuert die Kommunikation zwischen GUI und Server, während es eine externe API-Anbindung für das Anzeigen des Wetters zuständig ist und mit dem Controller zusammenarbeitet.

Auf der Serverseite befinden sich ebenfalls drei Schlüsselkomponenten: die Authentifizierungslogik, welche die Benutzeridentität überprüft, die Logik, in der Geschäftsregeln und -logik implementiert sind, sowie das Datenmanagement bzw. das Object-Relational Mapping (ORM), das die Kommunikation mit der Datenbank verwaltet. Eine API fungiert als Schnittstelle zwischen dem Server und dem WEB-Client, wodurch eine effiziente Kommunikation und Datenübertragung ermöglicht wird.

## Top Level Detailed 
![2](https://github.com/SE-TINF22B2/G2-Schoolify/assets/87710293/3098d36f-15c5-40c7-9f1e-770e44a5c252)

Der WEB-Client ist unverändert im vergleich zum Top level Diagram. Auf der Serverseite gliedern sich mehrere Unterkomponenten. 
Der Server unterteilt die anfäglichen Logikkomponenten anhand der F.A. 



## Sektions Architektur F.A. 
### Informationssystem
![Component Diagram - Informationssystem](https://github.com/SE-TINF22B2/G2-Schoolify/assets/87710293/e1eda9f7-48de-41ec-a84a-0ed10a76a067)
### Kontoverwaltung 
![Kontoverwaltung Image](https://github.com/SE-TINF22B2/G2-Schoolify/assets/87710293/69e46f21-e2e4-426c-9cf1-be645e426e64)
### Notenverwaltung
![Component Diagram - Notenverwaltung](https://github.com/SE-TINF22B2/G2-Schoolify/assets/87710293/7bf57449-429e-4270-81b9-32cdfac15be0)
