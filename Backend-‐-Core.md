Autor: Vincent Kehl 

The backend is responsible for processing log data, analyzing security-relevant events, and providing the corresponding interfaces. The implementation is based on two core Django applications:

### `log_processor`
- Handles the import and validation of incoming log files.
- Extracts login activities and changes to system settings.
- Converts raw data into a structured format and stores it in the database.

### `incident_detector`
- Analyzes the stored logs for security-critical activities.
- Detects suspicious patterns such as multiple failed login attempts or unusual configuration changes.
- Generates incidents from the identified security-critical events.

## Projektstruktur
```
IT-Security-Projekt/
│   .env                    # Env config
│   manage.py                # Django CLI
│
├───backend/
│   │   asgi.py              # ASGI entry
│   │   settings.py          # Django settings
│   │   urls.py              # URL routes
│   │   wsgi.py              # WSGI entry
│
├───log_processor/
│   │   apps.py              # App config
│   │   models.py            # DB models
│   │   serializers.py       # API serializers
│   │   tests.py             # Tests
│   │   urls.py              # App URLs
│   │
│   ├───services/
│   │   │   log_parser.py    # Parse logs
│   │   │   log_uploader.py  # Upload logs
│   │   │   utils.py         # Helpers
│   │
│   └───views/
│       │   analytics.py     # Log analytics
│       │   config.py        # Config views
│       │   unified_log.py   # Unified logs
│       │   upload.py        # Upload views
│       │   utils.py         # View helpers
│       │   validation.py    # Validate logs
│
└───incident_detector/
    │   apps.py              # App config
    │   models.py            # DB models
    │   serializers.py       # API serializers
    │   services.py          # Shared logic
    │   tests.py             # Tests
    │
    ├───services/
    │   │   bruteforce.py    # Brute force detection
    │   │   concurrent_login.py  # Concurrent login detection
    │   │   critical_config.py   # Config change detection
    │   │   ddos.py              # DDoS detection
    │   │   detection.py         # Main detection
    │   │   utils.py             # Helpers
```

## Technologien
- **Python** – Programmiersprache 
- **Django** – Web-Framework mit ORM zur Datenbankanbindung
- **Django REST Framework** – Modul zur Umsetzung von RESTful-APIs und zur Verarbeitung von Anfragen
- **PostgreSQL** – Relationale Datenbank zur Speicherung der Logdaten 
- **dotenv** – Verwaltung von Umgebungsvariablen

|Bibliothek|Zweck|
|---|---|
|`Django`|Zentrales Backend-Framework|
|`djangorestframework`|API-Anfragen (Serialisierung, Views, Request-Handling)|
|`django-cors-headers`|Unterstützung für Cross-Origin Resource Sharing (CORS)|
|`psycopg2-binary`|PostgreSQL-Adapter für die Anbindung von Django an die Datenbank|
|`re`|Reguläre Ausdrücke|
|`datetime`|Operationen mit Datum ind Uhrzeit|
|`timezone`|Zeitstempel-Verarbeitung|
|`os`|Dateisystem- und Pfadoperationen|
|`logging`|Logging und Debugging|
|`tempfile`|Erzeugung temporärer Dateien|
|`python-dotenv`|Einbindung und Verwaltung von Umgebungsvariablen|

## CORS-Einstellungen
Die Middleware django-cors-headers wurde integriert um Cross-Origin-Anfragen vom Angular-Frontend zuzulassen:

```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:4200",
    "http://127.0.0.1:4200",
]
```

