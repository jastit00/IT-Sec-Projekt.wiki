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

#### Zweck der Hash-Funktion:

- **Duplikatsvermeidung**: Vor dem Speichern wird geprüft, ob eine Datei mit identischem Inhalt (gleicher Hash) bereits existiert
- **Streaming-Verarbeitung**: Große Dateien werden chunkweise verarbeitet, um Memory-Overflow zu vermeiden
- **Integrität**: Der Hash dient als Fingerprint für die Datei-Integrität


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





## `views.py` / `views/` – API-Endpunkt Management

In diesem modularen Verzeichnis werden die API-Endpunkte definiert, mit denen Log-Dateien hochgeladen, verarbeitet und analysierte Daten aus der Datenbank abgerufen werden können. Die Endpunkte nutzen Django REST Framework (DRF) und greifen auf die Modelle der Log-Verarbeitung (`log_processor`) und der Vorfallserkennung (`incident_detector`) zu.

### Verzeichnisstruktur:

```
views/
├── upload.py          # Log-Datei Upload und Verarbeitung
├── analytics.py       # Datenanalyse-Endpunkte
├── config.py          # Konfigurationsmanagement
├── unified_log.py     # Vereinheitlichte Event-Logs
├── utils.py           # Hilfsfunktionen
└── validation.py      # Keycloak-Authentifizierung
```

Das Views-System besteht aus sechs Hauptbereichen:

1. Upload-Logik über LogFileUploadView
2. Analytics-Endpoints zur Abfrage verarbeiteter Daten
3. Konfigurationsmanagement für Incident-Detection
4. Unified Event System für kombinierte Logs
5. Utility-Funktionen für Datenverarbeitung
6. Sicherheitsvalidierung durch Keycloak-Integration

### `upload.py` – Log-Datei Upload und Verarbeitung

#### LogFileUploadView – Intelligenter Datei-Upload mit Sicherheitsfeatures

Dieser View erlaubt das Hochladen einer `.log`-Datei über einen POST-Request. Die Datei wird temporär gespeichert und anschließend durch den Service `handle_uploaded_log_file()` verarbeitet. Dabei werden relevante Informationen extrahiert (z. B. IP-Adresse, Benutzername, Zeitstempel).

```
uploaded_file = request.FILES.get('file') 
source = request.data.get('source', 'unknown')
# Authentifizierter Benutzer aus Keycloak
keycloak_user = request.keycloak_user
uploaded_by_user = keycloak_user.get('preferred_username')
```

#### Sicherheitsvalidierung:

- Die Datei wird nur akzeptiert, wenn sie auf `.log` endet
- Keycloak-Authentifizierung ist für alle Uploads zwingend erforderlich
- Benutzer-Tracking – jeder Upload wird dem authentifizierten Benutzer zugeordnet
- Comprehensive Logging aller Upload-Aktivitäten

#### Datei-Integrität durch SHA256-Hash:
 Der im log:uploader.py erstellte Hashwert wird verglichen,falls bereits ein identischer hash existiert wird  eine Fehlermeldung ausgegeben
```
if UploadedLogFile.objects.filter(file_hash=file_hash).exists():
    return Response({"status": "error", "message": "Diese Datei wurde bereits hochgeladen."}, 
                   status=status.HTTP_400_BAD_REQUEST)
```

#### Erweiterte Response-Struktur:

Bei erfolgreicher Verarbeitung wird ein detaillierter Eintrag in UploadedLogFile gespeichert und folgende Informationen zurückgegeben:

```json
{
  "id": 123,
  "status": "success",
  "filename": "audit_2025-06-15.log",
  "entries_created": 1547,
  "incidents_created_total": 23,
  "incident_counts": {
    "dos": 5,
    "ddos": 3,
    "bruteforce": 15,
    "config": 0,
    "concurrent_login": 0
  }
}
```

#### Fehlerbehandlung:

- Parsing-Fehler werden detailliert geloggt und an den Client mit einem 500er-Status gemeldet
- Ungültige Dateitypen führen zu einem 400er-Status
- Duplikate werden mit einer aussagekräftigen Fehlermeldung abgelehnt

### `analytics.py` – Datenanalyse-Endpunkte

Diese Datei enthält spezialisierte GET-APIs zur Abfrage der analysierten Datenbankeinträge. Alle Endpunkte unterstützen flexible Zeitfilterung und nutzen die optimierte `get_filtered_queryset`-Funktion aus `utils.py`.

