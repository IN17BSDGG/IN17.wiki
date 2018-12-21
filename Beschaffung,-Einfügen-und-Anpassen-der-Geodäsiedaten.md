# Beschaffung der Daten

Download der SHAPE-Dateien von http://www.geodatenzentrum.de/geodaten/gdz_rahmen.gdz_div?gdz_spr=deu&gdz_akt_zeile=5&gdz_anz_zeile=1&gdz_unt_zeile=19&gdz_user_id=0.

Download eines Tools "Shape2SQL" von https://www.sharpgis.net/page/Shape2SQL

# Einfügen der Daten in die Datenbank
![Optionen](https://github.com/IN17BSDGG/IN17/blob/master/Dokubilder/shape2sql.PNG?raw=true)

Das Tool starten und die im Bild gezeigten Einstellungen verwenden. Hierdurch werden die jeweiligen Daten Stumpf in die Datenbank geladen.
Gebraucht werden nur die Shapes der Bundesländer und der Landkreise.

# Die Daten Anpassen und tatsächlich verwendbar machen

In den Tabellen wurden die Zeichen ä,ü,ö und ß nun durch Schwachsinn ersetzt! Dies kann jedoch gefixt werden:

UPDATE LANDKREISE
set GEN = REPLACE(GEN,'Ã¤','ä')

Dieser Befehl muss jeweils für die anderen Umlaute wiederholt werden.
Für ß gilt ein Sonderfall: das Zeichen "Ã" kann nicht so leicht ersetzt werden.
Nachdem der Befehl durchgelaufen ist, müssen alle Daten mit ß ausgegeben und manuell überarbeitet werden. Da es sich nur um etwa 10 Stück handelt, ist der Arbeitsaufwand vertretbar.

SELECT *
FROM LANDKREISE
WHERE GEN LIKE '%ß%'

Nun müssen die Daten in die richtigen Tabellen eingefügt werden.
Einmal die Landkreise (gebraucht werden nur RS, GEN und SHAPES):

INSERT INTO [IN17].[dbo].[LANDKREISE](rs,name,shape)
SELECT RS,GEN,SHAPES FROM [IN17].[IT\vanderwoudec].[LANDKREISE]

Hierbei ist rs der PK.
Und für die Bundesländer:

INSERT INTO [IN17].[dbo].[BUNDESLAENDER](rs,name,shape)
SELECT RS,GEN,SHAPES FROM [IN17].[IT\vanderwoudec].[BUNDESLAENDER]

Fertig!