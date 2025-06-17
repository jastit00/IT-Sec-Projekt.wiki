Author: Vincent Kehl 

The backend is responsible for processing log data, analyzing security-relevant events, and providing the corresponding interfaces. The implementation is based on two core Django applications:

### `log_processor`
- Handles the import and validation of incoming log files.
- Extracts login activities and changes to system settings.
- Converts raw data into a structured format and stores it in the database.

### `incident_detector`
- Analyzes the stored logs for security-critical activities.
- Detects suspicious patterns such as multiple failed login attempts or unusual configuration changes.
- Generates incidents from the identified security-critical events.

## Project Structure
```
IT-Security-Projekt/
│   .env
│   manage.py
│
├───backend/                 # Django core settings and entry points
│   │   asgi.py
│   │   settings.py
│   │   urls.py
│   │   wsgi.py
│
├───log_processor/           # App for log upload and processing
│   │   apps.py
│   │   models.py
│   │   serializers.py
│   │   tests.py
│   │   urls.py
│   │
│   ├───services/            # Log processing business logic
│   │   │   log_parser.py
│   │   │   log_uploader.py
│   │   │   utils.py
│   │
│   └───views/               # API views for log handling
│       │   analytics.py
│       │   config.py
│       │   unified_log.py
│       │   upload.py
│       │   utils.py
│       │   validation.py
│
└───incident_detector/       # App for incident detection
    │   apps.py
    │   models.py
    │   serializers.py
    │   services.py
    │   tests.py
    │
    ├───services/            # Detection logic modules
    │   │   bruteforce.py
    │   │   concurrent_login.py
    │   │   critical_config.py
    │   │   ddos.py
    │   │   detection.py
    │   │   utils.py
```

## Technologies

- **Python** – The primary programming language used for backend development.
- **Django** – A web framework that provides a robust ORM for database interaction and a modular architecture for scalable web applications.
- **Django REST Framework** – Used for building RESTful APIs and managing HTTP requests and responses.
- **PostgreSQL** – A relational database system for securely storing log data.
- **dotenv (python-dotenv)** – Loads environment variables from configuration files for secure and flexible deployment.
- **PyJWT (jwt)** – Handles encoding, decoding, and verification of JSON Web Tokens (JWT) for authentication and authorization.
- **cryptography** – Provides cryptographic primitives and algorithms for secure data handling.
- **requests** – A simple and powerful HTTP client for interacting with external APIs and services.


| Library | Purpose |
|---------|---------|
| `Django` | Core backend framework providing ORM, routing, and request handling |
| `djangorestframework` | REST API request/response management, serialization |
| `django-cors-headers` | Enables Cross-Origin Resource Sharing (CORS) |
| `psycopg2-binary` | PostgreSQL adapter for Django |
| `re` | Regular expression operations |
| `datetime`, `timezone` | Date, time, and timezone-aware timestamp processing |
| `os`, `tempfile` | File system operations, temporary file handling |
| `logging` | Application logging and debugging |
| `python-dotenv` | Management of environment variables |
| `PyJWT` | Encoding, decoding, and validating JSON Web Tokens (JWTs) |
| `requests` | HTTP client for making external API calls (e.g. fetching public keys for JWT verification) |
| `cryptography` | Cryptographic operations for secure data handling |


## CORS-Settings
The middleware django-cors-headers was integrated to enable Cross-Origin Resource Sharing (CORS), allowing the Angular frontend to communicate with the Django backend during development. The configuration ensures that requests from specific origins, headers, and methods are accepted while maintaining proper security controls.

CORS_ALLOWED_ORIGINS defines the allowed origins for cross-origin requests. In this case, requests from the Angular development server (both localhost and 127.0.0.1 on port 4200) are permitted:
```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:4200",
    "http://127.0.0.1:4200",
]
```
CORS_ALLOW_HEADERS specifies which HTTP headers are permitted in cross-origin requests. This includes common headers such as Authorization, Content-Type, X-CSRFToken, and others needed for secure communication:
```python
CORS_ALLOW_HEADERS = [
    'accept',
    'accept-encoding',
    'authorization',
    'content-type',
    'dnt',
    'origin',
    'user-agent',
    'x-csrftoken',
    'x-requested-with',
]
```
CORS_ALLOW_CREDENTIALS enables the use of credentials such as cookies or authorization headers in cross-origin requests.
```python
CORS_ALLOW_CREDENTIALS = True  
```
CORS_ALLOW_METHODS lists the HTTP methods that are allowed for cross-origin requests. This configuration supports the typical CRUD operations:
```python
CORS_ALLOW_METHODS = [
    "GET",
    "POST",
    "PUT",
    "PATCH",
    "DELETE",
    "OPTIONS"
]
```
## Database Settings
The database credentials are not hard-coded into the source code. Instead, they are securely stored in a .env file. These environment variables are loaded in settings.py using os.environ.get(), ensuring that sensitive information like usernames, passwords, and connection details are kept separate from the codebase and version control.

The database configuration is as follows:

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
ENGINE: Specifies the database backend used, in this case, PostgreSQL.

NAME, USER, PASSWORD, HOST, PORT: These values are dynamically loaded from environment variables for enhanced security and flexibility.



## Project Setup

The following commands are typically used during the initial setup and development of the project:

| Command | Description |
|----------|-------------|
| `python manage.py makemigrations` | Generates migration files based on changes to the data models |
| `python manage.py migrate` | Applies migrations and updates the database schema accordingly |
| `python manage.py runserver` | Starts the Django development server |

**Note:**  
The command `python manage.py flush` clears all data from the database. This is mainly used for resetting the database during development or testing, not typically during the initial setup.

## Running Tests

Unit tests are implemented in:

- `log_processor/tests.py`
- `incident_detector/tests.py`

All tests can be executed using:
```bash
python manage.py test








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