#### Verfügbare Endpunkte:

| Endpunkt | Zweck | Spezielle Features |
|----------|-------|-------------------|
| `processed_logins` | Benutzer-Login-Analyse | Zeitfilterung, Erfolg/Fehler |
| `processed_config_changes` | Konfigurationsänderungen | Vollständige Änderungshistorie |
| `ddos_packets` | DDoS-Angriffsdaten | Feldoptimierung für Performance |
| `dos_packets` | DoS-Angriffsdaten | Feldoptimierung für Performance |

#### Zeitbasierte Filterung:

Alle Analytics-Endpunkte unterstützen optionale Zeitparameter:

```
GET /api/logins/?start=2025-01-01&end=2025-03-01
GET /api/config-changes/?start=2025-01-15
GET /api/ddos-incidents/?end=2025-02-28
```

#### Performance-Optimierung durch Feldfilterung:

Für speicherintensive Endpunkte wie `ddos_packets` und `dos_packets` werden nur relevante Felder übertragen:

```python
fields_to_keep = ['timestamp', 'dst_ip_address', 'protocol', 'packets', 'timeDelta', 'sources']

data = get_filtered_queryset(
    model=DDosIncident,
    serializer_class=DDosIncidentSerializer,
    fields_to_keep=fields_to_keep,
    start=start,
    end=end
)
```

#### Automatische Sortierung:

- Alle Endpunkte liefern Daten chronologisch sortiert (neueste zuerst)
- Optimierte Datenbankabfragen durch `order_by('-timestamp')`

### `config.py` – Konfigurationsmanagement

#### IncidentConfigAPIView – Live-Konfiguration der Incident-Detection

Dieser spezialisierte View ermöglicht die Echtzeit-Konfiguration der Incident-Detection-Parameter ohne Service-Neustart.

#### Erweiterte Validierungslogik:

```python
def post(self, request):
    dos_config = request.data.get('dos', {})
    ddos_config = request.data.get('ddos', {})
    
    dos_time_delta = dos_config.get('time_delta')
    ddos_time_delta = ddos_config.get('time_delta')
```

#### Intelligente Mindestzeit-Validierung:

Das System enforct eine 30-Sekunden-Mindestzeit für `time_delta`-Parameter, basierend auf dem 30-Sekunden-Packet-Window:

```python
if int(dos_time_delta) < 30:
    return Response({
        "status": "error",
        "message": "DoS time_delta must be at least 30 seconds due to 30s packet window."
    }, status=status.HTTP_400_BAD_REQUEST)
```

#### Smart Configuration Management:

- **Echtzeit-Vergleich**: Neue Konfiguration wird mit aktueller verglichen
- **Unnötige Updates vermeiden**: Identische Konfigurationen werden nicht gespeichert
- **Automatische Incident-Neuberechnung**: Bei Änderungen werden alle Incidents neu bewertet

```python
current_config, _ = get_current_config()
if current_config == new_config:
    return Response({"message": "Config unchanged"}, status=status.HTTP_200_OK)

result = update_config(new_config)
last_updated = save_new_config(new_config)
```

#### Erweiterte Response-Struktur:

```json
{
  "message": "Configuration updated successfully",
  "last_updated": "2025-06-15T14:30:00Z",
  "changed": true,
  "total_incidents": 157,
  "result": {
    "recalculated": 45,
    "new_incidents": 3
  },
  "config": {
    "dos": {"time_delta": 60, "threshold": 100},
    "ddos": {"time_delta": 120, "threshold": 1000}
  }
}
```

### `unified_log.py` – Revolutionäres Event-Aggregation-System

#### unified_event_log – Single-Endpoint für alle Sicherheitsereignisse

Dieser Game-Changer-Endpunkt `/api/unified-log/` kombiniert alle Ereignisse (Logins, Logouts, Incidents, Config-Changes) in einer einzigen, zeitlich sortierten Liste.

#### Multi-Model-Aggregation:

```python
models_and_serializers = [
    (UserLogin, UserLoginSerializer),
    (UserLogout, UserLogoutSerializer),
    (UsysConfig, UsysConfigSerializer),
    (NetfilterPackets, NetfilterPacketsSerializer),
    (DDosIncident, DDosIncidentSerializer),
    (DosIncident, DosIncidentSerializer),
    (ConfigIncident, ConfigIncidentSerializer),
    (ConcurrentLoginIncident, ConcurrentLoginIncidentSerializer),
    (BruteforceIncident, BruteforceIncidentSerializer),
]
```

