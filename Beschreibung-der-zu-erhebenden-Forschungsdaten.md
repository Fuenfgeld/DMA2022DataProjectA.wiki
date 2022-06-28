# Beschreibung der zu erhebenden Forschungsdaten
### A. Voraussetzung: 
Einverständniserklärungen: Werden nicht benötigt, da es sich um künstliche Daten handelt

### B. Folgende Daten werden erhoben:


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>
<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
</head>
<body>

Tabellenname | Spaltenname | Inhalt | Format | Referenz
-- | -- | -- | -- | --
Careplans | Id | Primärer Schlüssel. Eindeutiger Identifikator des Pflegeplans. | UUID |  
  | Start | Das Datum, an dem der Pflegeplan initiiert wurde. | Datum (JJJJ-MM-TT) |  
  | Stop | Gegebenenfalls das Datum, an dem der Betreuungsplan endet. | Datum (JJJJ-MM-TT) |  
  | Patient | Fremdschlüssel zum Patienten. | UUID |  
  | Encounter | Fremdschlüssel zum Encounter, bei dem der Pflegeplan initiiert wurde. | UUID |  
  | Code | Code aus SNOMED-CT | String | https://bioportal.bioontology.org/ontologies/SNOMEDCT/
  | Description | Beschreibung des Pflegeplans. | String |  
  | ReasonCode | Diagnoseschlüssel aus SNOMED-CT, auf den sich dieser Versorgungsplan   bezieht. | String | https://bioportal.bioontology.org/ontologies/SNOMEDCT/
  | ReasonDescription | Beschreibung des Grundcodes (ReasonCode). | String |  
Conditions | Start | Das Datum, an dem die Krankheit diagnostiziert wurde. | Datum (JJJJ-MM-TT) |  
  | Stop | Gegebenenfalls das Datum, an dem der Zustand behoben wurde. | Datum (JJJJ-MM-TT) |  
  | Patient | Fremdschlüssel zum Patienten. | UUID |  
  | Encounter | Fremdschlüssel zum Encounter, bei dem die Krankheit diagnostiziert wurde. | UUID |  
  | Code | Diagnose code aus SNOMED-CT | String | https://bioportal.bioontology.org/ontologies/SNOMEDCT/
  | Description | Beschreibung der Erkrankung. | String |  
Immunizations | Date | Das Datum, an dem die Impfung verabreicht wurde. | yyyy-MM-dd'T'HH:mm'Z' | Notation nach ISO 8601 - UTC Date
  | Patient | Fremdschlüssel zum Patienten. | UUID |  
  | Encounter | Fremdschlüssel zum Encounter, in dem die Impfung verabreicht wurde. | UUID |  
  | Code | Immunisierungscode von CVX. | String | https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=cvx
  | Description | Beschreibung der Schutzimpfung. | String |  
  | Cost | Die Einzelpostenkosten der Impfung. | Numerisch |  
Medications | Start | Datum und Uhrzeit der Verschreibung des Medikaments. | yyyy-MM-dd'T'HH:mm'Z' | Notation nach ISO 8601 - UTC Date
  | Stop | Datum und Uhrzeit der Beendigung der Verschreibung, falls zutreffend. | yyyy-MM-dd'T'HH:mm'Z' | Notation nach ISO 8601 - UTC Date
  | Patient | Fremdschlüssel zum Patienten. | UUID |  
  | Payer | Fremdschlüssel zum Zahler. | UUID |  
  | Encounter | Fremdschlüssel zum Encounter, bei dem das Medikament verschrieben wurde. | UUID |  
  | Code | Medikamentencode von RxNorm. | String | https://mor.nlm.nih.gov/RxNav/
  | Description | Beschreibung des Medikaments. | String |  
  | Base_Cost | Die Einzelpostenkosten des Medikaments. | Numerisch |  
  | Payer_Coverage | Der vom Zahler übernommene oder erstattete Betrag. | Numerisch |  
  | Dispenses | Die Anzahl der Einlösungen des Rezepts. | Numerisch |  
  | TotalCost | Die Gesamtkosten des Rezepts, einschließlich aller Ausgaben. | Numerisch |  
  | ReasonCode | Diagnoseschlüssel aus SNOMED-CT, der angibt, warum dieses Medikament   verschrieben wurde. | String | https://bioportal.bioontology.org/ontologies/SNOMEDCT/
  | ReasonDescription | Beschreibung des Grundcodes (ReasonCode). | String |  
