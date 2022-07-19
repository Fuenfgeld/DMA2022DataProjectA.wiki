Spaltenname | Datentyp | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- |
condition_code | INTEGER PRIMARY KEY AUTOINCREMENT | Primärschlüssel | - | - | - |
START | DATE | Diagnosedatum |  | od_conditions | Start |
STOP | DATE | Gegebenenfalls das Datum, an dem der Zustand behoben wurde. |  | od_conditions | Stop |
PATIENT | STRING | Fremdschlüssel zum Patienten. |  | od_conditions | Patient_id |
ENCOUNTER | STRING | Fremdschlüssel zum Encounter, bei dem die Krankheit diagnostiziert wurde. |  | od_conditions | Encounter_id |
CODE | STRING | Diagnose code aus SNOMED-CT |  | od_conditions | Code |
DESCRIPTION | STRING | Beschreibung der Erkrankung. |  | od_conditions | Description |
PATIENT | STRING FOREIGN KEY |  |  | patients | Id |
Encounter | STRING FOREIGN KEY |  |  | encounters | Id |