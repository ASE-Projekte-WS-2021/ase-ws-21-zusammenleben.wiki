## Was ist Charles?

Charles ist eine HTTP-Debbugging-Proxy-Serveranwendung, die plattformübergreifend verwendet werden kann. Charles ermöglicht für uns als Entwickler den kompletten HTTP- sowie SSL/HTTPS-Verkehr zwischen seinem lokalem Computer und dem Internet anzuzeigen. Hierzu gehören Anfragen, Antworten und die HTTP-Header (die die Cookies und Caching-Informationen enthalten).

Hinweis: Es gibt eine 30 Tage Testversion, die aber alle Features beinhaltet. Danach kostet es $50. So wie es aber im Netz gelobt wird, lohnt es sich.

Website: https://www.charlesproxy.com/

### Key Features:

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

***

# Erste Schritte

***

## Aktivierung von Charles Proxy SSL

***


Charles SSL Proxying ermöglicht es, eine bestimmte Anfrage eures Servers zu lesen. Die Schritte dafür sind folgende:

Identifiziert den Menüpunkt Proxy und wählt SSL-Proxy-Einstellungen.
Klickt auf die Schaltfläche **Hinzufügen**, und fügen Sie in der Auswahl des Bereichs **Bearbeiten** _*_ im Feld **Host** und _443_ im Feld **Port** hinzu. Hier bedeutet *, dass der Charles Proxy jede URL entschlüsseln wird.
So können Sie alle Daten lesen, die aus allen Anfragen und Antworten stammen.

***

## Traffic Ansicht

***

Charles startet sobald ihr es aufruft euren http Traffic zu lesen und aufzulisten. Ihr habt zwei verschiedene Ansichten: Structure, in der alle Anfragen angezeigt werden und Sequence, in der ihr nach bestimmten Anfragen suchen könnt und die Reihenfolge der Anfragen wird aufgelistet.


***

# Feature Liste

***


## #1 Clear Button/ Löschen 

Wenn ihr auf diese Schaltfläche klickt, wird die Session gelöscht, und ihr könnt ab diesem Zeitpunkt eine neue Session beginnen.
Das ist sinnvoll, wenn ihr viele Anfragen aufgelistet habt aber nun euch auf eine bestimmte konzentrieren wollt.

## #2 Stopp/Start-Taste

Nach dem Aufrufen des Tools wird diese Schaltfläche automatisch aktiviert. Ihr könnt auf diese Button tippen, wenn ihr die Protokollkonten stoppen möchtet. 

## #3 SSL-Proxying

Wenn ihr Charles Proxy SSL in den Einstellungen von Charles aktiviert, wie in den vorangegangenen Abschnitten beschrieben, wird diese Option aktiviert, und ihr könnt dementsprechend die SSL-Proxying-Funktion jederzeit beenden.

## #4 Netzwerkdrosselung

Die Netzwerkdrosselung dient dazu, verschiedene Bedingungen für die Übertragungsgeschwindigkeit von Unternehmen wie 2G, 3G, 4G und WIFI nachzustellen. Man kann es auch verwenden, um veränderte Modem-Netzwerkgeschwindigkeiten nachzustellen. 

Das ist sinnvoll, wenn man verschiedene Netzwerkbedingungen testen muss und wissen will wie die Anwendung darauf reagiert. Ihr könnt die Geschwindigkeit und andere organisatorische Bedingungen mit Hilfe der Konsole über den einfachen Weg **Strg+Umschalt+T** oder durch Antippen des Proxy-Menüs => Drossel-Einstellungen ändern. 

## #5 Haltepunkte/ Breakpoint  

Diese Komponente ist sehr hilfreich beim Bauen einer Anwendung. Wenn wir eine beliebige Aufforderung als Haltepunkt markieren, wird bei der nächsten Gelegenheit, wenn Charles Proxy über diese Aufforderung geht, die Client-Eingabe angehalten und der Client aufgefordert, zum nächsten Punkt zu gehen oder abzubrechen. Dies ist vergleichbar mit der Fehlersuche im Code in Eclipse oder Android Studio.

## #6 Compose

Hiermit können wir jede Anfrage ändern und die geänderte Aufforderung senden. Grenzen können beliebig geändert/hinzugefügt werden und die Ergebnisse für geänderte Aufforderungen abgerufen werden. 

## #7 Wiederholungstaste

Mit dieser Schaltfläche kann eine bestimmte Aufforderung wiederholt werden. Beim Klick auf diesen Button, wird die Aufforderung im Manager noch einmal gesendet. Dieses Element ist praktisch, wenn eine Aufforderung wiederholt werden muss, ohne die Aktivität noch einmal ausführen zu müssen. 

## #8 Validieren

Die Validierungsfunktion in Charles Proxy dient dazu, die ausgewählten Aufrufe oder Reaktionen zu genehmigen. Beim Klicken darauf, wird eine weitere Registerkarte im Supervisor geöffnet, in der die Genehmigungsergebnisse eingesehen werden können. 

## #9 Lizenzkauf 

Dieser Haken wird verwendet, um die Genehmigung zu kaufen, sobald die 30 Tage Testphase abgeschlossen ist.

## #10 Werkzeuge 

Dieses Segment enthält verschiedene Apparate/Tools, die bei der Untersuchung des Datenverkehrs helfen. 

## #11 Einstellungen

Das Einstellungsmenü enthält Einstellungen für die Zugriffskontrolle, Proxy-Einstellungen, Aufzeichnungseinstellungen, Voreinstellungen usw.
