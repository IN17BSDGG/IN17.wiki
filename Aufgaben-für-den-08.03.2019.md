Organisation

    Lukas
    Max
    Leif
    Jan


Tagesbericht:

Malte & Raphael: In den SSAS-Tools wurden Dimensionen für die Zeit und den Raum erstellt. Der Cube für die Ankünfte und Übernachtungen wurde erstellt. PowerBI wird als Darstellung-Tool wieder in Betracht gezogen. Es wurde ein Windows Server 2016 installiert. Dort soll PowerBi laufen, sowie die SQL-Server-Tools, Visual Studio und die SSAS-Tools.
In die DB-Tabelle Landkreise wurde der Fremdschlüssel rs_bundesland eingefügt.
->Nachtrag: Der Cube und die Dimensionen werden jetzt über eine View an die DB angebunden. Damit ist alles in einer Tabelle und so einfacher zu realisieren.

Anthony: Bei dem erstellen der Dimensionen für Zeit mitgemacht und Knime analytics angeschaut und getestet, könnte man verwenden sollte es mit PowerBi nicht funktionieren.

Phil: Den Parser für Mecklenburg-Vorpommern bearbeitet.

Yannik: Diagramme dynamisch erstellt. Probleme bei den fehlenden Datensätzen. 

Kilian: Daten aus der fertigen CSV in die Datenbank geschrieben und in die Websitestruktur eingearbeitet. 

Leon: 

Lukas & Abed: SQL - Statements erstellt und in Issue "Select-Statements erstellen" dokumentiert.
- Min Ankünfte/Übernachtungen für individuelles Jahr
- Max Ankünfte/Übernachtungen für individuelles Jahr
- Select aller Landkreise + Übernachtungen/Ankünfte/Zeitpunkt
- Select aller Bundesländer + Übernachtungen/Ankünfte/Zeitpunkt

Constantin: Schleswig-Holstein Parser fertiggestellt!
Ist in der Lage, die Daten aus den Excel-Dateien auszulesen wenn folgendes Muster besteht:
Überordner <wird im Programm gewählt>
-Ordner für alle Monate aus 2009
--Daten_von_Januar_0901.xlsx
--...0902.xlsx
--...
-Ordner für alle Monate aus 2010
-...

Der Parser ist relativ hardcoded! Bitte also nur nach diesem Muster "füttern"!