## `log_processor`

Autor: Victoria L.H.

Korrektur: Yunis G., Vincent K.
### Einführung

Dies ist eine Applikation, die Log-Dateien einliest, verarbeitet und die extrahierten Informationen in eine Datenbank schreibt.

---

### Beschreibung
Die Applikation besteht aus Python Skripten. Die Skripte die für die Verarbeitung der Log-Dateien wichtig sind, sind `models.py` und `views.py`.

#### `models.py`
In diesem Skript werden die ORM-Modelle definiert, welche alle relevanten Attribute enthalten, die aus der Logdatei extrahiert werden sollen (z.B. Timestamp, IP-Adresse, Benutzername, etc.). Dies ermöglicht eine strukturierte Speicherung und spätere Analyse der Logdaten.

Das Skript besteht aus zwei Teilen: Definition einer Klasse mit den relevanten Attributen und danach eine Funktion zum Instanziieren dieser Klasse.

Die Definition der Attribute folgt folgendes Struktur:
```<Name des Attributs> = models.<Typs des Attributs>()```
, wo `models` aus der Bibliotek django.db kommt.
Um alle arten von Type zu sehen, bitte schauen Sie in der [offizielle Dokumentation](https://docs.djangoproject.com/en/5.2/topics/db/models/).


> [!NOTE]
> Wenn die Log Dateien neue Informationen oder eine neue Struktur haben, muss in dieses Skript eine Ergänzung bzw. eine Veränderung gemacht werden.



#### `services.py`

Dieses Skript enthält die zentrale Logik der Applikation. Es liest die Logdatei zeilenweise ein und filtert die relevanten Informationen.

Die Funktionen in services.py lassen sich in zwei Gruppen unterteilen: I/O und Log-Stripping.

Der I/O-Bereich umfasst das Öffnen der Logdatei, das Iterieren über jede Zeile sowie das Einfügen neuer Einträge in die Datenbank – allerdings nur, wenn ein entsprechender Eintrag noch nicht existiert.
Im log stripping Teil wird der Log Eintrag klassifiziert und danach die Informationen daraus extrahiert.

> [!NOTE]
Die Extraktion der Informationen erfolgt mittels regulärer Ausdrücke (Regex). Sie basiert auf bestimmten Mustern im Logeintrag. Falls sich das Format oder die Struktur der Logeinträge ändert, müssen die entsprechenden Regex-Ausdrücke angepasst werden.

#### `views.py`

In diesem Skript ist die API-Schnittstelle zum Hochladen von Logdateien definiert.

---

### Risiken

Da das Verfahren zur Verarbeitung iterativ und nicht parallelisiert ist, kann die Applikation bei großen Log-Dateien sehr CPU-intensiv werden.