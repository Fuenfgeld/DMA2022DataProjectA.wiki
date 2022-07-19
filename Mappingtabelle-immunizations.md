Spaltenname | Datentyp | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- |
immunization_code | INTEGER PRIMARY KEY AUTOINCREMENT | Impfdatum | SourceDB | od_immunizations |  |
DATE | DATE | Impfdatum | SourceDB | od_immunizations | Date |
PATIENT | STRING | Fremdschlüssel zum Patienten. | SourceDB | od_immunizations | Patient |
ENCOUNTER | STRING | Fremdschlüssel zum Encounter, in dem die Impfung verabreicht wurde. | SourceDB | od_immunizations | Encounter |
CODE | STRING | Immunisierungscode von CVX. | SourceDB | od_immunizations | Code |
DESCRIPTION | STRING | Beschreibung der Schutzimpfung. | SourceDB | od_immunizations | Description |
BASE_COST | INT | Die Einzelpostenkosten der Impfung. | SourceDB | od_immunizations | Cost |
PATIENT | FOREIGN KEY REFERENCE | Fremdschlüssel zum Patienten | SourceDB | od_patients | Id |
Encounter | FOREIGN KEY REFERENCE | Fremdschlüssel zum Encounter | SourceDB | od_encounters | Id |