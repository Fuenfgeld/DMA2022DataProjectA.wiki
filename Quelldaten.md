# Tabellenstruktur innerhalb der spezifischen Ordner für die erfassten Krankheiten

Grundlage für das COVDAF Projekt sind die in der Kohortenstudie von Massachusettes erfassten Patientendaten. Diese liegen jeweils in den Ordnern für die jeweiligen Erkrankungen als *.csv-Dateien vor:

| Datei | Beschreibung | 
| --- | --- |
| [`careplans.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_careplans) | Patientenbezogene Pflegeplanung und - Ziele |
| [`conditions.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_conditions) | Patientenbezogener Erkrankungszustand und Diagnosen |
| `devices.csv` | Patientenbezogene Medizinprodukte |
| `diseases.csv`| Erkrankungsspezifikationen |
| `encounters.csv`| Fallbezogene Daten |
| `imaging_studies.csv` | Metadaten zu bildgebender Diagnostik |
| [`immunizations.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_immunizations) | Patientenbezogene Impfdaten |
| [`medications.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_medications) | Patientenbezogene Medikamentendaten |
| [`observations.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_observations) | Patientenbezogene Messwerte wie Laborparameter und Vitalzeichen |
| `organizations.csv` | Organisationsbezogene Daten zu Kliniken und Ambulanzen |
| [`patients.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_patients) | Patientendaten Masterdatei |
| `payer_transitions.csv` | Versicherungsbezogene Patientendaten |
| `payers.csv` | Zahlungsbezogene Daten. |
| `procedures.csv` | Patientenbezogene Daten zu Operationen und Prozeduren |
| `providers.csv` | Arzt- und Krankenhaubezogene Registerdaten |
| `supplies.csv` | Verbrauchsmaterialen |

Die oben aufgeführten Tabellen existieren für die [hier](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten) beschriebenen Diagnosen jeweils genau einmal als *.csv Dateien. 


# Unstimmigkeiten innerhalb der Tabellen
Einige dieser Tabellen existieren enthalten innerhalb bestimmter Krankheitsordner jedoch keine Daten. 

Die Datei `careplans.csv` enthält für die folgenden Erkrankungen keine Daten:
* [Mammakarzinom](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten)
* [Lungenkarzinom](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten)
* [Metabolisches Syndrom](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten)

Die Dateien `disease.csv` und `imaging_studies.csv` enthalten nur für die Diagnose [Allergie](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten) tatsächlich Daten. 

Die Tabellen `supplies.csv` sind für die folgenden Erkrankungen leer:
* [Asthma](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten)
* [Mammakarzinom](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten)
* [Kolonkarzinom](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten)
* [Dermatitis](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten)
* [Lungenkarzinom](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten)
* [Metabolisches Syndrom](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten)


# Auswahl geeigneter Tabellen zur Beantwortung der Forschungsfrage
Für die Beantwortung unserer [Forschungsfrage](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Forschungsfrage) benötigen wir lediglich die Tabellen [`careplans.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_careplans), [`conditions.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_conditions), [`immunizations.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_immunizations), [`medications.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_medications), [`observations.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_observations), [`patients.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_patients). 
Die ausgewählten CSV-Dateien werden für die Analyse und Manipulation der Daten mit Hilfe eines [Jupiter-Notebooks](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Code/create_data_warehouse.ipynb) Importiert. 

# Aufbau der ausgewählten Quelldaten
Nachfolgend ist die jeweilige Tabellenstruktur für die ausgewählten Tabellen aufgeführt. Diese geben eine Übersicht über die enthaltenen Spaltennamen, deren Inhalt, in welchem Format die Inhalte vorliegen und zusätzlich noch mögliche Referenzen sofern domänenspezifische Standards verwendet wurden. 


| Datei | Tabellenstruktur (_od = original data_) | 
| --- | --- |
| `careplans.csv` | [od_careplans](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_careplans) |
| `conditions.csv` | [od_conditions](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_conditions) |
| `immunizations.csv` | [od_immunizations](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_immunizations) |
| `medications.csv` | [od_medications](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_medications) |
| `observations.csv` | [od_observations](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_observations) |
| `patients.csv` | [od_patients](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_patients) |


Eine Englische Version und Gesamtübersicht über die ausgewählten Tabellenstrukturen kann [hier](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Collected%20Data%20Overview.csv) aufgerufen werden.