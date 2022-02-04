## Use Cases

Anhand von drei Anwendungsbeispielen wollen wir euch die Verwendung von Charles verdeutlichen. Für die Anwendungsfälle verwenden wir die bereitgestellte API: [https://mensa.software-engineering.education/mensa/uni/mo](https://mensa.software-engineering.education/mensa/uni/mo)

### 1. Map Local

Mit "_Map Local_" könnt Ihr beliebige lokale Dateien so verwenden, als wären diese beispielsweise Teil einer Remote-Website. Eure lokale Datei könnt lokal entwickeln und testen, als wäre sie live. Der Inhalt der lokalen Datei wird an den Client zurückgegeben, als wäre es die normale entfernte Antwort.

![](https://github.com/ASE-Projekte-WS-2021/ase-ws-21-zusammenleben/blob/development/imagesforwiki/MapLocal1.PNG)

* Rechtsklick -> Wählt im Menü "_Map Local_"

![](https://github.com/ASE-Projekte-WS-2021/ase-ws-21-zusammenleben/blob/development/imagesforwiki/MapLocal2.PNG)

* Wählt über "Choose" euere lokale Datei aus. Wenn die API neu geladen wir, öffnen sich die Inhalte eurer ausgewählten Datei.
* Aktualisiert die API. Charles öffnet euch sofort das "_Breakpoint-Menü_"

### 2. Map Remote

Mit "_Map Remote_" ändert Ihr den Anforderungsstandort gemäß den konfigurierten Zuordnungen, sodass die Antwort transparent vom neuen Standort aus bereitgestellt wird, als wäre dies die ursprüngliche Anforderung.

![](https://github.com/ASE-Projekte-WS-2021/ase-ws-21-zusammenleben/blob/development/imagesforwiki/MapLocal1.PNG)

* Rechtsklick -> Wählt im Menü "_Map Remote_"

![](https://github.com/ASE-Projekte-WS-2021/ase-ws-21-zusammenleben/blob/development/imagesforwiki/MapRemote2.PNG)

* Füllt im Bereich "_Map to_" die notwendigen Informationen aus. Fügt bei "_Host_" die entsprechende URL der Website ein. Wenn die API neu geladen wir, öffnen sich die entsprechenden Website.

### 3. Breakpoints

![](https://github.com/ASE-Projekte-WS-2021/ase-ws-21-zusammenleben/blob/development/imagesforwiki/MapLocal1.PNG)

* Rechtsklick -> Wählt im Menü "_Breakpoints_"
* Aktualisiert die API. Charles öffnet euch sofort das "_Breakpoint-Menü_"

![](https://github.com/ASE-Projekte-WS-2021/ase-ws-21-zusammenleben/blob/development/imagesforwiki/Breakpoints.PNG)

* Klickt Rechts unter auf "Execute"

![](https://github.com/ASE-Projekte-WS-2021/ase-ws-21-zusammenleben/blob/development/imagesforwiki/Breakpoints2.PNG)

* Nun wählt den Reiter "_Edit Request_". Hier könnt Ihr den Inhalt der API direkt bearbeiten und nochmals mit "_Execute_" ausführen. Der geändert Inhalt wird euch nun in der API angezeigt.