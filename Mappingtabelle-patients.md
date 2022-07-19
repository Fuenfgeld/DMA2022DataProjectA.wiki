Spaltenname | Datentyp | Beschreibung | Eigenschaft | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- | -- |
patient_ID | STRING | Primärschlüssel. Eindeutiger Identifikator des Patienten | FOREIGN KEY | SourceDB | od_patients | Id |
careplan_ID | INT | Primärer Schlüssel. Eindeutiger Identifikator des Pflegeplans | FOREIGN KEY | SourceDB | od_careplans | Id |
condition_id | INT | Diagnose code aus SNOMED-CT | FOREIGN KEY | SourceDB | od_conditions | condition_code |
immunization_code | INT | Immunisierungscode von CVX | FOREIGN KEY | SourceDB | od_immunizations | immunization_code |
VALUE | STRING |  |  | SourceDB |  |  |
START | DATE |  |  | SourceDB |  |  |
STOP | DATE |  |  | SourceDB |  |  |
observation_code | INT | Beobachtung oder Laborcode aus LOINC | FOREIGN KEY | SourceDB | od_observations | observation_code |