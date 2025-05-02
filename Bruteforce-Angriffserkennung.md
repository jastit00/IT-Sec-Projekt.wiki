# Modul:  Bruteforce Angriffserkennung

Autor: Yunis Ghazali
Korrektur: Vincent Kehl


## Einführung

### Motivation
Das Modul dient zur automatisierten Erkennung von Brute-Force-Angriffen auf Benutzerkonten. Durch Auswertung fehlgeschlagener Login-Versuche wird bei Verdacht ein Sicherheitsvorfall (Incident) erstellt.
### Terminologie
Brute-Force: Automatisiertes Erraten von Passwörtern

Incident: Gespeicherter Sicherheitsvorfall

Wrapper: detect_incidents() ruft mehrere Erkennungen auf

Time Window: Zeitraum zur Bewertung von Login-Häufigkeit

## Technische Beschreibung
Liest Login-Daten (User_Login)

Erkennt ≥10 Fehlversuche in Time Window, kurzer Zeit (z. B. 5 Min)

Erstellt Incident, wenn Kriterium erfüllt

Output: Dictionary mit erkannten Angriffen

## Konfiguration
`BRUTE_FORCE_ATTEMPT_THRESHOLD = 13`

`BRUTE_FORCE_TIME_DELTA = timedelta(minutes=5)`


## Wie funktioniert das Modul?
Das Modul analysiert Login-Versuche aus der Datenbank. Wenn viele fehlgeschlagene Logins (z. B. ≥10) in einem kurzen Zeitraum (z. B. 5 Minuten) von derselben IP-Adresse auftreten, wird ein Brute-Force-Angriff erkannt. In diesem Fall wird ein Incident (Sicherheitsvorfall) gespeichert.

Mit den Tests wird geprüft, ob das Erkennungssystem korrekt funktioniert – z. B. ob es keine Fehlalarme gibt oder ob doppelte Incidents vermieden werden.

## Welchen Einfluss hat das Modul auf das Gesamtsystem?

Erhöhte Sicherheit: Angriffe werden automatisch erkannt und gespeichert.

Frühwarnsystem: Administratoren können schnell reagieren.

Nachvollziehbarkeit: Alle Vorfälle sind dokumentiert (z. B. für Audits).

Erweiterbarkeit: Basis für weitere Erkennungen (z. B. Bot-Aktivitäten).
## Risiken
False Positives – normale Nutzer werden fälschlich als Angreifer erkannt

Performance-Probleme – Analyse bei vielen Logins kann das System belasten

Nicht erkannte Angriffe – z. B. verteilte Angriffe von verschiedenen IPs

Doppelte Incidents – bei mehrfacher Erkennung desselben Angriffs

Fehlkonfiguration – falsche Schwellenwerte führen zu zu sensibler oder zu träger Erkennung
