# Modul: Titel

Autor:

## Einführung

### Motivation
Das Modul dient zur automatisierten Erkennung von Brute-Force-Angriffen auf Benutzerkonten. Durch Auswertung fehlgeschlagener Login-Versuche wird bei Verdacht ein Sicherheitsvorfall (Incident) erstellt.
### Terminologie
Brute-Force: Automatisiertes Erraten von Passwörtern

Incident: Gespeicherter Sicherheitsvorfall

Wrapper: detect_incidents() ruft mehrere Erkennungen auf

Time Window: Zeitraum zur Bewertung von Login-Häufigkeit
evtl Erklären von Fachbegriffen, intern genutzte Begriffe welche zum Verständnis wichtig sind

## Technische Beschreibung
Liest Login-Daten (User_Login)

Erkennt ≥10 Fehlversuche in kurzer Zeit (z. B. 5 Min)

Erstellt Incident, wenn Kriterium erfüllt

Output: Dictionary mit erkannten Angriffen
Wie funktioniert das Modul?
Das Modul analysiert Login-Versuche aus der Datenbank. Wenn viele fehlgeschlagene Logins (z. B. ≥10) in einem kurzen Zeitraum (z. B. 5 Minuten) von derselben IP-Adresse auftreten, wird ein Brute-Force-Angriff erkannt. In diesem Fall wird ein Incident (Sicherheitsvorfall) gespeichert.

Mit den Tests wird geprüft, ob das Erkennungssystem korrekt funktioniert – z. B. ob es keine Fehlalarme gibt oder ob doppelte Incidents vermieden werden.

## 

Welchen Einfluss hat das Modul auf das Gesamtsystem?
Erhöhte Sicherheit: Angriffe werden automatisch erkannt und gespeichert.

Frühwarnsystem: Administratoren können schnell reagieren.

Nachvollziehbarkeit: Alle Vorfälle sind dokumentiert (z. B. für Audits).

Erweiterbarkeit: Basis für weitere Erkennungen (z. B. Bot-Aktivitäten).
## Risiken
<html><body>
<!--StartFragment--><html><head></head><body>
Risiko | Lösung
-- | --
False Positives | Schwellenwerte anpassen
Duplikate | Incident-Erkennung prüfen
Last bei vielen Logins | Datenbankoptimierung
Verteilte Angriffe | Erweiterung auf mehrere IPs

</body></html><!--EndFragment-->
</body>
</html>
