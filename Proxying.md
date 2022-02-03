## Proxyfunktionen

Das Proxying ermöglicht es Charles, Anfragen zu überprüfen und zu ändern, während sie vom Client an den Server übermittelt werden, sowie die Antwort, wenn sie vom Server an den Client übermittelt wird. Im Folgende stellen wir kurz die Proxyfunktionen vor, die Charles anbietet: 

### Bandwidth Throttle / Bandwidth Simulator

Charles kann unteranderem dafür verwendet werden, um die Bandbreite und Latenz eurer Internetverbindung anzupassen. Die Bandbreite kann auf beliebige Bytes pro Sekunde gedrosselt werden, um zu ermöglichen, dass beliebig viele Verbindungsgeschwindigkeiten simuliert werden können. Ebenso kann die Latenz auch auf eine beliebige Anzahl von Millisekunden eingestellt werden. Die Latenzverzögerung simuliert die Latenz, die bei langsameren Verbindungen auftritt, d. h. die Verzögerung zwischen dem Stellen einer Anfrage und dem Empfang der Anfrage am anderen Ende

### Breakpoints Tool

Das Breakpoint-Tool ermöglicht, dass Anforderungen und Antworten abfangen werden, bevor sie durch Charles geleitet werden. Vorteil besteht darin, ihr könnt Anfrage oder Antwort prüfen und bearbeiten und anschließend entscheiden, ob Ihr fortfahrt oder sie blockiert.

**Funktionsweise:** Wenn eine Anfrage oder Antwort einen Breakpoint auslöst, öffnet sich automatisch das Breakpoints-Fenster in Charles und kommt in den Vordergrund. Das Fenster "Breakpoints" enthält eine Liste aller Anforderungen und Antworten, die derzeit abgefangen werden. Wählt konkret eine Anfrage oder Antwort aus, um den Inhalt anzuzeigen und zu bearbeiten. Anschließend könnt Ihr entscheiden, ob Ihr den "Breakpoint" ausführt oder abbrecht.


### SSL-Proxying

### Reverse-Proxy

Charles zeichnet alle Requests & Responses auf dem Reverse-Proxy auf. Ein Reverse-Proxy erstellt einen Webserver an einem lokalen Port, der Anforderungen transparent an einen Remote-Webserver weiterleitet. 

Ein Reverse-Proxy ist nützlich, wenn Sie eine Clientanwendung haben, die die Verwendung eines HTTP-Proxys nicht unterstützt, oder wenn Sie vermeiden möchten, sie für die Verwendung eines Proxys zu konfigurieren. Erstellen Sie einen Reverse-Proxy zum ursprünglichen Ziel-Webserver und verbinden Sie dann die Client-Anwendung mit dem lokalen Port. Der Reverse-Proxy ist für die Client-Anwendung transparent und ermöglicht es Ihnen, den Datenverkehr in Charles anzuzeigen, wo Sie dies zuvor möglicherweise nicht konnten.

HTTP oder HTTPS/SSL
Charles kann einen Reverse-Proxy zu einem HTTP- oder HTTPS-Ziel erstellen. Für HTTP ist der Zielport wahrscheinlich 80, für HTTPS 443. Wenn Sie einen HTTPS-Reverse-Proxy erstellen, müssen Sie sich mit HTTPS mit ihm verbinden, z. https://localhost:60000/

### Port Forwarding

Das "Port Forwarding Tool" ermöglich das Konfigurieren jedes TCP/IP- oder UDP-Port, so dass dieses von Charles an einen entfernten Host weitergeitet werden kann. 