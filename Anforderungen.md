# Big Picture
## Übersicht
**Schoolify** ist ein Web-basierter Schulplaner, der das Problem der mangelnden Organisation im schulischen Alltag löst. Viele Schüler und Lehrer haben Schwierigkeiten, den Überblick über Stundenpläne, Noten, Hausaufgaben und Prüfungstermine zu behalten. Dies führt oft zu Stress, Fehlern und ineffizienter Nutzung von Ressourcen.

Schüler erhalten durch **Schoolify** eine benutzerfreundliche Plattform zur besseren Organisation ihres schulischen Lebens. Sie können ihren Schulalltag strukturieren und verlieren weniger Zeit durch aufwendiges Suchen nach Informationen. Gleichzeitig haben Lehrer die Möglichkeit, den Fortschritt der Schüler zu verfolgen und den Unterricht besser zu organisieren. 
Dieser innovative Schulplaner fördert eine effiziente Planung und schafft somit eine optimale Lernumgebung für alle Beteiligten.
Zentral soll die Lösung folgende Funktionen enthalten: 

1. **Informationssystem**: Termine, aktuelle Nachrichten der Schule, Kartendienst (Google Maps API), Öffnungszeiten und Telefonnummern
2. **Studenplan**
3. **Mensaplan**
4. **Leistungsübersicht** 
5. **Abwesenheitsverwaltung**

Insgesamt trägt Schoolify also dazu bei, den schulischen Alltag für Schüler und Lehrer stressfreier und effizienter zu gestalten.

Diese Dokumentation dient der klaren Definition von Erwartungen an die Anwendung. Die Struktur ist so aufgebaut, dass es eine klare Darstellung der Ziele und Anforderungen bietet. Die nachfolgende Dokumentation dient als Grundlage für die folgenden Design- und Entwicklungsphasen, um anhand der hier definierten Anforderungen stets auf die angesetzten Ziele hinzuarbeiten.

## Ziele

Unser Projekt, **Schoolify**, verfolgt verschiedene Ziele. Grundsätzlich möchten wir eine Web-Anwendung mit verschiedenen Ansichten der einzelnen Personengruppen einer Schule entwickeln. Wichtig dabei ist vor allem einen grundlegenden Überblick über die Schule und den Schulalltag zu geben. Dazu gehört zum Beispiel das Darstellen des Stundenplans, Mensaplans oder die Veröffentlichung von News. Als externe API möchten wir Google Maps integrieren, damit Schüler über die Webseite ihren Schulweg sofort angezeigt bekommen und nicht selbstständig auf Google Maps nachschauen müssen.

Kurz zusammengefasst umfasst das Projekt folgende Ziele:
1. **Effiziente Schulorganisation**: Schoolify bietet Schülern und Lehrern eine benutzerfreundliche Plattform zur Organisation des Schulalltags, einschließlich Stundenplänen, Mensaplänen, Notenverwaltung, Klassenbuch und Prüfungsterminen.

2. **Zeitersparnis**: Schüler verbringen weniger Zeit mit dem Suchen nach Informationen und mehr Zeit mit dem Lernen. Lehrer optimieren ihre Terminplanung und die Kommunikation mit Schülern und Eltern.

3. **Integration von Google Maps**: Schoolify integriert die Google Maps-API, um Schülern den Schulweg zu erleichtern, indem es und den kürzesten Weg zur Schule anzeigt.

4. **Lernen in der Praxis**: Als angehende Entwickler möchten wir uns natürlich auch in die richtige "Arbeitswelt" reinversetzen und wichtige Lektionen für den Bereich Softwareentwicklung lernen. Dabei wollen wir uns als Team gegenseitig unterstützen und somit alle Stärken vereinen und Schwächen gegenseitig ausbessern.


## Wichtige Merkmale
Neben den Zielen sind zudem folgende Punkte wichtige Merkmale des Projektes:
1. **Benutzerfreundliche Oberfläche**: Eine intuitive Plattform, die leicht zugänglich ist und sowohl von Schülern als auch Lehrern einfach genutzt werden kann.
2. **Personalisierte Ansichten**: Schoolify bietet verschiedene Ansichten, je nach Nutzerrolle, um relevante Informationen anzuzeigen.
3. **Organisations-Tools**: Kalender, Klassenbuchverwaltung und Erinnerungen, um die Planung und Organisation zu unterstützen.
4. **Benachrichtigungen und Erinnerungen**: Schoolify wird Benutzer mit wichtigen Benachrichtigungen und Erinnerungen über anstehende Aufgaben, Prüfungen und Veranstaltungen unterstützen, um sicherzustellen, dass nichts übersehen wird.


## Zusammenfassung
Schoolify ist mehr als nur ein Schulplaner. Es ist eine Plattform, die Schülern und Lehrern hilft, ihren schulischen Alltag besser zu organisieren, Zeit zu sparen und Stress zu reduzieren. Mit Funktionen wie Google Maps-Integration und Organisationstools schaffen wir eine moderne, vernetzte Lernumgebung. Gleichzeitig lernen wir als Entwickler-Team wertvolle Lektionen und entwickeln uns weiter. Schoolify - die Zukunft der schulischen Organisation.
# Funktionale Anforderungen

### Informationssystem
**Termine und aktuelle Nachrichten der Schule**   
Die Anwendung soll Schülern und Lehrern die Möglichkeit bieten sich über aktuelle Ereignisse und Termine zu informieren.
Ein Punkt davon ist, dass Schüler sehen können, welche **Termine** anstehen und wann. Das sowohl in einer Kalenderansicht, als auch in einer chronologisch sortieren Übersicht. 
Die Termine sollen beispielsweise folgendes beinhalten: 
- Ferienanfang und Ende 
- Wichtige Schulereignisse (z.B Verabschiedungen oder Schulfeiern)

