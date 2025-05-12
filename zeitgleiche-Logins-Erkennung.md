## Zeitgleiche Logins Erkennung

Autor: Victoria L.H.
### Einführung

Dies ist eine Funktion, die zeitgleiche Logins aus den Einträge in der Datenbank erkennt und ein Incident kreiert.

---

### Beschreibung
Die Funktion `detect_concurrent_logins()` hat zwei Hauptteile. Zuerst liest es aus der Datenbank alle erfolgreiche Logins raus und danach sucht es nach den Logout zu diesen Login.

> [!NOTE]
> Den Log-Eintrag Typ `USER_END` wird als `USER_LOGOUT` interpretiert, da beide mitteilen dass der User abgemeldet wurde.

Noch dazu gibt es zwei Hilfmitteln. Die Liste `potential_used_accounts`, welche die Accounts speichert die noch kein Logout hatten, und den Counter `simultaneous_logins_created`.

Nachdem alle erfolgreiche Logins aus der Datenbank extrahiert wurden, wird den dazugehöriges Logout gesucht. Das Mappen von Logins zu Logouts ist machbar dank das Feld `terminal`. Beide Einträge haben den gleichen Wert in diesen Feld.

Wenn es kein Logout für diesen Login gibt, ist der User immer noch angemeldet. Um die zeitgleiche Logins zu detektieren, wird überprüft ob dieser Account schon in der Liste `potential_used_accounts` ist.  Wenn das der Fall ist, gibt es zwei Logins im gleichen Account und ohne ein Logout dazwischen. Das ist ein zeitgleiches Login.

Als Folge, wird ein Incident mit den Daten von zweiten Login kreiert, wenn dies noch nicht existiert. Als letztes wird der Login Eintrag zu den Incident verbundet mit ein Related_Log Objekt. Letztlich wird der Counter hochgezählt.

Wenn aber der Account noch nicht in der Liste ist, wird es hinzugefügt und zu den nächsten Login überprüft.

---

### Risiken
Die Gesamtzeit des Ablaufs erhöht sich je mehr Logins in der Datenbank sind. Das ist so, weil durch jeden erfolgreiches Login iteriert wird.
In zukünftige Versionen dieser Applikation wird der Prozess optimissiert.