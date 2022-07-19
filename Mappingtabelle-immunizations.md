Patientenbezogene Impfdaten als Teil des [Sternschemas](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Entwurf_Sternschema(1).pdf)


Spaltenname | Datentyp | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- |
immunization_code | INTEGER PRIMARY KEY AUTOINCREMENT | Primärschlüssel für Impfungen | - | - | - |
DATE | DATE | Impfdatum | SourceDB | od_immunizations | Date |
PATIENT | STRING | Fremdschlüssel zum Patienten. | SourceDB | od_immunizations | Patient |
ENCOUNTER | STRING | Fremdschlüssel zum Encounter, in dem die Impfung verabreicht wurde. | SourceDB | od_immunizations | Encounter |
CODE | STRING | Immunisierungscode von CVX. | SourceDB | od_immunizations | Code |
DESCRIPTION | STRING | Beschreibung der Schutzimpfung. | SourceDB | od_immunizations | Description |
BASE_COST | INT | Die Einzelpostenkosten der Impfung. | SourceDB | od_immunizations | Cost |
PATIENT | FOREIGN KEY REFERENCE | Fremdschlüssel zum Patienten | SourceDB | od_patients | Id |
Encounter | FOREIGN KEY REFERENCE | Fremdschlüssel zum Encounter | SourceDB | od_encounters | Id |