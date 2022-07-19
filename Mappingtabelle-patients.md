Spaltenname | Datentyp | Beschreibung | Eigenschaft | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- | -- |
patient_ID | STRING |  | FOREIGN KEY | SourceDB | od_patients | Id |
careplan_ID | INT |  | FOREIGN KEY | SourceDB | od_careplans | Id |
condition_id | INT |  | FOREIGN KEY | SourceDB | od_conditions | condition_code |
immunization_code | INT |  | FOREIGN KEY | SourceDB | od_immunizations | immunization_code |
VALUE | STRING |  |  | SourceDB |  |  |
START | DATE |  |  | SourceDB |  |  |
STOP | DATE |  |  | SourceDB |  |  |
observation_code | INT |  | FOREIGN KEY | SourceDB | od_observations | observation_code |