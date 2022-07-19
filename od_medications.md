| Spaltenname | Inhalt | Format | Referenz
| -- | -- | -- | --
| Start | Datum und Uhrzeit der Verschreibung des Medikaments. | yyyy-MM-dd'T'HH:mm'Z' | Notation nach ISO 8601 - UTC Date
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
| ReasonCode | Diagnoseschlüssel aus SNOMED-CT, der angibt, warum dieses Medikament   verschrieben wurde. | String | 