## Datenbank Einstellungen
Zugangsdaten zur Datenbank werden nicht direkt im Quellcode hinterlegt, sondern sicher in einer `.env`-Datei gespeichert. Diese Variablen werden in `settings.py` mit `os.environ.get()` geladen. 

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('DB_NAME'),
        'USER': os.environ.get('DB_USER'),
        'PASSWORD': os.environ.get('DB_PASSWORD'),
        'HOST': os.environ.get('DB_HOST'),
        'PORT': os.environ.get('DB_PORT'),
    }
}
```

## Projektsetup

| Befehl                            | Beschreibung                                   |
| --------------------------------- | ---------------------------------------------- |
| `python manage.py flush`          | Löscht alle Daten aus der Datenbank            |
| `python manage.py makemigrations` | Erstellt Migrationsdateien basierend auf Änderungen an den Datenmodellen |
| `python manage.py migrate`        | Führt die Migrationen aus und aktualisiert die Datenbankstruktur entsprechend |
| `python manage.py runserver`      | Startet den Django-Webserver                  |

## Tests
Die Unit-Tests befinden sich in:
- `log_processor/tests.py`
- `incident_detector/tests.py`

Alle Tests können mit folgendem Befehl ausgeführt werden:
```bash
python manage.py test
```

## API-Endpunkte (`log_processor/views.py`)

|Methode|Endpunkt|Beschreibung|
|---|---|---|
|POST|`/api/logfiles/upload/`|Upload von Logdateien|
|GET|`/api/logfiles/logins/`|Abruf gespeicherter Login-Ereignisse|
|GET|`/api/logfiles/config-changes/`|Anzeige von Änderungen an Systemkonfigurationen|
|GET|`/api/logfiles/incidents/`|Rückgabe erkannter Incidents|

# **Log Processor**
## ORM Modelle (`log_processor/models.py`)

### `User_Login`
Repräsentiert einen Login-Vorgang eines Benutzers.
**Felder:**
- `log_type` (`CharField`) – Typ des Log-Ereignisses
- `timestamp` (`DateTimeField`) – Zeitstempel des Logins
- `username` (`CharField`) – Benutzername
- `ip_address` (`GenericIPAddressField`) – Ursprungs-IP-Adresse
- `terminal` (`CharField`) – Session 
- `result` (`CharField`) – Ergebnis (success, failure)
### `User_Logout`
Repräsentiert ein Logout-Ereignis eines Benutzers.
**Felder:**
- `log_type` (`CharField`) – Typ des Log-Ereignisses
- `timestamp` (`DateTimeField`) – Zeitstempel des Logouts
- `username` (`CharField`) – Benutzername
- `terminal` (`CharField`) – Terminalkennung
- `result` (`CharField`) – Ergebnis 
### `Usys_Config`
Erfasst Änderungen an der Systemkonfiguration.
**Felder:**
- `log_type` (`CharField`) – Typ des Log-Eintrags
- `timestamp` (`DateTimeField`) – Zeitpunkt der Änderung
- `table` (`CharField`) – Betroffene Tabelle
- `action` (`CharField`) – Durchgeführte Aktion (z. B. update, insert)
- `key` (`CharField`) – Identifier 
- `value` (`CharField`) – Neuer oder geänderter Wert
- `condition` (`CharField`) –  Bedingung
- `terminal` (`CharField`) – Session
- `result` (`CharField`) – Ergebnis 
### `UploadedLogFile`
Repräsentiert eine hochgeladene Logdatei zur Analyse.
**Felder:**
- `filename` (`CharField`) – Dateiname
- `file_hash` (`CharField`) – Hash zur Erkennung von Duplikaten
- `source` (`CharField`) – Herkunftssystem oder Kontext
- `uploaded_by` (`CharField`) – Hochladender Benutzer (optional)
- `uploaded_at` (`DateTimeField`) – Zeitstempel des Uploads
- `status` (`CharField`) – Verarbeitungsstatus der Datei

### `NetfilterPkt`
Repräsentiert eine Netzwerkpaket-Protokollzeile.
**Felder:**
- `log_type` (`CharField`) – Typ des Log-Eintrags
- `timestamp` (`DateTimeField`) – Zeitpunkt 
- `source_ip` (`GenericIPAddressField`) – Quell-IP-Adresse des Pakets
- `destination_ip` (`GenericIPAddressField`) – Ziel-IP-Adresse des Pakets
- `protocol` (`CharField`) – Transportprotokoll als Text (z. B. `"TCP"`, `"UDP"`)


# **Incident Detector**
## ORM Modelle (`incident_detector/models.py`)

### `Incident`
Repräsentiert einen erkannten Incident, inklusive Kontextinformationen.
**Felder:**
- `timestamp` (`DateTimeField`) – Zeitpunkt des Vorfalls
- `username` (`CharField`) – Benutzername, dem der Vorfall zugeordnet ist
- `ip_address` (`GenericIPAddressField`) – IP, dem der Vorfall zugeordnet ist
- `reason` (`TextField`) – Beschreibung der Erkennung

### `Related_Log`
Verknüpft einen `Incident` mit zugehörigen Logeinträgen. Unterstützt Referenzen auf unterschiedliche Logtypen (z. B. `User_Login`, `Usys_Config`, ...).
**Felder:**
- `incident` (`ForeignKey` zu `Incident`) – Zugehöriger Sicherheitsvorfall
- `user_login` (`ForeignKey` zu `User_Login`, optional) – Referenz auf einen Login-Logeintrag 
- `usys_config` (`ForeignKey` zu `Usys_Config`, optional) – Referenz auf eine Systemkonfigurationsänderung 
    

Nur einer der Felder `user_login` oder `usys_config` ist normalerweise gesetzt.

