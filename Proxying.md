## Proxyfunktionen

Das Proxying ermöglicht es Charles, Anfragen zu überprüfen und zu ändern, während sie vom Client an den Server übermittelt werden, sowie die Antwort, wenn sie vom Server an den Client übermittelt wird. Im Folgende stellen wir kurz die Proxyfunktionen vor, die Charles anbietet: 

### Bandwidth Throttle / Bandwidth Simulator

Charles kann unteranderem dafür verwendet werden, um die Bandbreite und Latenz eurer Internetverbindung anzupassen. Die Bandbreite kann auf beliebige Bytes pro Sekunde gedrosselt werden, um zu ermöglichen, dass beliebig viele Verbindungsgeschwindigkeiten simuliert werden können. Ebenso kann die Latenz auch auf eine beliebige Anzahl von Millisekunden eingestellt werden. Die Latenzverzögerung simuliert die Latenz, die bei langsameren Verbindungen auftritt, d. h. die Verzögerung zwischen dem Stellen einer Anfrage und dem Empfang der Anfrage am anderen Ende

### Breakpoints Tool

Das Breakpoint-Tool ermöglicht, dass Anforderungen und Antworten abfangen werden, bevor sie durch Charles geleitet werden. Vorteil besteht darin, ihr könnt Anfrage oder Antwort prüfen und bearbeiten und anschließend entscheiden, ob Ihr fortfahrt oder sie blockiert.

**Funktionsweise:** Wenn eine Anfrage oder Antwort einen Breakpoint auslöst, öffnet sich automatisch das Breakpoints-Fenster in Charles und kommt in den Vordergrund. Das Fenster "Breakpoints" enthält eine Liste aller Anforderungen und Antworten, die derzeit abgefangen werden. Wählt konkret eine Anfrage oder Antwort aus, um den Inhalt anzuzeigen und zu bearbeiten. Anschließend könnt Ihr entscheiden, ob Ihr den "Breakpoint" ausführt oder abbrecht.


### SSL-Proxying

Hier fungiert Charles als "Man-in-the-Middle-HTTPS-Proxy"., um die Kommunikation zwischen Webbrowser und SSL-Webserver konkret anzeigen können. Anstatt dass euer Browser das Zertifikat des Servers sieht, generiert Charles dynamisch ein Zertifikat für den Server und signiert es mit seinem eigenen Stammzertifikat.

SSL-Proxy ein- oder ausschalten könnt Ihr in den Proxy-Einstellungen.

> * Charles generiert seine eigenen SSL-Zertifikate für Seiten, die es mit einem Charles-Root-Zertifikat signiert, das speziell für eure Installation von Charles generiert wird (ab v3.10). Auf der Website findet Ihr vollständige Anleitungen für verschiedene Anwendungen und Browser, um eurem Charles Root-Zertifikat zu vertrauen. Folgt gerne diesem [Link](https://www.charlesproxy.com/documentation/using-charles/ssl-certificates/).

### Reverse-Proxy

Charles zeichnet alle Requests & Responses auf dem Reverse-Proxy auf. Ein Reverse-Proxy erstellt einen Webserver an einem lokalen Port, der Anforderungen transparent an einen Remote-Webserver weiterleitet. 

HTTP oder HTTPS/SSL: Charles kann einen Reverse-Proxy zu einem HTTP- oder HTTPS-Ziel erstellen. Für HTTP ist der Zielport wahrscheinlich 80, für HTTPS 443. Wenn Sie einen HTTPS-Reverse-Proxy erstellen, müssen Sie sich mit HTTPS mit ihm verbinden, z.B. https://localhost:60000/

### Port Forwarding

Das "Port Forwarding Tool" ermöglich das Konfigurieren jedes TCP/IP- oder UDP-Port, so dass dieses von Charles an einen entfernten Host weitergeitet werden kann. 