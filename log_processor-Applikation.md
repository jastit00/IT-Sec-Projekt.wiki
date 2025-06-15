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
    - views/
      - upload.py
      - analytics.py
      - config.py
      - unified_log.py
      - utils.py
      - validation.py
      
#### `models.py`
In diesem Skript werden die ORM-Modelle definiert, welche alle relevanten Attribute enthalten, die aus der Logdatei extrahiert werden sollen (z.B. Timestamp, IP-Adresse, Benutzername, etc.). Dies ermöglicht eine strukturierte Speicherung und spätere Analyse der Logdaten.

Das Skript besteht aus zwei Teilen: Definition einer Klasse mit den relevanten Attributen und danach eine Funktion zum Instanziieren dieser Klasse.

Die Definition der Attribute folgt folgendes Struktur:
```<Name des Attributs> = models.<Typs des Attributs>()```
, wo `models` aus der Bibliotek django.db kommt.
Um alle arten von Type zu sehen, bitte schauen Sie in der [offizielle Dokumentation](https://docs.djangoproject.com/en/5.2/topics/db/models/).


> [!NOTE]
> Wenn die Log Dateien neue Informationen oder eine neue Struktur haben, muss in dieses Skript eine Ergänzung bzw. eine Veränderung gemacht werden.

# Log Processing Services

Dieses Verzeichnis `services/` enthält die Kernlogik zur Verarbeitung und Analyse von Logdateien in unserer Applikation. Die Module sind klar in Aufgabenbereiche unterteilt, die zusammen das Einlesen, Parsen und Abspeichern der Logdaten ermöglichen.

## Übersicht der Module

- **`log_parser.py`**  
  Dieses Modul liest Logdateien zeilenweise ein und filtert relevante Logeinträge.  
  - Klassifikation der Logeinträge nach Typ (`USER_LOGIN`, `USER_LOGOUT`, `USYS_CONFIG`, `NETFILTER_PKT` etc.)  
  - Extraktion der wichtigen Felder mittels regulärer Ausdrücke (Regex)  
  - Vermeidung von Duplikaten durch vorherige Datenbank-Abfrage  
  - Aggregation von Netzwerkpaketen auf 30-Sekunden-Intervalle  
  - Speicherung der extrahierten Daten in entsprechenden Datenbankmodellen  
  - Nutzung von Hilfsfunktionen aus `utils.py` (z. B. IP-Validierung, Protokollnamen)  
  - Aufruf eines Incident-Detectors zur Erkennung von Sicherheitsvorfällen nach dem Parsen

- **`log_uploader.py`**  
  Verantwortlich für die Handhabung des Uploads von Logdateien durch Nutzer:  
  - Temporäres Speichern der hochgeladenen Datei  
  - Berechnung eines SHA256-Hashes zur Duplikat-Erkennung  
  - Prüfung, ob eine Datei mit gleichem Hash bereits existiert (verhindert doppelte Verarbeitung)  
```
hasher = hashlib.sha256()
for chunk in uploaded_file.chunks():
    hasher.update(chunk)
    temp_file.write(chunk)
file_hash = hasher.hexdigest()
```
  - Aufruf von `process_log_file()` aus `log_parser.py` zur eigentlichen Logverarbeitung  
  - Speicherung von Upload-Metadaten und Status (z. B. Anzahl erstellter Einträge, erkannte Incidents) in der Datenbank  
  - Sicheres Löschen der temporären Datei nach Verarbeitung  
  - Fehlerbehandlung bei Upload oder Parsing, mit Rückmeldung entsprechender Statuscodes

- **`utils.py`**  
  Sammlung von Hilfsfunktionen zur Unterstützung der Logverarbeitung:  
  - `extract_timestamp(line)`: Extrahiert einen Unix-Timestamp aus dem Log und wandelt ihn in ein `timezone-aware` Python `datetime`-Objekt um  
  - `extract_match(pattern, line, default)`: Führt eine Regex-Suche auf der Logzeile durch und gibt das erste gefundene Match zurück  
  - `is_valid_ip(ip_address)`: Prüft, ob eine IP-Adresse (IPv4 oder IPv6) gültig ist  
  - `get_protocol_name(protocol_number)`: Übersetzt Protokollnummern (z. B. "6" → "TCP") in verständliche Namen

---

## Arbeitsweise im Detail

### Upload und Duplikatserkennung

- Während des Uploads wird die Datei chunkweise gelesen, um Speicherverbrauch gering zu halten.  
- Ein SHA256-Hash der Datei wird berechnet.  
- Wenn eine Datei mit identischem Hash bereits verarbeitet wurde, wird die Verarbeitung abgebrochen und ein entsprechender Status zurückgegeben, um doppelte Uploads zu verhindern.

### Logdatei-Verarbeitung

- Die Logdatei wird zeilenweise eingelesen und auf verschiedene Log-Typen untersucht.  
- Für jeden erkannten Logtyp werden die notwendigen Felder extrahiert und geprüft, ob bereits ein identischer Datenbankeintrag existiert.  
- Nur neue Einträge werden gespeichert, um Duplikate in der Datenbank zu vermeiden.  
- Netzwerkpakete (`NETFILTER_PKT`) werden zeitlich gerundet und aggregiert, bevor sie gespeichert werden, um eine effizientere Speicherung zu ermöglichen.

### Sicherheitsvorfälle (Incidents)

- Nach dem erfolgreichen Parsen ruft `process_log_file()` den Incident-Detector auf (`detect_incidents()`), der anhand der gespeicherten Daten Sicherheitsvorfälle erkennt.  
- Die Anzahl der neu erkannten Incidents wird zurückgegeben und im Upload-Datensatz gespeichert.

---

## Fehlerbehandlung

- Ungültige oder fehlerhafte Zeilen in der Logdatei werden übersprungen, damit der Gesamtprozess nicht abbricht.  
- Fehler beim Dateiupload oder in der Verarbeitung werden abgefangen und führen zu einem Fehlerstatus, der dem Nutzer mitgeteilt wird.  
- Temporäre Dateien werden stets am Ende der Verarbeitung sicher gelöscht, auch bei Fehlern.

---

## Beispielablauf

1. Ein Nutzer lädt eine Logdatei hoch (`log_uploader.handle_uploaded_log_file()`).  
2. Die Datei wird temporär gespeichert, und ein SHA256-Hash wird berechnet.  
3. Der Hash wird gegen bereits verarbeitete Dateien geprüft, um Duplikate zu vermeiden.  
4. Die Datei wird zeilenweise von `log_parser.process_log_file()` eingelesen und ausgewertet.  
5. Die extrahierten Daten werden in der Datenbank abgelegt, nur neue Einträge werden hinzugefügt.  
6. Netzwerkpakete werden aggregiert und ebenfalls gespeichert.  
7. Ein Incident-Detector wird ausgeführt, der Sicherheitsvorfälle ermittelt.  
8. Die temporäre Datei wird gelöscht.  
9. Eine Zusammenfassung (Status, Anzahl der Einträge, erkannte Incidents) wird zurückgegeben.

---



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