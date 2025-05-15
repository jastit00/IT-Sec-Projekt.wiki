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