Observations | Date | Datum und Uhrzeit, zu der die Beobachtung durchgeführt wurde. | yyyy-MM-dd'T'HH:mm'Z' | Notation nach ISO 8601 - UTC Date
  | Patient | Fremdschlüssel zum Patienten. | UUID |  
  | Encounter | Fremdschlüssel für die Begegnung, in der die Beobachtung durchgeführt   wurde. | UUID |  
  | Code | Beobachtung oder Laborcode aus LOINC | String | https://loinc.org/
  | Description | Beschreibung der Beobachtung oder des Labors. | String |  
  | Value | Der aufgezeichnete Wert der Beobachtung. | String |  
  | Units | Die Maßeinheiten für den Wert. | String |  
  | Type | Der Datentyp von Value: Text oder numerisch | String |  
Patients | Id | Primärschlüssel. Eindeutiger Identifikator des Patienten. | UUID |  
  | BirthDate | Das Geburtsdatum des Patienten. | Datum (JJJJ-MM-TT) |  
  | DeathDate | Das Datum, an dem der Patient gestorben ist. | Datum (JJJJ-MM-TT) |  
  | SSN | Sozialversicherungsnummer des Patienten. | String |  
  | Drivers | Kennung des Führerscheins des Patienten. | String |  
  | Passport | Kennung des Patientenpasses. | String |  
  | Prefix | Namenspräfix, wie Herr, Frau, Dr., etc. | String |  
  | First | Vorname des Patienten. | String |  
  | Last | Nachname des Patienten. | String |  
  | Suffix | Namenszusatz, z. B. PhD, MD, JD, usw. | String |  
  | Maiden | Mädchenname der Patientin. | String |  
  | Marital | Familienstand. M ist verheiratet, S ist ledig. Derzeit keine   Unterstützung für Scheidung (D) oder Verwitwung (W) | String |  
  | Race | Beschreibung der primären Rasse des Patienten. | String |  
  | Ethnicity | Beschreibung der primären ethnischen Zugehörigkeit des Patienten. | String |  
  | Gender | Geschlecht. M ist männlich, F ist weiblich. | String |  
  | BirthPlace | Name der Stadt, in der der Patient geboren wurde. | String |  
  | Address | Adresse des Patienten ohne Kommas oder Zeilenumbrüche. | String |  
  | City | Adresse des Patienten - Stadt. | String |  
  | State | Adresse des Patienten - Bundesland. | String |  
  | County | Adresse des Patienten - Landkreis | String |  
  | Zip | Die Postleitzahl des Patienten. | String |  
  | Lat | Breitengrad der Adresse des Patienten. | Numerisch |  
  | Lon | Längengrad der Adresse des Patienten. | Numerisch |  
  | Healthcare_Expenses | Die gesamten Lebenszeitkosten der Gesundheitsfürsorge für den Patienten   (d. h. was der Patient bezahlt hat). | Numerisch |  
  | Healthcare_Coverage | Die gesamten Lebenszeitkosten für Gesundheitsleistungen, die von den   Kostenträgern übernommen wurden (d. h. was die Versicherung bezahlt hat). | Numerisch |  

</body>
</html>


[Englische Version](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Collected%20Data%20Overview%20_%20EnglishVersion.xlsx)

Die Forschungsdaten werden von Synthea generiert


### C. Verarbeitungsschritte der Rohdaten und Datenanalyse
Transkription, Bereinigung, Anonymisierung

Die statistische Analyse erfolgt mit Python und SQL. 