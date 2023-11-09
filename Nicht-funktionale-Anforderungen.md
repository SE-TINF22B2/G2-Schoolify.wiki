### Sichere Speicherung und Übertragung der Daten
Die Anwendung soll Schülern und Lehrern die Möglichkeit geben ihre Daten sicher aufrufen und eintragen zu können, ohne, dass fremde diese einlesen können. 
Zum einen sollen Schüler die Gewissheit haben, dass ihre Noten nur von Ihnen selbst und dem Lehrer einsehbar sind. Zum anderen müssen Lehrer sich sicher sein können, dass die Noten die sie eintragen zur dem entsprechendem Schüler sichtbar sind. 
Um dies zu realisieren, nutzen wir die Folgenden Konzepte: 
* **Rollenbasierte Zugriffskontrolle:** Dadurch können wir für jede Rolle (Lehrer, Schüler, Admin) festlegen, welche Zugriffsrechte diese jeweils haben. Die Rolle wird den Benutzern zugeordnet, so kann sicher festgelegt werden, welche Rechte ein Entsprechender Nutzer hat
* **Verschlüsselte Übertragung an die Server**: Die Daten sollen verschlüsselt übertragen an den Server übertragen werden, sodass diese nicht von anderen Personen abgefangen werden können. 
* **Sichere Speicherung auf der Datenbank**: Die Datenbank muss geschützt sein vor Zugriffen Fremder mithilfe eines Passwords. Zudem sollen Passwörter nur verschlüsselt gespeichert werden.


### Benutzerfreundlich
Die Anwendung soll allen Nutzern die Möglichkeit geben Informationen möglichst schnell und von überall abrufen zu können. 
Dafür werden Folgenden Funktionalitäten bereitgestellt:
* **Übersichtliches Design:** Die Anwendung soll möglichst intuitiv bedienbar sein.
* **wichtige Informationen auf einen Blick:** Die Startseite soll einen Überblick über alles Wichtige des Tages liefern.
* **Responsive Design:** Die Anwendung soll für Schüler sowohl auf dem Handy als auch auf dem PC bedienbar sein. Die Seiten passen sich dementsprechend an, um immer eine gute Benutzererfahrung gewährleisten zu können.  