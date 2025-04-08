
Es kann nicht direkt auf main in GitHub gearbeitet werden. Alle ¨Anderungen werden auf
Branches umgesetzt, welche dann mit Pull-Requests mit main gemerged werden. Folgende
Entwicklungsschritte sollten immer umgesetzt werden:
--
1. main pull

2. Branch erstellen über Jira

3. Feature entwickeln

4. Commit und Push auf Branch

5. Vor Pull-Request muss erfolgen:
5.1 Code checken mit SonarQube
5.2 Code kommentieren
5.3 Testing durch Unit-Tests und/oder Integration-Tests
5.4 GitHub-Wiki-Artikel gemäß des Modulmusters in Abbildung 6 erstellen

6. Pull-Request erstellen

7. Review des Pull-Requests durch anderen Entwickler (OK in den Pull-Request-Kommentaren)

8. Merge mit main branch

9. done in Jira und Zeitaufwand eintragen
--