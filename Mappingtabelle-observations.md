Patientenbezogene Messwerte wie Laborparameter und Vitalzeichen als Teil des [Sternschemas](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Entwurf_Sternschema(1).pdf)


Spaltenname | Datentyp | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- |
observation_code | INTEGER PRIMARY KEY AUTOINCREMENT | Primärschlüssel | - | - | - |
DATE | DATE | Datum und Uhrzeit, zu der die Beobachtung durchgeführt wurde. | SourceDB | od_observations | Date |
PATIENT | STRING | Fremdschlüssel zum Patienten. | SourceDB | od_observations | Patient |
ENCOUNTER | STRING | Fremdschlüssel für die Begegnung, in der die Beobachtung durchgeführt wurde. | SourceDB | od_observations | Encounter |
CODE | STRING | Beobachtung oder Laborcode aus LOINC | SourceDB | od_observations | Code |
DESCRIPTION | STRING | Beschreibung der Beobachtung oder des Labors. | SourceDB | od_observations | Description |
VALUE | STRING | Der aufgezeichnete Wert der Beobachtung. | SourceDB | od_observations | Value |
UNITS | STRING | Die Maßeinheiten für den Wert. | SourceDB | od_observations | Units |
TYPE | STRING | Der Datentyp von Value: Text oder numerisch | SourceDB | od_observations | Type |
PATIENT | FOREIGN KEY REFERENCES | Fremdschlüssel zum Patienten. | SourceDB | od_patients | Id |
Encounter | FOREIGN KEY REFERENCES | Fremdschlüssel für die Begegnung, in der die Beobachtung durchgeführt wurde. | SourceDB | od_encounters | Id |