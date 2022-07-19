| Spaltenname | Inhalt | Format | Referenz
| -- | -- | -- | --
| Start | Das Datum, an dem die Krankheit diagnostiziert wurde. | Datum (JJJJ-MM-TT) |  
| Stop | Gegebenenfalls das Datum, an dem der Zustand behoben wurde. | Datum (JJJJ-MM-TT) |  
| Patient | Fremdschlüssel zum Patienten. | UUID |  
| Encounter | Fremdschlüssel zum Encounter, bei dem die Krankheit diagnostiziert wurde. | UUID |  
| Code | Diagnose code aus SNOMED-CT | String | https://bioportal.bioontology.org/ontologies/SNOMEDCT/
| Description | Beschreibung der Erkrankung. | String |  