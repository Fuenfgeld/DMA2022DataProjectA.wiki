Spaltenname | Datentyp | Beschreibung | Eigenschaft | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- | -- |
patient_ID | STRING |  | FOREIGN KEY | SourceDB | od_patients | Id |
careplan_ID | INT |  | FOREIGN KEY | SourceDB | od_careplans |  |
condition_id | INT |  | FOREIGN KEY | SourceDB | od_conditions |  |
immunization_code | INT |  | FOREIGN KEY | SourceDB | od_immunizations |  |
VALUE | STRING |  |  | SourceDB |  |  |
START | DATE |  |  | SourceDB |  |  |
STOP | DATE |  |  | SourceDB |  |  |
observation_code | INT |  | FOREIGN KEY | SourceDB | od_observations |  |