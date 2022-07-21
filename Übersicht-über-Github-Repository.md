[Fuenfgeld/DMA2022DataProjectA](https://github.com/Fuenfgeld/DMA2022DataProjectA)

***




| Pfad | Dateiname | Sprache/Dateiformat | Ausführungsumgebung | Datenzugriff | Zweck |
|----|-----|----|-----|----|-----|
| `.` | [`.gitignore`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/.gitignore) | Git | Github |  | GitHub Systemdatei |
| `.` | [`LICENSE`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/LICENSE) |  | Github |  | Repository Lizenz: MIT License |
| `.` | [`README.md`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/README.md) | Markdown Language | Github |  | Repository Readme |
| `.` | [`requirements.txt`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/requirements.txt) | Textfile |  |  | Auflistung aller genutzten Programmversionen |
| `Code/` | [`Create_Data_Warehouse_and_Analyse.ipnyb`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Code/Create_Data_Warehouse_and_Analyse.ipynb) | Python | Jupiter Notebook | Google Colab | Masterdatei, Ausführbar für jedermann ohne weitere Installationsschritte  |
| `Code/` | [`analyse.ipnyb`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Code/analyse.ipynb) | Python | Jupiter Notebook | Jupiter Notebook | Analyse der präparierten Daten und Beantwortung der Forschungsfrage |
| `Code/` | [`create_data_warehouse.ipnyb`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Code/create_data_warehouse.ipynb) | SQlite3, Python | Jupiter Notebook | Jupiter Notebook | ETL-Pipeline |
| `Daten/` | [`careplans.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Daten/careplans.csv) | CSV |  | `create_data_warehouse.ipnyb` | Rohdaten: Patientenbezogene Pflegeplanung und - Ziele für die Diagnose Covid-19 |
| `Daten/` | [`conditions.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Daten/conditions.csv) | CSV |  | `create_data_warehouse.ipnyb` | Rohdaten: Patientenbezogener Erkrankungszustand und Diagnosen für die Diagnose Covid-19 |
| `Daten/` | [`immunizations.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Daten/immunizations.csv) | CSV |  | `create_data_warehouse.ipnyb` | Rohdaten: Patientenbezogene Impfdaten für die Diagnose Covid-19 |
| `Daten/` | [`medications.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Daten/medications.csv) | CSV |  | `create_data_warehouse.ipnyb` | Rohdaten: Patientenbezogene Medikamentendaten für die Diagnose Covid-19 |
| `Daten/` | [`observations.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Daten/observations.csv) | CSV |  | `create_data_warehouse.ipnyb` | Rohdaten: Patientenbezogene Messwerte wie Laborparameter und Vitalzeichen für die Diagnose Covid-19 |
| `Daten/` | [`patients.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Daten/patients.csv) | CSV |  | `create_data_warehouse.ipnyb` | Rohdaten: Patientendaten Masterdatei für die Diagnose Covid-19 |
| `Dokumentation/` | [`Collected Data Overview.csv`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Collected%20Data%20Overview.csv) | CSV |  |  | Gesamtübersicht der verwendeten Rohdaten und deren struktureller Aufbau |
| `Dokumentation/` | [`Datenflussdiagramm.png`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Datenflussdiagramm.png) | Portable Network Graphics |  | Readme | Übersicht über den gesamten Datenfluss innerhalb des Projektes |
| `Dokumentation/` | [`Datenflussdiagramm.pptx`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Datenflussdiagramm.pptx) | PowerPoint | PowerPoint | intern | Datenflussdiagramm Datei zu internen Anpassungen und Bearbeitungszwecke |
| `Dokumentation/` | [`Entwurf_Sternschema.pdf`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Entwurf_Sternschema.pdf) | Portable Document Format | Adobe Reader | Github Wiki | Ausgearbeitetes Sternschema |
| `Dokumentation/` | [`Entwurf_Sternschema.png`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Entwurf_Sternschema.png) | Portable Document Format | Adobe Reader | Github Wiki | Ausgearbeitetes Sternschema für Github Wiki |
| `Dokumentation/Bilder_analyse` | [`datenqualitaet_und_datenintegritaet.png`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Bilder_analyse/datenqualitaet_und_datenintegritaet.png) | Portable Document Format | Adobe Reader | Github Wiki | Übersicht über die Datenqualität zu Dokumentationszwecken |
| `Dokumentation/Bilder_analyse` | [`ungeimpft_geimpft_alle.png`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Bilder_analyse/ungeimpft_geimpft_alle.png) | Portable Document Format | Adobe Reader | Github Wiki | Ergebnis Analyse: Verhältnis Gesamt zwischen Ungeimpften und Geimpften Personen |
| `Dokumentation/Bilder_analyse` | [`ungeimpft_geimpft_gestorben.png`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Bilder_analyse/ungeimpft_geimpft_gestorben.png) | Portable Document Format | Adobe Reader | Github Wiki | Ergebnis Analyse: Verhältnis innerhalb der Gruppe "an Covid-19 verstorben" zwischen Ungeimpften und Geimpften Personen |
| `Dokumentation/Bilder_analyse` | [`verteilung_ethnien_alle.png`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Bilder_analyse/verteilung_ethnien_alle.png) | Portable Document Format | Adobe Reader | Github Wiki | Ergebnis Analyse: Verhältnis Gesamt zwischen allen Ethnien |
| `Dokumentation/Bilder_analyse` | [`verteilung_ethnien_gestorben.png`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Bilder_analyse/verteilung_ethnien_gestorben.png) | Portable Document Format | Adobe Reader | Github Wiki | Ergebnis Analyse: Verhältnis der an Covid-19 verstorbenen zwischen den einzelnen Ethnien |
| `Dokumentation/Bilder_analyse` | [`weitere_beschwerden.png`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Bilder_analyse/weitere_beschwerden.png) | Portable Document Format | Adobe Reader | Github Wiki | Ergebnis Analyse: Übersicht über weitere Beschwerden bei Covid-19 Patienten |
| `Logs/` | [`log.txt`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Logs/log.txt) | Textfile | Github |  | Logdatei für schnellere Problemerkennung in der Datenpipeline |
| `Testing/` | [`daten_qualitaet.ipnyb`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Testing/daten_qualitaet.ipynb) | SQlite3, Python | Jupiter Notebook |  | Notebook zur Überprüfung der Qualität innerhalb der Daten |
| `Testing/` | [`unittests.py`](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Testing/unittests.py) | Python |  |  | Unittests zur Fehlerabdeckung |