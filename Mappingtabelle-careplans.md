In dieser Tabelle sind sämtliche Patientenbezogene Daten, welche für die Pflegeplanung und deren Ziele notwendig sind, enthalten. Diese ist Teil unseres [Sternschemas](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Entwurf_Sternschema(1).pdf)


Spaltenname | Datentyp | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- |-- | -- | -- |
Id | STRING PRIMARY KEY | Primärer Schlüssel. Eindeutiger Identifikator des Pflegeplans. | SourceDB | od_careplans | Id |
START | DATE | Datum Pflegeplanbeginn | SourceDB | od_careplans | Start |
STOP | DATE | Datum Pflegeplanende | SourceDB | od_careplans | Stop |
PATIENT | STRING | Fremdschlüssel zum Patienten. | SourceDB | od_careplans | Patient |
ENCOUNTER | STRING | Fremdschlüssel zum Encounter, bei dem der Pflegeplan initiiert wurde. | SourceDB | od_careplans | Encounter |
CODE | STRING | Code aus SNOMED-CT | SourceDB | od_careplans | Code |
DESCRIPTION | STRING | Beschreibung des Pflegeplans. | SourceDB | od_careplans | Description |
REASONCODE | STRING | Diagnoseschlüssel aus SNOMED-CT, auf den sich dieser Versorgungsplan bezieht. | SourceDB | od_careplans | ReasonCode |
REASONDESCRIPTION | STRING | Beschreibung des Grundcodes (ReasonCode). | SourceDB | od_careplans | ReasonCescription |
PATIENT | STRING FOREIGN KEY | Fremdschlüssel zum Patienten. | SourceDB | od_patients | Id |
Encounter | STRING FOREIGN KEY | Fremdschlüssel zum Encounter, bei dem der Pflegeplan initiiert wurde. | SourceDB | od_encounters | Id |

