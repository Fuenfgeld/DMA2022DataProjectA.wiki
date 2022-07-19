Spaltenname | Datentyp | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- |
Id | STRING | PRIMARY KEY | SourceDB | od_careplans | id |
START | DATE |  | SourceDB | od_careplans | start |
STOP | DATE |  | SourceDB | od_careplans | stop |
PATIENT | STRING | FOREIGN KEY | SourceDB | od_careplans | patient_id |
ENCOUNTER | STRING | FOREIGN KEY | SourceDB | od_careplans | encounter_id |
CODE | STRING |  | SourceDB | od_careplans | code |
DESCRIPTION | STRING |  | SourceDB | od_careplans | description |
REASONCODE | STRING |  | SourceDB | od_careplans | reasoncode |
REASONDESCRIPTION | STRING |  | SourceDB | od_careplans | reasondescription |