#### Vereinheitlichte Event-Struktur:

Jedes Event wird mit standardisierten Feldern angereichert:

- `event_type`: Klassifizierung ("login", "incident", "config", etc.)
- `severity`: Risikobewertung ("normal", "warning", "critical")

#### Automatische Severity-Klassifizierung:

```python
# Implizit im Serializer:
# - Erfolgreiche Logins → "normal"
# - Fehlgeschlagene Logins → "warning"  
# - Alle Incidents → "critical"
# - Config-Changes → "normal"
```

#### Intelligente Feldfilterung:

Nur relevante Felder werden übertragen, um Performance zu optimieren:

```python
fields_to_keep = [
    'timestamp', 'event_type', 'reason', 'src_ip_address', 'dst_ip_address',
    'action', 'result', 'severity', 'packet_input', 'incident_type', 
    'protocol', 'count', 'table'
]
```

#### Chronologische Sortierung:

Die finale Liste wird nach Zeitstempel sortiert (neueste zuerst):

```python
sorted_events = sorted(
    filtered_events,
    key=lambda x: x.get('timestamp') or '0000-00-00T00:00:00',
    reverse=True
)
```

**Vorteil:** Clients erhalten mit einem einzigen API-Aufruf einen kompletten Überblick über alle sicherheitsrelevanten Ereignisse, zeitlich geordnet und mit einheitlicher Struktur.

### `utils.py` – Performance-optimierte Hilfsfunktionen

#### get_filtered_queryset – Universelle Datenabfrage-Engine

Diese zentrale Funktion standardisiert die Datenabfrage für alle Analytics-Endpunkte:

```python
def get_filtered_queryset(model, serializer_class, start=None, end=None, fields_to_keep=None):
    queryset = model.objects.all()
    
    # Zeitfilterung
    if start:
        queryset = queryset.filter(timestamp__gte=start)
    if end:
        queryset = queryset.filter(timestamp__lte=end)
    
    # Automatische Sortierung
    queryset = queryset.order_by('-timestamp')
    
    # Serialisierung
    serializer = serializer_class(queryset, many=True)
    data = serializer.data
    
    # Optionale Feldfilterung
    if fields_to_keep:
        return filter_fields(data, fields_to_keep)
    
    return data
```

#### filter_fields – Memory-optimierte Feldfilterung

```python
def filter_fields(data, fields_to_keep):
    return [{k: item[k] for k in fields_to_keep if k in item} for item in data]
```

#### Vorteile:

- Konsistente API-Struktur über alle Endpunkte
- Performance-Optimierung durch selektive Feldübertragung
- Automatische Sortierung für bessere UX
- Flexible Zeitfilterung ohne Code-Duplikation

### `validation.py` – Enterprise-Security durch Keycloak

#### Keycloak JWT-Token-Validierung – Moderne Authentifizierung

Alle API-Endpunkte sind durch Keycloak JWT-Token-Validierung geschützt:

```python
@method_decorator(keycloak_required, name='dispatch')
class LogFileUploadView(APIView):
    # Nur authentifizierte Benutzer können zugreifen
```

#### validate_keycloak_token – Robuste Token-Validierung

```python
def validate_keycloak_token(auth_header):
    if not auth_header or not auth_header.startswith('Bearer '):
        return None
    
    token = auth_header.split(' ')[1]
```

#### Erweiterte Sicherheitsfeatures:

- **Dynamic Public Key Lookup**: Automatischer Abruf der Keycloak-Zertifikate
- **RSA256-Signaturvalidierung**: Kryptographische Tokenverifizierung
- **Token-Expiry-Prüfung**: Automatische Ablaufkontrolle
- **Key-ID-Matching**: Verwendung der korrekten Public Keys

```python
# Keycloak public keys holen
response = requests.get(f'{KEYCLOAK_URL}/protocol/openid-connect/certs')
keys_data = response.json().get('keys', [])

# Token Header dekodieren um die kid (key ID) zu bekommen
unverified_header = jwt.get_unverified_header(token)
kid = unverified_header.get('kid')

# Den passenden Key finden und validieren
key_data = None
for key in keys_data:
    if key.get('kid') == kid:
        key_data = key
        break

# JWK zu PEM konvertieren und Token validieren
public_key = RSAAlgorithm.from_jwk(key_data)
decoded = jwt.decode(token, public_key, algorithms=['RS256'], audience='account')
```

