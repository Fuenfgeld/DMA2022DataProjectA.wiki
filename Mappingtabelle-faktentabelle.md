Die Faktentabelle ist das zentrale Element in unserem erstellten [Sternschema](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Entwurf_Sternschema(1).pdf). Sie enthält sämtliche Referenzen zu den weiteren benötigten Tabellen.


Spaltenname | Datentyp | Beschreibung | Eigenschaft | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- | -- |
patient_ID | STRING | Primärschlüssel. Eindeutiger Identifikator des Patienten | FOREIGN KEY | SQL_Datawarehouse | [Mappingtabelle patients](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Mappingtabelle-patients) | Id |
careplan_ID | INT | Primärer Schlüssel. Eindeutiger Identifikator des Pflegeplans | FOREIGN KEY | SQL_Datawarehouse | [Mappingtabelle careplans](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Mappingtabelle-careplans) | Id |
condition_id | INT | Primärer Schlüssel. Eindeutiger Identifikator der Diagnose | FOREIGN KEY | SQL_Datawarehouse | [Mappingtabelle conditions](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Mappingtabelle-conditions) | condition_code |
immunization_code | INT | Immunisierungscode von CVX | FOREIGN KEY | SQL_Datawarehouse | [Mappingtabelle immunizations](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Mappingtabelle-immunizations) | immunization_code |
VALUE | STRING | Code aus SNOMED-CT(careplans)/SNOMED-CT(conditions)/CVX(immunizations)/LOINC(observations) |  | SQL_Datawarehouse | Mappingtabellen: [careplans](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Mappingtabelle-careplans), [conditions](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_conditions), [immunizations](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_immunizations), [observations](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Mappingtabelle-observations) | Code |
START | DATE | Das Datum, an dem Pflegeplan/Diagnose/Impfung/Beobachtung initiiert wurde. |  | SQL_Datawarehouse | Mappingtabellen: [careplans](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Mappingtabelle-careplans), [conditions](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_conditions), [immunizations](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_immunizations), [observations](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Mappingtabelle-observations) | Start, Date |
STOP | DATE | Gegebenenfalls das Datum, an dem Pflegeplan/Diagnose endet. |  | SQL_Datawarehouse | Mappingtabellen: [careplans](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Mappingtabelle-careplans), [conditions](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/od_conditions) | Stop |
observation_code | INT | Beobachtung oder Laborcode aus LOINC | FOREIGN KEY | SQL_Datawarehouse | [Mappingtabelle observations](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Mappingtabelle-observations) | observation_code |


