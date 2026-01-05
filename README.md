#
Dieses Projekt dokumentiert die Ergebnisse der individuellen Lernphase zur Beherrschung der Linux-Shell. Ziel war es, komplexe Dateisystemstrukturen zu verwalten, Zugriffsrechte zu konfigurieren, Konfigurationsdateien zu bearbeiten und Automatisierungsprozesse durchzuführen.

---

## 🛠️ Umgesetzte Aufgaben

### 1. Dateisystem-Struktur (Aufgabe 1 & 2)
Ich habe eine professionelle Projektstruktur unter dem Verzeichnis `~/ProjektX` aufgebaut:
* **Hierarchie**: Erstellung verschachtelter Ordner wie `docs/reports/Q4` und `entwicklung/{frontend,backend}`.
* **Dateimanagement**: Erstellung und Verteilung von Dateien wie `readme.txt`, `config.ini` und `server.js`.
* **Navigation**: Nutzung von relativen und absoluten Pfaden zur effizienten Bewegung innerhalb des Projekts.

### 2. Zugriffskontrolle & Sicherheit
Die Sicherheit der Dateien wurde durch gezielte Berechtigungen gewährleistet:
* `server.js`: Nur der Eigentümer hat Lese-, Schreib- und Ausführungsrechte (`chmod 700`).
* `README.md`: Leserechte für die Gruppe, Vollzugriff für den Eigentümer, kein Zugriff für Andere.

### 3. Konfiguration mit Nano (Aufgabe 3)
Die Datei `application_settings.conf` wurde erstellt und mit `nano` angepasst:
* **Environment**: Von `Development` auf `Production` umgestellt.
* **DebugMode**: Auf `true` gesetzt.
* **Erweiterung**: Neue Parameter wie `MaxConnections=50` wurden hinzugefügt.

### 4. Fehleranalyse & Automatisierung (Aufgabe 4)
* **Fehlerbehebung**: Analyse von "Permission denied" Fehlern und Behebung durch Anpassung der Execute-Bits.
* **Automatisierung**: Ein Skript-Ablauf wurde simuliert, um alle `.log`-Dateien im Projekt zu finden, in ein `archive`-Verzeichnis zu kopieren und die Originale sicher zu löschen.

---

## 💡 Selbstreflexion

1. **Welche Aufgabe hat dich am meisten gefordert und warum?**
Die vierte Aufgabe zur Fehleranalyse und Befehlsketten war am anspruchsvollsten. Besonders die Kombination aus dem Suchen von Dateien mit `find` und dem gleichzeitigen Ausführen von Aktionen wie `cp` oder `delete` erforderte höchste Konzentration bei der Syntax.

2. **Gab es Befehle oder Konzepte, die dir zuvor unklar waren und die du nun besser verstehst?**
Das Konzept der relativen Pfadnavigation über mehrere Ebenen hinweg sowie die präzise Steuerung von Dateirechten mit `chmod` ist mir nun wesentlich klarer. Auch der Unterschied zwischen absoluten und relativen Pfaden wurde durch die praktischen Übungen gefestigt.

3. **Wie würdest du dein aktuelles Verständnis und deine Effizienz im Umgang mit der Linux-Shell auf einer Skala von 1 (Anfänger) bis 10 (Experte) bewerten?**
Ich würde mich aktuell auf einer 7 einordnen. Die Grundlagen der Dateimanagement-Prozesse und die Nutzung von Texteditoren wie `nano` beherrsche ich sicher.

4. **Gibt es Bereiche, in denen du das Gefühl hast, noch tiefer eintauchen zu wollen?**
Ich möchte mehr über Shell-Scripting lernen, um wiederkehrende Aufgaben zu automatisieren. Zudem interessiert mich die Verwaltung von Benutzergruppen und fortgeschrittene Suchwerkzeuge wie `grep`.

5. **Welche Strategien hast du angewendet, um Fehler zu beheben oder unbekannte Befehle zu verstehen?**
Bei Fehlermeldungen habe ich gezielt die Dateiattribute mit `ls -l` geprüft. Wenn Befehle nicht wie erwartet funktionierten, habe ich die Man-Pages genutzt oder die Syntax schrittweise in der Shell getestet.

---

