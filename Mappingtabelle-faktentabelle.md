Spaltenname | Datentyp | Beschreibung | Eigenschaft | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- | -- |
patient_ID | STRING | Primärschlüssel. Eindeutiger Identifikator des Patienten | FOREIGN KEY | SQL_Datawarehouse | Mappingtabelle patients | Id |
careplan_ID | INT | Primärer Schlüssel. Eindeutiger Identifikator des Pflegeplans | FOREIGN KEY | SQL_Datawarehouse | Mappingtabelle careplans | Id |
condition_id | INT | Primärer Schlüssel. Eindeutiger Identifikator der Diagnose | FOREIGN KEY | SQL_Datawarehouse | Mappingtabelle conditions | condition_code |
immunization_code | INT | Immunisierungscode von CVX | FOREIGN KEY | SQL_Datawarehouse | Mappingtabelle immunizations | immunization_code |
VALUE | STRING | Code aus SNOMED-CT(careplans)/SNOMED-CT(conditions)/CVX(immunizations)/LOINC(observations) |  | SQL_Datawarehouse | Mappingtabelle careplans, Mappingtabelle conditions, Mappingtabelle immunizations, Mappingtabelle observations | Code |
START | DATE | Das Datum, an dem Pflegeplan/Diagnose/Impfung/Beobachtung initiiert wurde. | | SQL_Datawarehouse | Mappingtabellen: careplans, conditions, immunizations, observations | Start, Date |
STOP | DATE | Gegebenenfalls das Datum, an dem Pflegeplan/Diagnose endet. |  | SQL_Datawarehouse | Mappingtabellen: careplans, conditions | Stop |
observation_code | INT | Beobachtung oder Laborcode aus LOINC | FOREIGN KEY | SQL_Datawarehouse | Mappingtabelle observations | observation_code |