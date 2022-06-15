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
| Projektname | - |
| Projekttitel | - |
| Projektbeschreibung mit Datensatzbeschreibung |  |
| Projektlaufzeit (Beginn/Ende) | 02-06-2022 - 07-07-2022 |
| Forschungsförderer und –programm bzw. Eigenfinanzierung | Forschung erfolgt durch Eigenfinanzierung |
| Projektleiter ICON | Dr. Maximilian Fünfgeld |
| Studienleiter (Principal Investigator), falls bekannt ORCID | Dr. Maximilian Fünfgeld, 0000-0002-6720-9795 |
| Zuständige Ethikkommission,Votum | Ethikkommission der Hochschule Mannheim, Votum vom 3.1.22 Nr: 123456 |
| Relevante Policies (falls vorhanden) | - |
| Zu beachtende Vorgaben von Dritten, optional | - |
| Geplantes Publikationsdatum / Zeitraum der Datenpublikation | Juli 2022 |
| Geplante Kosten (falls Kosten nicht durch Dritte getragen werden, z.B. für Datenmanagement (FAIRe Daten), Archivierung) | Kosten werden getragen von der Hochschule Mannheim |
| Datum der Erstellung/Änderung DMP, Version | 02.06.2022, Version 1.0 |

<a name="verantwortlichkeiten"></a>
# 2. Verantwortlichkeiten (Kontaktdaten)
| Rolle | Name/Kontaktdaten | Kommentar |
| --- | --- | --- |
| Forscher | Mike Sickmüller, Cedric Jung, Nina Dreher |  |
| DIZ, optional |  |  |
| Datenmanager | Mike Sickmüller, Cedric Jung, Nina Dreher | Organisation des Datenmanagements und der sicheren Speicherung und Langzeitarchivierung der generierten digitalen Forschungsdaten |
| Externe Partner | keine |  |

<a name="datenmanagement"></a>
# 3. Datenmanagement
## 3.1 Datenerhebung (Daten generieren und bearbeiten)
### A. Beschreibung der zu erhebenden Forschungsdaten
Voraussetzung: 

* Einverständniserklärungen: Werden nicht benötigt, da es sich um künstliche Daten handelt

* Folgende Variablen werden erhoben: 
   * Careplans ????
      * ID
      * Behandlungsdatum (start und stop)
      * Encounter ?????
      * Code
      * Beschreibung
      * Grund für die Behandlung (als Code)
      * Beschreibung für den Code
   * Symptome
      * Datum (Start und stop)
      * Patient
      * Encounter
      * Code
      * Beschreibung
   * Immunisierung
      * Datum
      * Patient
      * Encounter
      * Code
      * Beschreibung
      * Kosten
   * Arzneimittelgabe
      * Datum (Start und Stop)
      * Patient
      * Wer zahlt für die Behandlung
      * Encounter
      * Code
      * Beschreibung
      * Kosten
      * Kostenübernahme
      * Dosierung
      * Gesamtkosten
      * Ursache (Code)
      * Ursache (Beschreibung)
   * Labor und Vitalwerte
      * Datum
      * Patient
      * Encounter
      * Code
      * Beschreibung
      * Wert
      * Einheit
      * Datentyp (text, zahl, ...)
   * Patient
      * ID
      * Geburtsdatum
      * Sterbedatum
      * SSN
      * Drivers?
      * Ausweisnummer
      * Anrede
      * Vorname
      * Nachname
      * Suffix
      * Geburtsort
      * Adresse 
      * Stadt
      * Bundesstaat
      * Landkreis
      * PLZ
      * Latitute
      * Longitute
      * Austehende Gesundheitskosten
      * Bezahlte Gesundheitskosten
 

Die Forschungsdaten werden erfasst über …

Oder: Eine Sekundäranalyse erfolgt auf existierenden Datenbeständen …


### B. Verarbeitungsschritte der Rohdaten und Datenanalyse
Transkription, Bereinigung, Anonymisierung

Die statistische Analyse erfolgt mit …



### C. Maßnahmen zur Qualitätssicherung
Die Qualität der Daten wird überprüft auf … mittels …


## 3.2 Datenspeicherung und Datenzugriff
### A.	Datenorganisation inklusive Versionierung
Die Ordnerstruktur ist hierarchisch klar organisiert.
Dateien sind eindeutig identifiziebar und versioniert gemäß der Namenskonvention:
<Projektname>_<Datensatzname>_ID_Version

Die Daten werden mit den Formaten xy,generiert, xy aufbewahrt und xy verfügbar gemacht.


### B.	Datenerhaltung (inkl. Speicherung und Backup)
Speicherung und Backup werden während der Projektlaufzeit durch den Studienleiter/Projektleiter in Kooperation mit dem HLZ sichergestellt.
Das Backup erfolgt 1mal wöchentlich.



### C.	Zugriffssicherheit
Technische und organisatorische Schutzmaßnahmen der Daten (Verschlüsselung, Passwortschutz, Firewall, …), auch während des Transfers
Beschreibung des Rechtemanagements (Beratung IT?)


## 3.3 Datendokumentation und Metadaten erstellen
Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und gespeichert in… in Zusammenarbeit mit …

Eine zusätzliche Dokumentation der Forschungsdaten erfolgt über Schlagwörter nach fachspezifischen Thesauri xy

Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:
* Auflistung aller generierten relevanten (Roh-) Datensätze 
* Auflistung aller relevanten Methoden, Programme, log-files
* Auflistung der Ergebnisdateien

Metadaten werden in einem XML Schema zur Verfügung gestellt.


## 3.4 Data Sharing
### A.	Publikation, Verfügbarmachung der Daten
Alle Daten werden verfügbar gemacht. Aber es wird verschiedene Zugriffslevel geben. Anonymisierte Daten sind offen verfügbar. Sensitive Daten sind nicht öffentlich zugänglich aufgrund des Datenschutzgesetzes. Zugang kann beantragt werden über …

Die Verfügbarmachung und Bereitstellung der Daten erfolgt über das Repositorium xx.

Lizenztyp: Creative Commons CC BY Lizenz.

Urheberrechte: ?



### B.	Langzeitarchivierung
Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten für mind. 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über das HLU in der heiCloud der Universität Heidelberg. Zusätzlich werden die Projektergebnisse und alle relevanten Forschungsdaten für xx Jahre wo abgelegt.

Die zu erwartende Gesamtgröße beträgt maximal xx GB.

Zusätzlich werden alle Daten intern abgelegt unter ….

