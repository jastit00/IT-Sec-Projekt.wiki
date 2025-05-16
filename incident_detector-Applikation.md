# incident_detector Applikation

Autor: Victoria L.H.

## Einfrührung
Diese Applikation schaut in der Datenbank nach mögliche Angriffe und kreiert dazu gehörige `Incident` Einträge in der Datenbank.


## Beschreibung
`incident_detector` hat zwei Hauptdateien: `models.py` und `services.py`. So wie bei `log_processor`, befindet sich die Models in der Python Datei `models.py` und die Logik der Applikation in `services.py`.

### `models.py`
Die Applikation `incident_detector` arbeitet mit den Einträgen in der Datenbank. Es verwendet wieder models aus der Applikation `log_processor`, deswegen werden bestimmten Models am Anfang der Datei von `log_processor` importiert. Jedoch wird in diesen Python Skript zwei neue Models eingeführt: `Incident` und `Related_Log`.
`Incident` stellen erkannten Angriffe dar und beinhalten relevanten Informationen wie Timestamp, Username und IP-Addresse.
`Related_Log` dient als pointer, welches ein Incident zu den Tabelleneintrag, welches das Incident verursacht hat, mappt.

> [!NOTE]
> In Fall dass es Veränderungen in `log_processor.models` gibt, muss hier nach mögliche Fehler überprüft werden und gegebenfalls Veränderungen machen.

### `services.py`
In `services.py` wird nach Angriffe gesucht.

Hier findet man eine Hauptfunktion `detect_incidents()` die alle weitere angriffspezifische Funktionen in den Skript aufruft. In dieser ertser Version der Applikation werden folgenden Angriffe erfolgreich erkannt: unathorisierte Konfigurationsänderungen, Brute-Force und zeitgleiche Logins.
Jede Erkennungsfunktion gibt ein counter, von wie viele Incident von diesen Typ kreiert wurden, zurück.

> [!NOTE]
> Wenn neue Funktionen hinzugefügt werden, werden diese in `detect_incidents()` aufgerufen. Die neue Funktionen müssen auch eine Zahl zurückgeben und dieser Wert muss dann in den Output Dictionary reingemacht werden.

#### `detect_critical_config_change()`
Die Funktion erkennt unauthorisierte Konfigurationsänderungen und kreiert ein `Incident` und ein `Related_Log` in der Datenbank, wenn ein Angriff vorliegt.

Die Funktion iteriert über alle `CONFIG_CHANGE` Einträge in der Datenbank und schaut ob in irgend eine von diesen Einträgen kritische Veränderungen gemacht wurden. 

> [!NOTE]
> Kritische Konfigurationsveränderungen werden in der Konstante `CRITICAL_CONFIG_RULES` am Anfang des Skripts definiert. Wenn die definition von kritische Konfigurationsänderungen verändert werden soll, muss das manuel gemacht werden.

Wenn eine kritische Konfigurationsänderung gefunden wird, wird der vorherige `USER_LOGIN` gesucht.
Wenn der entsprehende `USER_LOGIN` gefunden wird, wird die IP-Addresse extrahiert. In Fall dass der dazugehörige Login Eintrag gefunden wurde, wird `NULL` anstatt der IP-Addresse gegeben.

Ein `Incident` wird generiert, wenn dies noch nicht in der Datenbank existiert. Dabei werden die Informationen aus den `CONFIG_CHANGE` als auch von den `USER_LOGIN` reingeschreiben.
Noch dazu wird ein `Related_Log` Eintrag gemacht, welches den `CONFIG_CHANGE` und den `Incident` verbindet und letztlich wird der Counter `critical_config_incidents_created` hochgezählt.

#### `detect_bruteforce()`
Die Funktion erkennt Brute-Force Angriffe aus die Einträge in der Datebank und krekiert ein `Incident` und ein `Related_Log` wenn ein Angriff vorliegt.

Die Funktion kann in zwei logische Teile geteilt werden: das Klassifizieren und das Überprüfen. Noch dazu hat die Funktion ein Dictionary `login_attempts_by_user_ip_address`, welche all die Login Versuche von einen Account speichert, und ein Counter `bruteforce_incidents_created`.

