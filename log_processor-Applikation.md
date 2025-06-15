## `log_processor`

Autor: Yunis G

### Einführung

Dies ist eine Applikation, die Log-Dateien einliest, verarbeitet und die extrahierten Informationen in eine Datenbank schreibt.

---

### Beschreibung
Die Applikation  ist modular aufgebaut und besteht aus Python Skripten. Die Skripte die für die Verarbeitung der Log-Dateien wichtig sind, sind  `services`,`models.py`,  `serializers.py` und `views`.

### Verzeichnisstruktur
- backend/
  - log_processor/
    - models.py
    - serializers.py
    - views.py
    - services/
      - log_parser.py
      - log_uploader.py
      - utils.py
    - urls.py
    - models.py
    - views.py
   ├── upload.py
    ├── analytics.py
    ├── config.py
    ├── unified_log.py
    ├── utils.py
    └── validation.py
      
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

In diesem Skript werden die API-Endpunkte definiert, mit denen Log-Dateien hochgeladen, verarbeitet und analysierte Daten aus der Datenbank abgerufen werden können. Diese Endpunkte nutzen Django REST Framework (DRF) und greifen auf die Modelle der Log-Verarbeitung  `(log_processor)` und der Vorfallserkennung `(incident_detector)` zu.

Aufbau:
Das Skript besteht aus zwei Hauptbereichen:
    1)Upload-Logik über LogFileUploadView
    2)Read-Only-Endpoints zur Abfrage verarbeiteter Daten:
          Benutzer-Logins
          Konfigurationsänderungen
          Sicherheitsvorfälle
          ...

`LogFileUploadView` – Upload und Verarbeitung

Dieser View erlaubt das Hochladen einer `.log`-Datei über einen POST-Request. Die Datei wird temporär gespeichert und anschließend durch `Service process_log_file()` verarbeitet. Dabei werden relevante Informationen extrahiert (z. B. IP-Adresse, Benutzername, Zeitstempel).
```
uploaded_file = request.FILES.get('file') 
source = request.data.get('source', 'unknown')
```
Die Datei wird nur akzeptiert, wenn sie auf `.log` endet. Bei erfolgreicher Verarbeitung wird ein Eintrag in UploadedLogFile gespeichert, inklusive Status (`success`/`error`), Quelle und Nutzerinfo.

Fehler beim Parsen der Datei werden geloggt und an den Client mit einem `500`er-Status gemeldet.



Datei-Integrität durch SHA256-Hash

Beim Hochladen einer Log-Datei wird ein SHA256-Hashwert des Inhalts berechnet. Dies geschieht direkt beim Schreiben in ein temporäres Verzeichnis:

```
hasher = hashlib.sha256()
for chunk in uploaded_file.chunks():
    hasher.update(chunk)
    temp_file.write(chunk)
file_hash = hasher.hexdigest()
```
Zweck:
Vermeidung von Duplikaten. Vor dem Speichern wird geprüft, ob eine Datei mit identischem Inhalt (gleicher Hash) bereits existiert:
```
if UploadedLogFile.objects.filter(file_hash=file_hash).exists():
    return Response({"status": "error", "message": "Diese Datei wurde bereits hochgeladen."}, ...)
```
Der Hash wird zusammen mit weiteren Metadaten (Dateiname, Benutzer, Upload-Zeitpunkt, Status) im UploadedLogFile-Modell gespeichert und über den Serializer bereitgestellt.

`processed_logins`, `processed_config_changes`, `processed_incidents`, ...

Diese Endpunkte sind `GET`-APIs zur Abfrage der analysierten Datenbankeinträge. Sie unterstützen optional Filter über Zeiträume (start, end):

```GET /api/logins/?start=2025-01-01&end=2025-03-01```


`unified_event_log` Dieser Endpunkt /api/unified-log/ gibt alle Ereignisse (Logins, Logouts, Incidents, Config-Changes) zusammengefasst in einer sortierten Liste zurück.

Vereinheitlichte Struktur für alle Events

