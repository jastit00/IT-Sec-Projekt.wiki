# Modul: Login mit Keycloak

Autor: Michaja Hummel, Marcel Nicklaß

## Einführung

### Motivation

Login mit Keycloak zur Authentifikation und Authorisierung. Keycloak ist notwendig, um einen sicheren Login zu dem Web-Dashboard zu erhalten. Frontend User Story #3 wurde umgesetzt.

### Terminologie

- Token: Digitale Bescheinigung, die nach einer erfolgreichen Anmeldung von Keycloak ausgestellt wird. Anwendungen nutzen Tokens, um die Identität eines Benutzers zu überprüfen.

- Single Sign-On (SSO): Einmalige Anmeldung, um Zugriff auf mehrere Anwendungen ohne erneute Eingabe der Zugangsdaten zu erhalten.

- OAuth 2.0 / OpenID Connect: Industriestandards für Authentifizierung und Autorisierung, die von Keycloak unterstützt werden.
## Technische Beschreibung

1. Der Benutzer ruft das Web-Dashboard auf.

2. Die Anwendung leitet den Benutzer automatisch an Keycloak zur Authentifizierung weiter.

3. Der Benutzer meldet sich auf der Keycloak-Oberfläche mit seinen Zugangsdaten an.

4. Nach erfolgreicher Anmeldung stellt Keycloak ein Token aus.

5. Die Anwendung überprüft das Token und erlaubt dem Benutzer den Zugriff auf die Anwendung.

6. Rollen und Berechtigungen werden ebenfalls durch Keycloak verwaltet und in die Anwendung übernommen.

## 

## Risiken
- Verfügbarkeitsrisiko: Fällt der Keycloak-Server aus, können sich Benutzer nicht mehr anmelden.

- Komplexität: Die Einführung von Keycloak erhöht die Komplexität der Systemarchitektur.

- Integrationsfehler: Fehlerhafte Konfiguration kann zu Sicherheitsproblemen oder Zugangsstörungen führen.

- Abhängigkeit von externen Komponenten: Wartung und Updates von Keycloak müssen regelmäßig durchgeführt werden, um Sicherheitslücken zu vermeiden.