Beim Klassifizieren iteriert die Funktion über alle `USER_LOGIN` aus der Datenbank. In jeder Runde wird überprüft ob die Kombination Username und IP-Addresse in den Dictionary `login_attempts_by_user_ip_address` schon existiert. Wenn das nicht der Fall ist, wird eine Tuple mit den Username und die IP-Addresse in `login_attempts_by_user_ip_address` eingefügt. Wenn die Kombination aber schon existiert, wird der Eintrag direkt folgen reingeschrieben.

Beim Überprüfen Teil wird nach zwei Bedingungen nachgeschaut. Was zuerst überprüft wird ist ob die verschiedene Einträge in `login_attempts_by_user_ip_address` eine vorgesetzte Länge, `BRUTE_FORCE_ATTEMPT_THRESHOLD`, überschreiten. Die Länge ist eine Bedingung um als mögliches Angriff kategorisiert zu werden.
Wenn die errste Bedingung erfüllt ist, wird nach die Frequenz der Einträge geschaut. Der erstes Timestamp wird als Zeitfenster-Anfang genommen und der Zeitfenster-Ende wird durch ein festen Wert, `BRUTE_FORCE_TIME_DELTA`, festgelegt. Mit ein weiteren counter wird gezählt wie viele `USER_LOGIN` in diesen Zeit-Intervall sind. Wenn die gezählte Anzahl `BRUTE_FORCE_ATTEMPT_THRESHOLD` überschreite, wird das als Angriff interpretiert.

> [!NOTE]
> `BRUTE_FORCE_ATTEMPT_THRESHOLD` und `BRUTE_FORCE_TIME_DELTA` sind am Skript-Anfang definierten Konstanten. Wenn die Werte verändern werden sollen, muss das manuel gemacht werden.

Ein `Incident` und die dazugehörige `Related_Log` werden generiert. Der Counter `bruteforce_incidents_created` wird hochgezählt und der Zeit-Intervall wird verschoben.
Wenn kein `Incident` vorlag, wird den Zeitfenster um eins verschoben und nochmal im gleiche `USER_LOGIN` Liste geschaut.

Wenn entweder die `USER_LOGIN` Liste die minimale Länge nicht hat oder wenn in der ganze Liste kein `Incident` gefunden wurde, wird zum nächsten Element in `login_attempst_by_user_ip_address` iteriert.


#### `detect_concurrent_logins()`
Die Funktion erkennt zeitgleiche Logins aus den Einträge in der Datenbank und kreiert ein `Incident` als auch ein `Related_Log`.

Die Funktion `detect_concurrent_logins()` hat zwei Hauptteile. Zuerst liest es aus der Datenbank alle erfolgreiche Logins raus und danach sucht es nach den Logout zu diesen Login.

> [!NOTE]
> Den Log-Eintrag Typ `USER_END` wird als `USER_LOGOUT` interpretiert, da beide mitteilen dass der User abgemeldet wurde.

Noch dazu gibt es zwei Hilfmitteln. Die Liste `potential_used_accounts`, welche die Accounts speichert die noch kein Logout hatten, und den Counter `simultaneous_logins_created`.

Nachdem alle erfolgreiche Logins aus der Datenbank extrahiert wurden, wird den dazugehöriges Logout gesucht. Das Mappen von Logins zu Logouts ist machbar dank das Feld `terminal`. Beide Einträge haben den gleichen Wert in diesen Feld.

Wenn es kein Logout für diesen Login gibt, ist der User immer noch angemeldet. Um die zeitgleiche Logins zu detektieren, wird überprüft ob dieser Account schon in der Liste `potential_used_accounts` ist.  Wenn das der Fall ist, gibt es zwei Logins im gleichen Account und ohne ein Logout dazwischen. Das ist ein zeitgleiches Login.

Als Folge, wird ein `Incident` mit den Daten von zweiten Login kreiert, wenn dies noch nicht existiert. Als letztes wird der Login Eintrag zu den `Incident` verbundet mit ein `Related_Log` Eintrag. Letztlich wird der Counter hochgezählt.

Wenn aber der Account noch nicht in der Liste ist, wird es hinzugefügt und zu den nächsten Login überprüft.


## Risiken
Die Suche nach die verschiedene Angriffe ist noch nicht parallelisiert. Das bedeutet dass bei größe Logs mit längeren Rechendauer gerechnet werden muss. Noch dazu sind viele der Prozesse iterativ. Diese Vorgehensweise ist CPU- und Zeit-Intensive.
Da die Funktionen auch hintereinander folgen, werden die untere Funktionen nicht durchgeführt wenn die oberen Funktionen ein Fehler zurückgeben.