# Modul: Config changes

Autor:

## Einführung

Aus den Logs können verschiedene Angriffe erkannt werden. Unautorisierte Konfigurationsänderung ist einer von diesen.

---

## Technische Beschreibung

Zuerst wird die Log Datei eingelesen, wie schon mal erklärt, um die Zeilen nach Typ sortieren und die relevante Information extrahieren.
Bei den Eintragtyp "USYS_CONFIG" werden Felder wie timestamp, action, key und value durch regular expression (regex) aus der Zeile rausgelesen.
In Fall, dass keine Information aus den Feldern extrahieren werden kann, werden default Werte eingegeben.

>[!NOTE]
> Wenn Veränderungen im Log Dateien Format geben würde, dann muss die regular expression verändert bzw. neu geschrieben werden.

---

## Risiken