Ein weiterer Punkt ist das Anzeigen aktueller Nachrichten. Schüler und Lehrer sollen diese in Kurzform auf ihrer Startseite sehen können und bei Interesse den gesamten Artikel lesen können. Zudem sollen Admins die Möglichkeit haben neue Nachrichtenartikel zu verfassen und ggf. mit Bildern für alle zu posten.

**Kartendienst, Öffnungszeiten und Telefonnummern**  
Die Anwendung soll Schülern und Lehrern die Möglichkeit bieten die Route zur Schule oder zum Ort wichtiger schulischer Termine (z.B. Abiball) berechnen zu lassen. Zudem soll die Anwendung die Möglichkeit fähig sein Öffnungszeiten und die Telefonnummern des Sekretariates anzuzeigen. 
Diese Informationen sollen auf der Detailseite der Schule zu finden sein.

### Stundenplan
Der Stundenplan soll Schülern die Möglichkeit bieten alle ihre Schulstunden eines Tages sehen zu können. Dabei soll die Möglichkeit bestehen, zwischen einer Wochen- und Monatsansicht zu wechseln. 
Zudem wird in der Wochenansicht der Raum und der Lehrer der jeweiligen Stunde angezeigt. 

Die Schulleitung kann den Stundenplan eintragen. Das heißt es können Stunden, die sich wöchentlich wiederholen, sowohl einer Klasse als auch einem Lehrer und Raum zugeordnet und von der Schulleitung eingetragen werden.
Falls eine Lehrkraft krank oder verhindert ist, soll die Anwendung so in Kombination mit der **Abwesenheitsverwaltung** die Möglichkeit bieten, Stundenausfälle, Vertretungen oder andere Änderungen schnell einzutragen und anzuzeigen, um so Schüler auf dem aktuellsten Stand zu halten. 

### Mensaplan 
Das Mensaplan soll Schülern die Möglichkeit geben sich über die angebotenen Gerichte der Schulmensa zu informieren. Dabei sollen zwei Kategorien zu Verfügung stehen, Fleisch Gerichte und vegetarische Gerichte. Die Gerichte werden in einer Wochenansicht bereitgestellt und es kann zwischen der aktuellen und der nächsten Woche gewechselt werden.

Zudem bietet die Anwendung eine Eingabemaske für das Mensapersonal, um die Gerichte eintragen und ändern zu können. Dafür kann das Gericht, ein Bild, die Kategorie (Fleisch oder vegetarisch) und der Tag ausgewählt werden. 

### Leistungsübersicht
Die Anwendung soll Schülern die Möglichkeiten bieten alle Noten in den ihren entsprechenden Fächern einsehen zu können. 
Um einen Überblick über alle Noten zu erlangen, kann ein Schüler auf einen Blick alle Fächer mit Durchschnittsnote sehen. Um dann im Detail die Noten der einzelnen Arbeiten und Prüfungsleistungen einsehen zu können, kann der Schüler auf eines der Fächer klicken. 

Lehrer sollen über eine Eingabemaske die Note eintragen können, indem sie den Schüler und das Fach auswählen, um dann für eine Prüfungsleistung den Notenwert einzutragen. 




# Nicht funktionale Anforderungen

### Sichere Speicherung und Übertragung der Daten
Die Anwendung soll Schülern und Lehrern die Möglichkeit geben ihre Daten sicher aufrufen und eintragen zu können, ohne, dass fremde diese einlesen können. 
Zum einen sollen Schüler die Gewissheit haben, dass ihre Noten nur von Ihnen selbst und dem Lehrer einsehbar sind. Zum anderen müssen Lehrer sich sicher sein können, dass die Noten die sie eintragen zur dem entsprechendem Schüler sichtbar sind. 
Um dies zu realisieren, nutzen wir die Folgenden Konzepte: 
* **Rollenbasierte Zugriffskontrolle: ** Dadurch können wir für jede Rolle (Lehrer, Schüler, Admin) festlegen, welche Zugriffsrechte diese jeweils haben. Die Rolle wird den Benutzern zugeordnet, so kann sicher festgelegt werden, welche Rechte ein Entsprechender Nutzer hat
* **Verschlüsselte Übertragung an die Server**: Die Daten sollen verschlüsselt übertragen an den Server übertragen werden, sodass diese nicht von anderen Personen abgefangen werden können. 
* ***Sichere Speicherung auf der Datenbank**: Die Datenbank muss geschützt sein vor Zugriffen Fremder mithilfe eines Passwords. Zudem sollen Passwörter nur verschlüsselt gespeichert werden.


### Benutzerfreundlich
Die Anwendung soll allen Nutzern die Möglichkeit geben Informationen möglichst schnell und von überall abrufen zu können. 
Dafür werden Folgenden Funktionalitäten bereitgestellt:
* **Übersichtliches Design: ** Die Anwendung soll möglichst intuitiv bedienbar sein.
* **wichtige Informationen auf einen Blick: ** Die Startseite soll einen Überblick über alles Wichtige des Tages liefern.
* **Responsive Design** Die Anwendung soll für Schüler sowohl auf dem Handy als auch auf dem PC bedienbar sein. Die Seiten passen sich dementsprechend an, um immer eine gute Benutzererfahrung gewährleisten zu können.  