Spaltenname | Datentyp | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- |
observation_code | INTEGER PRIMARY KEY AUTOINCREMENT | Primärschlüssel | - | - | - |
DATE | DATE |  | SourceDB | od_observations | Date |
PATIENT | STRING |  | SourceDB | od_observations | Patient |
ENCOUNTER | STRING |  | SourceDB | od_observations | Encounter |
CODE | STRING |  | SourceDB | od_observations | Code |
DESCRIPTION | STRING |  | SourceDB | od_observations | Description |
VALUE | STRING |  | SourceDB | od_observations | Value |
UNITS | STRING |  | SourceDB | od_observations | Units |
TYPE | STRING |  | SourceDB | od_observations | Type |
PATIENT | FOREIGN KEY REFERENCES |  | SourceDB | od_patients | Id |
Encounter | FOREIGN KEY REFERENCES |  | SourceDB | od_encounters | Id |