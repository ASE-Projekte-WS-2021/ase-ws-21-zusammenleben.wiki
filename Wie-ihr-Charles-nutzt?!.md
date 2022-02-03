# Erste Schritte

Wenn ihr Charles öffnet sollte euch dieses Interface erscheinen: 

![](https://www.charlesproxy.com/assets/sm/upload/e8/jh/mj/ox/charles-windows.png?k=2859e547c4)

Quelle: https://www.charlesproxy.com/assets/sm/upload/e8/jh/mj/ox/charles-windows.png?k=2859e547c4

* Das Sessionfenster auf der linken Seite zeigt euch eure aufgezeichneten Informationen. Das Sessionfenster kann in der Strukturansicht und Sequenzansicht angezeigt werden. Im Menü über File könnt ihr neu Session hinzufügen, löschen, speichern, etc. 
* "Recording" ist die primäre Funktion von Charles. Anfragen und Antworten (Requests & Responses) werden in der aktuellen Session aufgezeichnet.
* Requests & Responses bilden die grundlegenden Elemente die in Charles aufgezeichnet werden. Anfrage vom Computer an den Server und der Antwort vom Server
> * Anfragen (Requests) werden im Sitzungsfenster angezeigt, wenn sie aufgezeichnet werden.
> * Wenn Ihr auf eine Anfrage klickt, wird der "Request Viewer" im Sessionfenster geladen, um euch die jeweiligen Details anzuzeigen.
> * Mit Rechtsklick auf Requets oder Responses könnt Ihr diese speichern oder kopieren

* Kleiner Tipp von uns: Es kann leicht passieren, dass die Session komplett überladen sind mit Anfragen und Antworten von verschiedenen Hosts. Aktiviert am Besten die "Focus-Funktion". Mit dieser Funktion könnt Ihr die Hosts, die euch wichtig sind, von denen trennen, die für euch irrelevant sind.
> * Um "Focus" für einen Host zu aktivieren, klickt Ihr mit der rechten Maustaste auf den Hostnamen im Strukturbaum und wählt den Eintrag "Focus" aus dem Menü aus.

***

### Aktivierung von Charles Proxy SSL

Charles SSL Proxying ermöglicht es, eine bestimmte Anfrage eures Servers zu lesen. Die Schritte dafür sind folgende:

1. Identifiziert den Menüpunkt Proxy und wählt SSL-Proxy-Einstellungen.
1. Klickt auf die Schaltfläche **Hinzufügen**, und fügen Sie in der Auswahl des Bereichs **Bearbeiten** _*_ im Feld **Host** und _443_ im Feld **Port** hinzu. Hier bedeutet *, dass der Charles Proxy jede URL entschlüsseln wird.
1. So können Sie alle Daten lesen, die aus allen Anfragen und Antworten stammen.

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