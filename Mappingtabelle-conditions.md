Spaltenname | Datentyp | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- |
condition_code | INTEGER PRIMARY KEY AUTOINCREMENT | - | - | - | - |
START | DATE |  |  | od_conditions | start |
STOP | DATE |  |  | od_conditions | stop |
PATIENT | STRING |  |  | od_conditions | patient_id |
ENCOUNTER | STRING |  |  | od_conditions | encounter_id |
CODE | STRING |  |  | od_conditions | code |
DESCRIPTION | STRING |  |  | od_conditions | description |
PATIENT | STRING FOREIGN KEY |  |  | patients | Id |
Encounter | STRING FOREIGN KEY |  |  | encounters | Id |