Jedes Event erhält ein zusätzliches Feld:

    event_type (z. B. `"login"`, `"incident"`, `"config"`)

    severity (z. B. `"normal"`, `"warning"`, `"critical"`)

Einheitliches JSON-Format für alle Ereignisarten
```
for entry in login_data:
    entry['event_type'] = 'login'
    entry['severity'] = 'normal' if entry.get('result') == 'success' else 'warning'
```
Rückgabe ist sortiert:
Die Liste wird nach Zeitstempel sortiert, und zwar von neu nach alt (absteigend):
```
sorted_events = sorted(
    filtered_events,
    key=lambda x: x.get('timestamp') or '0000-00-00T00:00:00',
    reverse=True
)
```
Zusätzliche Hilfsfunktion:

```
def filter_fields(data, fields_to_keep):
    return [{k: item[k] for k in fields_to_keep if k in item} for item in data]

```
Vorteil:
Clients erhalten mit einem einzigen API-Aufruf einen kompletten Überblick über alle sicherheitsrelevanten Ereignisse, zeitlich geordnet.



#### `serializers.py`  
Datenstrukturen für die API-Kommunikation

In diesem Skript werden die Serialisierer definiert. Sie steuern, wie Datenbankobjekte in JSON übersetzt und wieder zurückkonvertiert werden – insbesondere beim Zugriff auf Logdaten über die API-Endpunkte.

Das Skript enthält die Klassen, je für ein Datenmodell:

| Serializer-Klasse         | Zweck                                         |
|---------------------------|-----------------------------------------------|
| `UserLoginSerializer`     | Für Login‑Ereignisse                          |
| `UserLogoutSerializer`    | Für Logout‑Ereignisse                         |
| `UsysConfigSerializer`    | Für Konfigurationsänderungen                  |
| `LogFileSerializer`       | Für den Upload‑Vorgang von Log‑Dateien       |


 ```
class Meta:
        model = User_Login
        fields = '__all__'
```

- Gibt alle Felder des Modells User_Login als JSON zurück.
- Wird z. B. im View processed_logins verwendet.

#### `urls.py `  – Routing

Projekt-URLs ( `backend/urls.py `)

Diese Datei leitet alle Requests, die mit /api/ beginnen, an die App log_processor weiter:
```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include('log_processor.urls')),
]
```
App-URLs (`log_processor/urls.py`)

Hier sind die spezifischen API-Endpunkte der Applikation log_processor definiert:

```
from django.urls import path
from . import views

urlpatterns = [
    path('logfiles/', views.LogFileUploadView.as_view(), name='upload-log-file'),
    path('logfiles/processed-logins/', views.processed_logins, name='processed-logins'),
    path('logfiles/config_changes/', views.processed_config_changes, name='processed-config-changes'),
    path('logfiles/incidents/', views.processed_incidents, name='processed-incidents'),
    path('logfiles/unified_event_log/', views.unified_event_log, name='unified_event_log'),
```
| Endpunkt                            | Methode | Beschreibung                                   |
|------------------------------------|---------|-----------------------------------------------|
| `/api/logfiles/`                   | POST    | Hochladen einer Log‑Datei                      |
| `/api/logfiles/processed-logins/`  | GET     | Liste verarbeiteter Login‑Ereignisse           |
| `/api/logfiles/config_changes/`    | GET     | Liste erkannter Konfigurationsänderungen       |
| `/api/logfiles/incidents/`         | GET     | Liste identifizierter Sicherheitsvorfälle      |
| `/api/logfiles/unified_event_log/` | GET     | Kombinierter Event‑Log (Login, Logout, …)   |

#### Risiken

1)Da das Verfahren zur Verarbeitung iterativ und nicht parallelisiert ist, kann die Applikation bei großen Log-Dateien sehr CPU-intensiv werden.

2)Ein Angreifer könnte durch wiederholtes Hochladen großer Dateien die Serverressourcen (CPU, Diskspace) auslasten.
→ Empfehlung: Upload-Größe begrenzen und Dateityp validieren.