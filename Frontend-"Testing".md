Author: Michaja Hummel

## Beschreibung der Benutzereingaben und der zu erwartenden Ergebnisse

### 1. Öffnen des Dashboards

Eingabe: Der Benutzer gibt die URL im Browser ein.

Erwartung: Die Anwendung wird geladen und zeigt die Anmeldeseite (oder das Dashboard, wenn man schon eingeloggt ist) an.

Ergebnis: korrekt

### 2. Einloggen

Eingabe: Der Benutzer gibt die Anmeldedaten ein.

Erwartung: Login erfolgreich und Weiterleitung auf das Dashboard 1 (auf dem 4 der Diagramme bzw. die Tabelle angezeigt werden, 
einschließlich der Anzahl der kritischen Ereignisse in der Navigationsleiste).

Ergebnis: korrekt

### 3. Anzeige des Dashboards

Eingabe: Der Benutzer klickt in der Navigationsleiste auf den Titel "Security Event Detection" oder die "Dashboard"-Taste.

Erwartung: Das Dashboard wird angezeigt (wie bei 2. Einloggen).

Ergebnis: korrekt

### 4. Alle Ereignisse anzeigen

Eingabe: Der Benutzer klickt auf die "All Events"-Taste in der Navigationsleiste.

Erwartung: Es wird eine Tabelle aller Ereignisse angezeigt (mit Zeitstempel, Ereignis-Typ, Status, IP-Adressen und Ereignisdetails). 
Außerdem werden über der Tabelle eine Suchleiste, Filteroptionen und Sortieroptionen (Datum auf- oder absteigend) angezeigt.

Ergebnis: korrekt

### 5. Alle Ereignisse durchsuchen

Eingabe: Eine Suchbegriff wird eingegeben.

Erwartung: Es werden (ohne Enter zu drücken) sofort nur noch die Ergebnisse des Suchbegriffs angezeigt.

Ergebnis: korrekt

### 6. Alle Ereignisse filtern

Eingabe: In dem "Sort by"-Menü wird ein Eintrag ausgewählt.

Erwartung: Es werden nur noch die Ergebnisse der Filteroption angezeigt.

Ergebnis: korrekt

### 7. Alle Ereignisse sortieren

Eingabe: In dem "Order by"-Menü wird ein Eintrag ausgewählt.

Erwartung: Es werden die Ergebnisse in der entsprechende Reihenfolge (nach dem Datum sortiert) angezeigt.

Ergebnis: korrekt

### 8. Kritische Ereignisse anzeigen

Eingabe: Der Benutzer klickt auf die Schaltfläche "Critical Events" in der Navigationsleiste.

Erwartung: Es wird eine Tabelle der kritischen Ereignisse angezeigt (vom Aufbau entsprechend der Tabelle aller Ereignisse).

Ergebnis: korrekt

### 9. Dateien hochladen

Eingabe: Der Benutzer klickt auf die Schaltfläche "Upload File" in der Navigationsleiste.

Erwartung: Ein Datei-Upload-Fenster wird geöffnet, in dem der Benutzer eine oder mehrere Log-Dateien auswählen kann.

Eingabe: Der Benutzer wählt eine oder mehrere Dateien aus und klickt auf "Hochladen".

Erwartung: Wenn die ausgewählte(n) Datei(en) nicht bereits hochgeladen wurden, werden sie hochgeladen und ein Pop-Up mit ID, Status, Datei-Name, erstellte DB-Einträge und Anzahl der Sicherheitsvorfälle (mit Einorndung der Kategorie) erscheint.
Wenn die ausgewählte(n) Datei(en) bereits hochgeladen wurden erscheint die Fehlermeldung: "Error: This File was already uploaded."

Ergebnis: korrekt

### 10. Unterschiedliche Dashboards anzeigen

Eingabe: Der Benutzer geht mit dem Mauszeiger auf die Schaltfläche "Dashboard" in der Navigationsleiste und dann auf eins der 3 Dashboards 
im Untermenü.

Erwartung: Das entsprechende Dashboard wird geladen mit den dazugehörigen Diagrammen und neben dem Untermenü erscheinen Kontrollkästchen die 
anzeigen welche Diagramme ausgewählt wurden.

Ergebnis: korrekt

### 11. Diagramme konfigurieren

Eingabe: Der Benutzer klickt auf das Zahnrad-Symbol eines Diagramms, ändert die Parameter und bestätigt mit "Submit".

Erwartung: Das dazugehörige Diagramm wird mit den neuen Parameter Werten entsprechend angepasst.

Ergebnis: korrekt

### 12. Parameter der Sicherheitsvorfälle konfigurieren

Eingabe: Der Benutzer klickt auf das Zahnrad-Symbol in der Navigationsleiste, ändert die Parameter und bestätigt mit "Change Settings".

Erwartung: Die Diagramme werden bei Bedarf entsprechend angepasst.

Ergebnis: korrekt

### 13. Abmelden

Eingabe: Der Benutzer klickt auf die Schaltfläche "Logout" in der Navigationsleiste.

Erwartung: Der Benutzer wird abgemeldet und auf die Anmeldeseite umgeleitet.

Ergebnis: korrekt