## `log_processor`

Autor: Victoria L.H.

Korrektur: Yunis G.
### Einführung

Dies ist eine Applikation, die Log-Dateien einliest, verarbeitet und die extrahierten Informationen in eine Datenbank schreibt.

---

### Beschreibung
Die Applikation besteht aus Python Skripten. Die Skripte die für die Verarbeitung der Log-Dateien wichtig sind, sind `models.py` und `views.py`.

#### `models.py`
In diesem Skript werden die ORM-Modelle (User_Login, User_Logout, Usys_Config) definiert, welche alle relevanten Attribute enthalten, die aus der Logdatei extrahiert werden sollen (z.B. Timestamp, IP-Adresse, Benutzername, etc.). Dies ermöglicht eine strukturierte Speicherung und spätere Analyse der Logdaten.

Das Skript besteht aus zwei Teilen: Definition einer Klasse mit den relevanten Attributen und danach eine Funktion zum Instanziieren dieser Klasse.

Die Definition der Attribute folgt folgendes Struktur:
```<Name des Attributs> = models.<Typs des Attributs>()```
, wo `models` aus der Bibliotek django.db kommt.
Um alle arten von Type zu sehen, bitte schauen Sie in der [offizielle Dokumentation](https://docs.djangoproject.com/en/5.2/topics/db/models/).


> [!NOTE]
> Wenn die Log Dateien neue Informationen oder eine neue Struktur haben, muss in dieses Skript eine Ergänzung bzw. eine Veränderung gemacht werden.



#### `views.py`

In diesen Skript befindet sich die Logik der Applikation. Diesen liest die Logs und filtiert die Informationen.

Die Funktionen in `views.py` können in zwei Gruppe geteilt werden: I/O und log stripping.

Im I/O wird die Datei geöffnet, durch jede Zeile iteriert und als letztes ein Eintrag in der Datenbanken gemacht. Dies wird nur gemacht, wenn der Eintrag noch nicht existiert.

Im log stripping Teil wird der Log Eintrag klassifiziert und danach die Informationen daraus extrahiert.

> [!NOTE]
> Die Extrahierung der Information verläuft über string slicing. Das heißt, dass das Extrahieren von der Position der Information abhängt. In Falle dass die Reihenfolge der Informationen in den Log Eintrag verändert wurde, dann muss hier eine Veränderung folgen.

---

### Risiken

Da das Verfahren zur Verarbeitung iterativ und nicht parallelisiert ist, kann die Applikation bei großen Log-Dateien sehr CPU-intensiv werden.