# Messung der Datenqualität und Datenintegrität
Um die Qualität der Daten und deren Integrität zu Messen werden insgesamt drei Schritte durchgeführt.

1. Es wird die Anzahl an Zellen ausgegeben, in denen kein Wert bzw. NaN als Wert angegeben ist. Ist kein Wert, bzw. NaN in einer Zelle in der Column "STOP" kann das ignoriert werden, da hier nur ein Wert eingetragen wird, wenn beispielweise die Behandlung bereits abgeschlossen ist.

2. Für jede Tabelle wird die Anzahl an Duplikaten bestimmt. Eine Row gilt als Duplikat wenn die Werte in jeder Zelle identisch sind.
3. Es wird die Sinnhaftigkeit der Daten überprüft, indem jedes in der Tabelle vorhandene Datum überprüft wird. Ein Datum gilt als nicht sinnvoll, wenn es sich um ein Datum vor dem 01.01.1990 oder um ein Datum in der Zukunft handelt.    


# Technische Umsetzung
Der Code für die technische Umsetzung ist [hier](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Testing/daten_qualitaet.ipynb) zu finden. 
1. Leere bzw. NaN Zellen werden mithilfe der Pandas Funktion isnull() gezählt. In den Tabellen wurden 188.037 NaN Werte gefunden, von denen 74.287 sich in einer STOP Column befinden und somit ignoriert werden können. Weitere NaN Werte befinden sich in der careplans und in der immunizations Tabelle, jeweils in den Columns REASONCODE und REASONDESCRIPTION. Diese Columns sind für die Beantwortung der Forschungsfrage nicht von Belang und können somit ignoriert werden. Das Selbe gilt für die Werte in den Columns ENCOUNTER und UNITS der observations Tabelle. In der patients Tabelle sind 10.000 NaN Werte in der Spalte DEATHDATE zu finden, da für den entsprechenden Patienten bisher kein Todesdatum erfasst werden konnte, entweder weil er noch lebt oder weil die Daten hier unvollständig sind. Die restlichen NaN Werte in der Patiententabelle würden durch die Anonymisierung der Daten sowieso unkenntlich gemacht werden und können deshalb auch ignoriert werden. Im folgenden Bild wird die Verteilung der fehelnden Werte grafisch dargestellt.


![Datenqualität](https://raw.githubusercontent.com/Fuenfgeld/DMA2022DataProjectA/main/Dokumentation/Bilder_analyse/datenqualitaet_und_datenintegritaet.png)

2. Es wurden keine Duplikate gefunden.
3. Es wurde kein Datum gefunden, das vor dem 01.01.1990 oder in der Zukunft liegt. 