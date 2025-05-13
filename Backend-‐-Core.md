Autor: Vincent Kehl 



Das Backend ist verantwortlich für die Verarbeitung von Logdaten, die Analyse sicherheitsrelevanter Ereignisse und die Bereitstellung entsprechender Schnittstellen. Die Umsetzung erfolgt über zwei zentrale Django-Anwendungen:
### `log_processor`
- Kümmert sich um das Einlesen und Prüfen eingehender Logdateien.
- Extrahiert Anmeldevorgänge und Änderung in den Systemeinstellungen.
- Wandelt Rohdaten in eine strukturierte Form um und speichert sie in der Datenbank.
### `incident_detector`
- Analysiert die gespeicherten Logs auf sicherheitskritische Aktivitäten.
- Erkennt verdächtige Muster wie mehrfache fehlgeschlagene Loginversuche oder ungewöhnliche Änderungen an Konfigurationen auf.
- Generiert Incidents aus den sicherheitskritischen Events.

## Projektstruktur
```
IT-Security-Projekt/
│   .env
│   manage.py
│
├───backend/
│    asgi.py
│    settings.py
│    urls.py
│    wsgi.py
│    __init__.py
│
├───log_processor/
│    admin.py
│    apps.py
│    models.py
│    serializers.py
│    services.py
│    tests.py
│    urls.py
│    views.py
│    __init__.py
│
└───incident_detector/
     admin.py
     apps.py
     models.py
     serializers.py
     services.py
     tests.py
     __init__.py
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
|`djangorestframework`|API handling (serializers, views, requests)|
|`django-cors-headers`|Cross-Origin Resource Sharing (CORS) support|
|`psycopg2-binary`|PostgreSQL adapter for Django|
|`re`|Regular expression support (log parsing)|
|`datetime`|Date and time operations|
|`timezone`|Timezone-aware datetime handling|
|`os`|File and path manipulation|
|`logging`|Logging and debugging|
|`tempfile`|Temporary file creation (uploads, tests)|
|`python-dotenv`|Environment variable handling|

## CORS Settings
To allow cross-origin requests from the Angular frontend:

```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:4200",
    "http://127.0.0.1:4200",
]
```

## Database Settings
Sensitive database credentials are stored in a `.env` file and accessed in `settings.py`:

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

## Project Setup

| Command                           | Description                                    |
| --------------------------------- | ---------------------------------------------- |
| `python manage.py flush`          | Deletes all data from the database             |
| `python manage.py makemigrations` | Creates migration files based on model changes |
| `python manage.py migrate`        | Applies migrations to the database             |
| `python manage.py runserver`      | Starts the development server                  |

## Testing
Unit tests are located in:
- `log_processor/tests.py`
- `incident_detector/tests.py`

Run all tests with:
```bash
python manage.py test
```

## API Endpoints (`log_processor/views.py`)

|Method|Endpoint|Description|
|---|---|---|
|POST|`/api/logs/upload/`|Upload log files|
|GET|`/api/logs/logins/`|Retrieve login records|
|GET|`/api/logs/config-changes/`|Get system configuration changes|
|GET|`/api/logs/incidents/`|Get detected incidents|

# **Log Processor**
## ORM Models (`log_processor/models.py`)

### `User_Login`
Represents a user's login attempt.
**Fields:**
- `log_type` (`CharField`) – Type of log event 
- `timestamp` (`DateTimeField`) – Time of login
- `username` (`CharField`) – Username 
- `ip_address` (`GenericIPAddressField`) – IP of origin
- `terminal` (`CharField`) – Terminal ID (optional)
- `result` (`CharField`) – Result (e.g., success, failure)
### `User_Logout`
Represents a logout event.
**Fields:**
- `log_type` (`CharField`) – Type of log event
- `timestamp` (`DateTimeField`) – Time of logout
- `username` (`CharField`) – Username
- `terminal` (`CharField`) – Terminal ID
- `result` (`CharField`) – Result of the operation
### `Usys_Config`
Represents system configuration changes.
**Fields:**
- `log_type` (`CharField`) – Log type
- `timestamp` (`DateTimeField`) – Time of change
- `table` (`CharField`) – Affected table
- `action` (`CharField`) – Action performed 
- `key` (`CharField`) – identifier
- `value` (`CharField`) – New or updated value
- `condition` (`CharField`) –  condition
- `terminal` (`CharField`) – Source terminal
- `result` (`CharField`) – Result of the operation
### `UploadedLogFile`
Represents a file uploaded for log analysis.
**Fields:**
- `filename` (`CharField`) – Name of the uploaded file
- `file_hash` (`CharField`) – Unique hash for deduplication
- `source` (`CharField`) – Origin system/context
- `uploaded_by` (`CharField`) – Uploader identifier (optional)
- `uploaded_at` (`DateTimeField`) – Upload timestamp
- `status` (`CharField`) – Processing status



# **Incident Detector**