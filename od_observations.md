| Spaltenname | Inhalt | Format | Referenz
| -- | -- | -- | --
| Date | Datum und Uhrzeit, zu der die Beobachtung durchgeführt wurde. | yyyy-MM-dd'T'HH:mm'Z' | Notation nach ISO 8601 - UTC Date
| Patient | Fremdschlüssel zum Patienten. | UUID |  
| Encounter | Fremdschlüssel für die Begegnung, in der die Beobachtung durchgeführt   wurde. | UUID |  
| Code | Beobachtung oder Laborcode aus LOINC | String | https://loinc.org/
| Description | Beschreibung der Beobachtung oder des Labors. | String |  
| Value | Der aufgezeichnete Wert der Beobachtung. | String |  
| Units | Die Maßeinheiten für den Wert. | String |  
| Type | Der Datentyp von Value: Text oder numerisch | String |  