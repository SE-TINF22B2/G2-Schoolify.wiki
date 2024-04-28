## 0. Rollen
Viele Aspekte der Anwendung basieren auf einem rollenbasierten Konzept. Dieses Rollen teilen sich wie folgt auf:
1. Admin
2. Schüler
3. Lehrer

Die **Admin**-Rolle bezieht sich auf alle administrativen Aufgaben, die nicht von der direkten Zielgruppe bearbeitet werden. Beispiele hierfür sind das Hinzufügen von Daten oder Accounts. 
Die **Schüler**- und **Lehrer**-Rolle bezieht sich jeweils auf eine der Hauptnutzergruppen. Da Schoolify eine Anwendung zur besseren schulischen Organisation ist, sind diese Rollen relativ selbsterklärend. Diese Rollen werden je für Schüler oder Lehrer spezifische Funktionen genutzt.

In den weiteren Dokumenten werden diese Rollendefinitionen als Grundlage verwendet.

## 1. Informationssystem
### Termine und aktuelle Nachrichten der Schule   
Die Anwendung soll Schülern und Lehrern die Möglichkeit bieten sich über aktuelle Ereignisse und Termine zu informieren.
Ein Punkt davon ist, dass Schüler und Lehrer sehen können, welche **Termine** anstehen und wann. Das sowohl in einer Kalenderansicht, als auch in einer chronologisch sortieren Übersicht. 
Die Termine sollen beispielsweise folgendes beinhalten: 
- Ferienanfang und Ende 
- Wichtige Schulereignisse (z.B Verabschiedungen oder Schulfeiern)

Ein weiterer Punkt ist das Anzeigen aktueller Nachrichten. Schüler und Lehrer sollen diese in Kurzform auf ihrer Startseite sehen können und bei Interesse den gesamten Artikel lesen können. Zudem sollen Admins die Möglichkeit haben neue Nachrichtenartikel zu verfassen und ggf. mit Bildern für alle zu posten.

Außerdem soll die Anwendung Benachrichtigungen an Schüler und Lehrer versenden. 
Die Benachrichtigungen sollen Schüler an wichtige Termine wie Klausuren erinnern oder ihnen mitteilen, dass der Lehrer diese korrigiert hat. 
Lehrer hingegen sollen zum Beispiel daran erinnert werden, dass sie Klausuren korrigieren müssen.
<details>
    <summary>Mockup</summary>
    <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/115155185/16265c8b-46f0-4f41-b310-7eaee362f8a3"  alt="image.png"/>
    <details>
         <summary>Mobile Mockups</summary>
         <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/78653138/9411d46c-222f-4682-85bc-3b4cf39d7584" alt ="image.png"/>
         <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/78653138/8477c33a-bda0-4643-a33c-13a1959ed488" alt ="image.png"/>
    </details>

</details>

### Wetterdienst
Die Anwendung soll Schülern und Lehrern die Möglichkeit bieten das aktuelle Wetter und das Wetter der nächsten Tage anzeigen zu lassen. 
Somit können sie sich entsprechend vorbereiten und entscheiden, wie sie zur Schule kommen und was anziehen. 
<details>
    <summary>Mockup</summary>
    <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/74531172/2cd82889-1d94-421e-b3d9-c8bcc9efe523"  alt="image.png"/>
</details>

## 2. Stundenplan
Der Stundenplan soll Schülern und Lehrern die Möglichkeit bieten alle ihre Schulstunden eines Tages sehen zu können. Dabei soll die Möglichkeit bestehen, zwischen einer eigenen Wochenansicht und einer Tagesansicht auf der Übersichtsseite zu wechseln. 
Zudem wird in der Wochenansicht der Raum und der Lehrer der jeweiligen Stunde angezeigt. 
<details>
    <summary>Mockup</summary>
    <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/115155185/12cfcab3-4ecf-4f25-b435-a6ecba176f96"  alt="image.png"/>
    <details>
         <summary>Mobile Mockups</summary>
         <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/78653138/77a0bad4-3e75-4e4e-aa46-b3c25e9210fe" alt ="image.png"/>
         <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/78653138/368dac53-bb8b-4622-9b2f-e1afeb837fe7" alt ="image.png"/>
    </details>
</details>

Die Schulleitung (Admin) kann den Stundenplan eintragen. Das heißt es können Stunden, die sich wöchentlich wiederholen, sowohl einer Klasse als auch einem Lehrer und Raum zugeordnet und von der Schulleitung eingetragen werden.
Falls eine Lehrkraft krank oder verhindert ist, soll die Anwendung so in Kombination mit der **Abwesenheitsverwaltung** die Möglichkeit bieten, Stundenausfälle, Vertretungen oder andere Änderungen schnell einzutragen und anzuzeigen, um so Schüler auf dem aktuellsten Stand zu halten. 

## 3. Mensaplan 
Der Mensaplan soll Schülern und Lehrern die Möglichkeit geben sich über die angebotenen Gerichte der Schulmensa zu informieren. Dabei sollen verschiedene Kategorien zur Verfügung stehen, Gerichte mit Schweinefleisch, Rindfleisch oder Fisch und vegetarische oder vegane Gerichte. Die Gerichte werden in einer Wochenansicht bereitgestellt und es kann zwischen der aktuellen und der nächsten Woche gewechselt werden.
<details>
    <summary>Mockup</summary>
    <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/115155185/cd1e207c-5c78-40ba-ba31-619081a9c4ff"  alt="image.png"/>
    <details>
         <summary>Mobile Mockups</summary>
         <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/78653138/2530cf9c-f0f2-4464-899f-165dec69148b" alt ="image.png"/>
    </details>
