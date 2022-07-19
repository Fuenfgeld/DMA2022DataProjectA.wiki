* Besteht ein korrelierter Zusammenhang zwischen Influenza Impfungen und der Anzahl an Coronatoten? 
(Einfacher Formuliert: Ist die Wahrscheinlichkeit an Corona zu sterben mit einer Influenzaimpfung geringer?)
   * Gibt es dabei Unterschiede zwischen unterschiedlichen Ethnien?


# Was ist weiterhin zu Beachten/Anmerkungen:
* Bei Unterfragen kann es sinnvoll sein, alle Datensätze zu nehmen und miteinander zu verbinden um mehr Aussagekraft zu erhalten.
* Ggf. auch Teile der verworfenen Fragestellung als Unterfragestellugn mit reinbringen:
   * Auswirkung von Medikamenten die für die Behandlung anderer Erkrankungen eingesetzt werden auf COVID-Verlauf
* In Amerika ist es üblich die Ethnie mit zu erfassen, in Deutschland aus ethischen Gründen nicht. Dies sollte bei der Dokumentation beachtet werden.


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