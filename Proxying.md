## Proxyfunktionen

Das Proxying ermöglicht es Charles, Anfragen zu überprüfen und zu ändern, während sie vom Client an den Server übermittelt werden, sowie die Antwort, wenn sie vom Server an den Client übermittelt wird. Folgende Proxyfunktionen bietet euch Charles an: 

### Bandwidth Throttle / Bandwidth Simulator

Charles kann verwendet werden, um die Bandbreite und Latenz Ihrer Internetverbindung anzupassen. Auf diese Weise können Sie Modembedingungen über Ihre Hochgeschwindigkeitsverbindung simulieren.

Die Bandbreite kann auf beliebige Bytes pro Sekunde gedrosselt werden. Dadurch können beliebige Verbindungsgeschwindigkeiten simuliert werden.

Die Latenz kann auch auf eine beliebige Anzahl von Millisekunden eingestellt werden. Die Latenzverzögerung simuliert die Latenz, die bei langsameren Verbindungen auftritt, d. h. die Verzögerung zwischen dem Stellen einer Anfrage und dem Empfang der Anfrage am anderen Ende

### Haltepunkte/ Breakpoint  

Diese Komponente ist sehr hilfreich beim Bauen einer Anwendung. Wenn wir eine beliebige Aufforderung als Haltepunkt markieren, wird bei der nächsten Gelegenheit, wenn Charles Proxy über diese Aufforderung geht, die Client-Eingabe angehalten und der Client aufgefordert, zum nächsten Punkt zu gehen oder abzubrechen. Dies ist vergleichbar mit der Fehlersuche im Code in Eclipse oder Android Studio.

### SSL-Proxying

Wenn ihr Charles Proxy SSL in den Einstellungen von Charles aktiviert, wie in den vorangegangenen Abschnitten beschrieben, wird diese Option aktiviert, und ihr könnt dementsprechend die SSL-Proxying-Funktion jederzeit beenden.

### Netzwerkdrosselung

Die Netzwerkdrosselung dient dazu, verschiedene Bedingungen für die Übertragungsgeschwindigkeit von Unternehmen wie 2G, 3G, 4G und WIFI nachzustellen. Man kann es auch verwenden, um veränderte Modem-Netzwerkgeschwindigkeiten nachzustellen. 

Das ist sinnvoll, wenn man verschiedene Netzwerkbedingungen testen muss und wissen will wie die Anwendung darauf reagiert. Ihr könnt die Geschwindigkeit und andere organisatorische Bedingungen mit Hilfe der Konsole über den einfachen Weg **Strg+Umschalt+T** oder durch Antippen des Proxy-Menüs => Drossel-Einstellungen ändern. 