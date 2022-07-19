* Besteht ein korrelierter Zusammenhang zwischen Influenza Impfungen und der Anzahl an Coronatoten? 
(Einfacher Formuliert: Ist die Wahrscheinlichkeit an Corona zu sterben mit einer Influenzaimpfung geringer?)
   * Gibt es dabei Unterschiede zwischen unterschiedlichen Ethnien?



# Welche Datensätze brauchen wir zur Beantwortung der Fragestellungen?
| Datensatz | Vorhanden in Ordner | Was ist enthalten? | Für welche Fragestellung?
| --- | --- | --- | --- |
| covid19_test | covid19 | Testergebnisse in SQlite Format  | Zusammenhang Impfung und Coronaverlauf |
| careplans | alle | Krankheitsverlauf | Zusammenhang Impfung und Coronaverlauf; Unterschiede Patienten mit/ohne Vorerkrankungen |
| conditions | covid19 | Symptome | Zusammenhang Impfung und Coronaverlauf |
| immunizations | covid19 | Impfungen | Zusammenhang Impfung und Coronaverlauf |
| observations | covid19 | Labor- und Vitalwerte | Zusammenhang Impfung und Coronaverlauf |
| disease | alle | Diagnosen | Unterschiede Patienten mit/ohne Vorerkrankungen |
| patients | alle | Patientendaten | Unterschiede im Krankheitsverlauf bei Geschlecht/Ethnie |
| medications | alle | Medikamente | Alle |
|  |  |  |  |