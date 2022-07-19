| Spaltenname | Inhalt | Format | Referenz
| -- | -- | -- | --
|Id | Primärer Schlüssel. Eindeutiger Identifikator des Pflegeplans. | UUID |  
|Start | Das Datum, an dem der Pflegeplan initiiert wurde. | Datum (JJJJ-MM-TT) |  
|Stop | Gegebenenfalls das Datum, an dem der Betreuungsplan endet. | Datum (JJJJ-MM-TT) |  
|Patient | Fremdschlüssel zum Patienten. | UUID |  
|Encounter | Fremdschlüssel zum Encounter, bei dem der Pflegeplan initiiert wurde. | UUID |  
|Code | Code aus SNOMED-CT | String | https://bioportal.bioontology.org/ontologies/SNOMEDCT/
|Description | Beschreibung des Pflegeplans. | String |  
|ReasonCode | Diagnoseschlüssel aus SNOMED-CT, auf den sich dieser Versorgungsplan   bezieht. | String | https://bioportal.bioontology.org/ontologies/SNOMEDCT/
|ReasonDescription | Beschreibung des Grundcodes (ReasonCode). | String |  