#### keycloak_required Decorator – Seamless Integration

```python
def keycloak_required(view_func):
    @wraps(view_func)
    def wrapper(request, *args, **kwargs):  
        auth_header = request.META.get('HTTP_AUTHORIZATION')
        user_data = validate_keycloak_token(auth_header)
        
        if not user_data:
            return JsonResponse({'error': 'Invalid or missing token'}, status=401)
        
        # User-Daten an Request anhängen
        request.keycloak_user = user_data
        return view_func(request, *args, **kwargs)  
    
    return wrapper
```

#### Sicherheitsvorteile:

- **Stateless Authentication**: Keine Server-Session erforderlich
- **Automatische Public-Key-Rotation**: Unterstützt Keycloak-Key-Updates
- **User-Context-Injection**: Authentifizierte Benutzerdaten automatisch verfügbar
- **Enterprise-ready**: Skalierbar für Multi-Tenant-Umgebungen

## `serializers.py`

Datenstrukturen für die API-Kommunikation

In diesem Skript werden die Serialisierer definiert. Sie steuern, wie Datenbankobjekte in JSON übersetzt und wieder zurückkonvertiert werden – insbesondere beim Zugriff auf Logdaten über die API-Endpunkte.

Das Skript enthält die Klassen, je für ein Datenmodell:

| Serializer-Klasse | Zweck |
|-------------------|-------|
| `UserLoginSerializer` | Für Login‑Ereignisse |
| `UserLogoutSerializer` | Für Logout‑Ereignisse |
| `UsysConfigSerializer` | Für Konfigurationsänderungen |
| `LogFileSerializer` | Für den Upload‑Vorgang von Log‑Dateien |

```python
class Meta:
    model = User_Login
    fields = '__all__'
```

- Gibt alle Felder des Modells User_Login als JSON zurück.
- Wird z. B. im View processed_logins verwendet.



Für jeden erkannten Incident-Typ existiert ebensfalls ein eigener Serializer zur strukturierten Ausgabe der jeweiligen Daten:

- `BruteforceIncidentSerializer` für Brute-Force-Angriffe  
- `DosIncidentSerializer` für DoS-Angriffe  
- `DDosIncidentSerializer` für DDoS-Angriffe  
- `ConcurrentLoginIncidentSerializer` für gleichzeitige Logins  
- `ConfigIncidentSerializer` für verdächtige Konfigurationsänderungen  

Diese Serializer basieren jeweils auf ihren zugehörigen Datenbankmodellen und geben alle Felder (`fields = '__all__'`) aus. Sie ermöglichen eine klare API-Darstellung und erleichtern die Weiterverarbeitung durch Frontend oder andere Systeme.
Ebenso im `incident_detector.serializers.IncidentDetectorConfigSerializer`, wo durch folgende Voreinstellungen eine automatische Konfiguration erfolgt:
- `brute_force`: `attempt_threshold=10`, `time_delta=120`, `repeat_threshold=600`
- `dos`: `packet_threshold=100`, `time_delta=30`, `repeat_threshold=120`
- `ddos`: `packet_threshold=30`, `time_delta=30`, `repeat_threshold=60`, `min_sources=2`

Die automatische Konfiguration durch sinnvolle Default-Werte verbessert die Benutzerfreundlichkeit und reduziert den Aufwand für manuelle Einstellungen. Ebenso im incident_detector, wo der IncidentDetectorConfigSerializer für jeden Angriffstyp (Brute-Force, DoS, DDoS) bereits Voreinstellungen mitliefert.

## `urls.py` – Routing

### Projekt-URLs (`backend/urls.py`)

Diese Datei leitet alle Requests, die mit `/api/` beginnen, an die App log_processor weiter:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('api/', include('log_processor.urls')),
]
```

### App-URLs (`log_processor/urls.py`)

Hier sind die spezifischen API-Endpunkte der Applikation log_processor definiert:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('logfiles/', LogFileUploadView.as_view(), name='upload-log-file'),
    path('incidents-config/', IncidentConfigAPIView.as_view(), name='incidents-config'),
    path('logfiles/processed-logins/', processed_logins, name='processed-logins'),
    path('logfiles/config-changes/', processed_config_changes, name='processed-config-changes'),
    path('logfiles/unified-event-log/', unified_event_log, name='unified-event-log'),
    path('logfiles/dos-packets/', dos_packets, name='dos-packets'),
    path('logfiles/ddos-packets/', ddos_packets, name='ddos-packets'),
]

```

