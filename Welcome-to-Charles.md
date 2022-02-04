## Was ist Charles?

Charles ist eine HTTP-Debbugging-Proxy-Serveranwendung, die plattformübergreifend verwendet werden kann. Charles ermöglicht für uns als Entwickler den kompletten HTTP- sowie SSL/HTTPS-Verkehr zwischen seinem lokalem Computer und dem World Wide Web anzuzeigen. Hierzu gehören Anfragen (Requests), Antworten (Responses) und die HTTP-Header (die die Cookies und Caching-Informationen enthalten).

**Hinweis:** Es gibt eine 30 Tage Testversion, die aber alle Features beinhaltet. Danach kostet es $50. So wie es aber im Netz gelobt wird, lohnt es sich. Verwendet Ihr die Testversion, so müsst Ihr Charles alle 30 Minuten neu starten!

Website: https://www.charlesproxy.com/

### Key Features

* SSL-Proxying

* SSL-Anfragen und -Antworten im Klartext anzeigen (Charles kann als Man-in-the-Middle für die HTTP/SSL-Kommunikation fungieren, so dass Sie den Inhalt Ihrer HTTPS-Sitzungen debuggen können). 

* Bandbreitendrosselung, um langsamere Internetverbindungen einschließlich Latenz zu simulieren (Charles simuliert Modemgeschwindigkeiten durch effektive Drosselung Ihrer Bandbreite und Einführung von Latenz, so dass Sie eine gesamte Website wie ein Modembenutzer erleben können (Bandbreitensimulator)) 

* Wiederholung von Anfragen, um Backend-Änderungen zu testen 

* Bearbeiten von Anfragen, um verschiedene Eingaben zu testen 

* Haltepunkte zum Abfangen und Bearbeiten von Anfragen oder Antworten

### Installation und Webkonfiguration

1. [Download Charles](https://www.charlesproxy.com/latest-release/download.do)
2. Betriebssystem auswählen
3. Installer folgen

Auch hier einige Hinweise: 

* Wenn ihr Windows Systeme nutzt (IE oder Edge) funktioniert Charles automatisch.

* Nutzt ihr IOS (Safari) dann müsst ihr nach dem Download Charles autorisieren.

* Für Firefox gibt es eine Extension.

**Die Konfiguration für Mobile Geräte ist etwas aufwendiger! Hierfür müsst ihr z.B. für Android die folgenden Schritte ablaufen.**

1. Klicken Sie auf das Symbol Einstellungen. 
2. Klicken Sie auf Wi-Fi 
3. Tippen Sie lange auf den Namen des zugehörigen Netzwerks. Es wird ein Menü mit Alternativen zum Ändern der Netzwerkeinstellungen angezeigt. 
4. Klicken Sie auf Netzwerk modifizieren. 
5. Markieren Sie das Feld Erweiterte Optionen und drücken Sie die Eingabetaste. 
6. Ändern Sie den Proxy von Kein auf Manuell 
7. Geben Sie im Feld Proxy-Hostname die IP-Adresse des Rechners ein, auf dem Charles läuft. 
8. Geben Sie die Portnummer von Charles als Proxy-Port ein (in der Regel 8888).

Quelle: https://ideausher.com/blog/beginners-guide-to-charles-proxy/

### Dokumentation

Dieser [Link](https://www.charlesproxy.com/documentation/) führt euch direkt zur Dokumentation.