</details>

Zudem soll die Anwendung eine Eingabemaske für Admins bieten, um die Gerichte eintragen und ändern zu können. Dafür sollen die Details zum Gericht angegeben werden können, wie der Titel, eine Beschreibung, Allergene, die Kategorie, der Preis und ein Bild. Zudem soll das Gericht einem bestimmten Tag zugeordnet werden können.

## 4. Notenverwaltung
Die Anwendung soll Schülern die Möglichkeiten bieten alle Noten in ihren Fächern in Form einer Leistungsübersicht einsehen zu können. 
Um einen Überblick über alle Noten zu erlangen, kann ein Schüler auf einen Blick alle Fächer mit Durchschnittsnote sehen. Um dann im Detail die Noten der einzelnen Arbeiten und Prüfungsleistungen einsehen zu können, kann der Schüler auf eines der Fächer klicken. 
<details>
    <summary>Mockup</summary>
    <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/115155185/d67f909e-9a48-4940-823e-6758a14e0934"  alt="image.png"/>
    <details>
         <summary>Mobile Mockups</summary>
         <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/78653138/ecaa1e0a-83b6-4ffd-abff-ca8aea35e659" alt ="image.png"/>
    </details>
</details>

Die Anwendung soll Lehrkräften ermöglichen über eine Eingabemaske die Noten ihrer Schüler in eine Leistungsübersicht einzutragen. Dafür sollen sie den Schüler und das Fach auswählen, um dann für eine Prüfungsleistung den konkreten Notenwert eintragen zu können. 
Außerdem sollen Lehrer eine Übersicht über den Korrekturstatus ihrer Prüfungsleistungen erhalten, indem eine Liste alle aktuellen Leistungen mit ihrem aktuellen Zustand (Ausstehend, In Bearbeitung, Fertig) anzeigt.
<details>
    <summary>Mockup</summary>
    <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/115155185/51368657-7470-412a-a97c-0f60c80ee266"  alt="image.png"/>
    <IMG src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/115155185/5348b72c-8dac-441a-a012-78181849cbd1"  alt="image.png"/>
</details>

Des Weiteren soll die Notenverwaltung Klassen- und Fachlehrern die Möglichkeit bieten die Noten ihrer Schüler einsehen zu können. Fachlehrer sollen dabei nur die Noten der Schüler in Fächern einsehen können, in denen sie die Schüler selbst unterrichten. Dafür sollen sie sich jeweils eine Liste mit den einzelnen Noten anzeigen lassen können

## 5. Abwesenheitsverwaltung
Die Anwendung soll Schülern und Lehrkräften die Möglichkeiten bieten ihre Abwesenheit einzutragen und der Schule automatisch zu melden. 
Dafür soll es eine Eingabemaske geben, über welche Schüler und Lehrkräfte den Grund ihrer Abwesenheit, die Abwesenheitsdauer und bei Bedarf eine zusätzliche Nachricht eintragen können. Diese Meldung soll direkt an die Admins übermittelt werden.

<details>
    <summary>Mockup</summary>
    <img width="920" alt="Screenshot 2024-04-03 at 21 35 03" src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/115155205/50f5c4d5-9df7-4174-bae1-761f33e24751">
</details>

Zudem soll die Anwendung Lehrern und Admins die Möglichkeit bieten sich die Abwesenheitsmeldungen anzuzeigen. Lehrer sollen dabei die abgemeldeten Schüler für ihre jeweiligen Stunden einsehen können. Admins hingegen sollen alle abgemeldeten Lehrer und Schüler angezeigt bekommen können.

## 6. Kontoverwaltung
Die Anwendung soll Schülern, Lehrern und Admins die Möglichkeit bieten sich an- und abmelden zu können. Dafür soll es eine Eingabemaske zur Anmeldung geben, über welche sich Schüler, Lehrer und Admins mit bereitgestellten Zugangsdaten einloggen können. Zudem soll es ein Button zum Abmelden geben.
<details>
    <summary>Mockup</summary>
<img width="909" alt="Screenshot 2024-04-10 at 12 29 21" src="https://github.com/SE-TINF22B2/G2-Schoolify/assets/115155205/1a78cb74-4304-4609-ad4a-dae051fb1cf1">
</details>

Die Anwendung soll außerdem Admins die Möglichkeit bieten neue Accounts für Schüler und Lehrer zu erstellen oder überflüssige Accounts zu löschen. Dafür sollen Schüler und Lehrer im System gespeichert und Zugangsdaten für ihre Accounts generiert werden können.

Darüberhinaus soll eine Einstellungsseite den Schülern, Lehrern und Admin die Möglichkeit bieten ihre persönliche Daten zu verwalten und Präferenzen für die Website auszuwählen.

<details>
    <summary>Mockup</summary>
    
![Screenshot 2024-04-25 at 17 44 10](https://github.com/SE-TINF22B2/G2-Schoolify/assets/115155205/03b33877-1b1d-45d0-80c8-33a84b422d8e)

</details>