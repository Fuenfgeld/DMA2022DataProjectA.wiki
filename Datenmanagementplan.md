# Inhaltsverzeichnis
1. [Administrative Daten](#administrativeDaten)
2. [Verantwortlichkeiten (Kontaktdaten)](#verantwortlichkeiten)
3. [Datenmanagement](#datenmanagement)

***

<a name="administrativeDaten"></a>
# 1. Administrative Daten

|  | Beschreibung | 
| --- | --- |
| Projekt ID | - |
| Projektname | COVDAF |
| Projekttitel | Untersuchung über den Zusammenhang von Covid Erkrankungen und Immunisierungen sowie weiteren Faktoren |
| Projektbeschreibung mit Datensatzbeschreibung | [Forschungsfrage](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Forschungsfrage) |
| Projektlaufzeit (Beginn/Ende) | 02-06-2022 - 07-07-2022 |
| Forschungsförderer und –programm bzw. Eigenfinanzierung | Forschung erfolgt durch Eigenfinanzierung |
| Projektleiter COVDAF | Nina Dreher, Cedric Jung, Mike Sickmüller |
| Studienleiter (Principal Investigator), falls bekannt ORCID | Dr. Maximilian Fünfgeld, 0000-0002-6720-9795 |
| Geplantes Publikationsdatum / Zeitraum der Datenpublikation | Juli 2022 |
| Datum der Erstellung/Änderung DMP, Version | 02.06.2022, Version 1.0 |

<a name="verantwortlichkeiten"></a>
# 2. Verantwortlichkeiten (Kontaktdaten)
| Rolle | Name/Kontaktdaten | Kommentar |
| --- | --- | --- |
| Forscher | Mike Sickmüller, Cedric Jung, Nina Dreher |  |
| Datenmanager | Mike Sickmüller, Cedric Jung, Nina Dreher | Organisation des Datenmanagements und der sicheren Speicherung und Langzeitarchivierung der generierten digitalen Forschungsdaten |


<a name="datenmanagement"></a>
# 3. Datenmanagement
Hier werden alle wichtigen Informationen, die das Datenmanagement betreffen gesammelt. 
## 3.1 Datenerhebung (Daten generieren und bearbeiten)
Die Daten wurden im Rahmen einer Studie vom Sacred Heart Hospital in San DiFrangeles, Kalifornien erhoben. Im Rahmen einer retrospektiven Studie soll ermittelt werden, ob Influenza geimpfte Personen einen besseren Covid-19 Krankheitsverlauf erfahren haben. Zusätzlich soll ermittelt werden, wie sich die Etnie des Patienten auf den Krankheitsverlauf mit Covid-19 auswirkt. 



## 3.2 Datenspeicherung und Datenzugriff
### A.	Datenorganisation inklusive Versionierung
Die [Ordnerstruktur](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/%C3%9Cbersicht-%C3%BCber-Github-Repository) ist hierarchisch klar organisiert. Die Versionierung findet über Github statt.

Die Daten werden als CSV-Dateien generiert, sie werden im Rahmen dieses Projektes CSV-Dateien Roh gespeichert und anonymisiert und bereinigt in einer SQL-Datenbank gespeichert. Anschließend werden sie mit Python ausgewertet. 


## 3.3 Datendokumentation erstellen
Eine Dokumentation der Forschungsdaten findet sich [hier](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten).


Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:
* Auflistung aller generierten relevanten [(Roh-) Datensätze](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Quelldaten) 
* Auflistung der erstellten [Datensätze](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/ETL-Prozess) für das [Sternschema](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Entwurf_Sternschema.pdf). 
* Auflistung aller relevanten [Programme](https://github.com/Fuenfgeld/DMA2022DataProjectA/tree/main/Code), [log-files](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Logs/log.txt)
* Auflistung der Ergebnisdateien: [komplette Analyse](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Code/analyse.ipynb), nur die [Plots](https://github.com/Fuenfgeld/DMA2022DataProjectA/tree/main/Dokumentation/Bilder_analyse)




## 3.4 Data Sharing
### A.	Publikation, Verfügbarmachung der Daten
Alle Daten werden verfügbar gemacht. Aber es wird verschiedene Zugriffslevel geben. Anonymisierte Daten sind offen verfügbar. Sensitive Daten sind nicht öffentlich zugänglich aufgrund des Datenschutzgesetzes. Zugang kann per [E-mail](mailto:dummymail@dummymail.de) beantragt werden.

Die Verfügbarmachung und Bereitstellung der Daten erfolgt über das [Repositorium](https://github.com/Fuenfgeld/DMA2022DataProjectA/).

Lizenztyp: [Lizenz](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/LICENSE).



### B.	Langzeitarchivierung
Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten für mind. 10 Jahre archiviert. Zur Archivierung wird Github genutzt.
Die zu erwartende Gesamtgröße beträgt maximal 0,5 GB.
Folgende Dateien müssen archiviert werden:

* [Rohdaten](https://github.com/Fuenfgeld/DMA2022DataProjectA/tree/main/Daten)
* [Datei](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Code/create_data_warehouse.ipynb) zum Erstellen der Datenbank
* [Test](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Testing/unittests.py), um zu überprüfen, ob die Daten vollständig in die Datenbank geladen wurden.
* Die [Log-Datei](https://github.com/Fuenfgeld/DMA2022DataProjectA/tree/main/Logs), um Zugriffe nachvollziehen zu können
* [Datei](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Code/analyse.ipynb) zum Durchführen der Analyse 



### 3.5 Datenschutzfolgeabschätzung

Die Datenschutzfolgeabschätzung ist [hier](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Datenschutzfolgeabsch%C3%A4tzung) zu finden.

