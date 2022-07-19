Patientenbezogene Erkrankungszustäände und Diagnosen als Teil des [Sternschemas](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Entwurf_Sternschema(1).pdf)


Spaltenname | Datentyp | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- |
condition_code | INTEGER PRIMARY KEY AUTOINCREMENT | Primärschlüssel | - | - | - |
START | DATE | Diagnosedatum | SourceDB | od_conditions | Start |
STOP | DATE | Gegebenenfalls das Datum, an dem der Zustand behoben wurde. | SourceDB | od_conditions | Stop |
PATIENT | STRING | Fremdschlüssel zum Patienten. | SourceDB | od_conditions | Patient_id |
ENCOUNTER | STRING | Fremdschlüssel zum Encounter, bei dem die Krankheit diagnostiziert wurde. | SourceDB | od_conditions | Encounter_id |
CODE | STRING | Diagnose code aus SNOMED-CT | SourceDB | od_conditions | Code |
DESCRIPTION | STRING | Beschreibung der Erkrankung. | SourceDB | od_conditions | Description |
PATIENT | STRING FOREIGN KEY | Fremdschlüssel zum Patienten. | SourceDB | od_patients | Id |
Encounter | STRING FOREIGN KEY | Fremdschlüssel zum Encounter | SourceDB | od_encounters | Id |