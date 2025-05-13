Autor: Vincent Kehl 



The **backend** project handles business logic, data persistence, and detection functionalities for the **IT-Security-Projekt**. It is composed of two main Django apps:
### `log_processor`
- Parses and validates uploaded log files.
- Extracts login events and configuration changes.
- Stores structured log data in the database.
### `incident_detector`
- Monitors logs for signs of security breaches or policy violations.
- Detects repeated failed login attempts, suspicious configuration changes, etc.
- Provides API endpoints for viewing and resolving detected incidents.

## Project Structure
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

## Core Technologies
- **Python** – Programming language
- **Django** – Web framework and ORM
- **Django REST Framework** – API serialization and request handling
- **PostgreSQL** – Recommended database backend (SQLite for development)
- **dotenv** – Environment variable management

|Library|Purpose|
|---|---|
|`Django`|Core backend framework|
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