| Endpunkt                                | Methode | Beschreibung                                               |
|-----------------------------------------|---------|------------------------------------------------------------|
| `/api/logfiles/`                        | POST    | Hochladen einer Log‑Datei                                 |
| `/api/incidents-config/`                | POS     | Abrufen der aktuellen Schwellenwerte für Incident Detection |
| `/api/logfiles/processed-logins/`       | GET     | Liste verarbeiteter Login‑Ereignisse                      |
| `/api/logfiles/config-changes/`         | GET     | Liste erkannter Konfigurationsänderungen                 |
| `/api/logfiles/unified-event-log/`      | GET     | Kombinierter Event‑Log (Login, Logout, ...)              |
| `/api/logfiles/dos-packets/`            | GET     | Übersicht erkannter DoS‑Pakete                           |
| `/api/logfiles/ddos-packets/`           | GET     | Übersicht erkannter DDoS‑Pakete                          |

## Performance-Features & Optimierungen

### Systemweite Performance-Verbesserungen:

- **Lazy Loading**: Daten werden nur bei Bedarf geladen
- **Selective Serialization**: Nur benötigte Felder werden übertragen
- **Intelligent Caching**: SHA256-Hash-System verhindert Duplikate
- **Streaming Processing**: Große Dateien werden chunkweise verarbeitet
- **Optimized Queries**: Automatische Timestamp-Sortierung auf Datenbankebene

### Memory-Management:

- Chunkweise Dateiverarbeitung verhindert Memory-Overflow
- Feldfilterung reduziert Netzwerk-Traffic
- Optimierte Serializer minimieren CPU-Last

## Comprehensive Error Handling & Logging

### Detaillierte Protokollierung:

Jeder Endpunkt protokolliert wichtige Aktivitäten:

```python
logger.info(f"Audit log uploaded by {uploaded_by_user}: {uploaded_file.name}")
logger.warning("Upload attempt with invalid file type.")
logger.exception("Error while processing log file.")
```

### Graceful Degradation:

- Aussagekräftige Fehlermeldungen ohne System-Exposition
- Strukturierte HTTP-Statuscodes für alle Szenarien
- Automatische Cleanup bei Fehlern (temporäre Dateien)

## Risiken & Sicherheitsüberlegungen

### Potentielle Sicherheitsrisiken:

1. **DoS durch große Dateien**: Ein Angreifer könnte durch wiederholtes Hochladen großer Dateien die Serverressourcen (CPU, Diskspace) auslasten.
   - **Mitigation**: Upload-Größenbegrenzung und Dateityp-Validierung implementiert
   - **Empfehlung**: Rate-Limiting pro Benutzer hinzufügen

2. **JWT-Token-Kompromittierung**: Kompromittierte Tokens könnten unbefugten Zugriff ermöglichen.
   - **Mitigation**: Kurze Token-Lebensdauer und automatische Rotation
   - **Empfehlung**: Zusätzliche IP-basierte Validierung

3. **Memory-Exhaustion**: Sehr große Log-Dateien könnten Memory-Probleme verursachen.
   - **Mitigation**: Chunk-basierte Verarbeitung implementiert
   - **Empfehlung**: Maximale Dateigröße pro Upload definieren

### Sicherheitsempfehlungen:

- Regelmäßige Security-Audits der Keycloak-Konfiguration
- Monitoring der Upload-Patterns für Anomalie-Erkennung
- Implementierung von Request-Rate-Limiting
- Automatische Bereinigung alter temporärer Dateien




#### Risiken

1)Da das Verfahren zur Verarbeitung iterativ und nicht parallelisiert ist, kann die Applikation bei großen Log-Dateien sehr CPU-intensiv werden.

2)Ein Angreifer könnte durch wiederholtes Hochladen großer Dateien die Serverressourcen (CPU, Diskspace) auslasten.
→ Empfehlung: Upload-Größe begrenzen und Dateityp validieren.