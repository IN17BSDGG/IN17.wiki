# Dokumentation der IN17 zu dem Projekt "Erfassung und Darstellung von Übernachtungen und Ankünfte in Nord-Deutschland"

## Dokumentations-Bilder:
* https://github.com/IN17BSDGG/IN17/tree/master/Projekt-Doku

## Inhaltsverzeichnis
* [Projektaufgabe](#Projektaufgabe)
* [14-09-2018](#14-09-2018)
* [19-10-2018](#19-10-2018)
* [09-11-2018](#09-11-2018)
* [30-11-2018](#30-11-2018)

### Projektaufgabe
Es soll eine Datenbank erstellt werden, wo die Statistiken des Tourismus der Bundesländer Bremen, Mecklenburg-Vorpommern, Hamburg, Niedersachsen und Schleswig-Holstein enthalten sind. In der Datenbank sollen die Tourismusdaten bis auf die Landkreisebene angegeben werden. Folgende Angaben müssen vorhanden sein: Anzahl der Personen, Anzahl der Übernachtungen An- Abreise der Personen. Diese Datenbank soll von einem Web-Client aus abgerufen werden können, darin sollen folgende Abfragen getätigt werden: Gesamtdurchschnitt von Übernachtungen in einem bestimmten Zeitraum, Durchschnitt der Aufenthaltsdauer, Gesamtsummen über einen Zeitraum eines Bundeslandes oder mehrerer Bundesländer.

### 14-09-2018
Arbeitsgruppen erstellt
Einführung in GitHub
Datenbeschaffung begonnen
Grundgerüst der Weboberfläche erstellt
MS-SQL Server aufsetzen

Probleme:

Datenbeschaffung:
* Kein Einheitliches Datenformat (PDF, CSV, XLS)
* PDF in CSV konvertieren

### 19-10-2018
Datenbeschaffung abgeschlossen
Struktur der Daten wird angepasst
Suchkriterien in Weboberfläche einfügen

Probleme:

Datenbeschaffung:
* Bei Bremer Daten werden, nicht alle Tabellen angezeigt.
Struktur der Daten wird angepasst:
* Zuordnung der Daten ist unterschiedlich (Monate zu Jahr; Jahr zu Monat)
Server:
* Ports für MS-SQL sind nicht freigegeben.
Einlesen der Daten:
* Port blockiert (Herr van Kempen kontaktiert)
* Test auf MS-SQL Server der Schule (Kein Zugriff)

### 09-11-2018
Nachbereitung der Daten
Datenbankstruktur erstellt
Designen der Weboberfläche

Probleme:

Datenbeschaffung:
* CSV-Dateien werden unstrukturiert in Github ausgegeben, der Kontext ist aber korrekt.
* Die Datenbank von Bremen ist komplett blank, keine Zuweisung zu Datensätzen möglich da Vorlage fehlt (Anruf im Amt wurde getätigt)

### 30-11-2018
Programme zur Datenanalyse verglichen welches für unsere zwecke am besten geeignet ist und nichts kostet
Parsen der Datentabelle von Bremen zur Mastervorlage
Codierung der Übertragung von Datensätzen in die Datenbank in C#, da für SSIS keine Rechte auf dem Server sind
Design der Weboberfläche

Probleme:

Datenbeschaffung:
* Da auf dem SQL-Server keine Rechte vergeben sind wird die Übertragung in C# geschrieben.
