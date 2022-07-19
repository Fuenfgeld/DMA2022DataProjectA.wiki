Patientendaten als Masterdatei in unserem [Sternschema](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Entwurf_Sternschema(1).pdf)


Spaltenname | Datentyp | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte |
-- | -- | -- | -- | -- | -- |
Id | STRING PRIMARY KEY | Primärschlüssel. Eindeutiger Identifikator des Patienten. | SourceDB | od_patients | Id |
BIRTHDATE| DATE | Das Geburtsdatum des Patienten. | SourceDB | od_patients | BirthDate |
DEATHDATE | DATE | Das Datum, an dem der Patient gestorben ist. | SourceDB | od_patients | DeathDate |
SSN | STRING | Sozialversicherungsnummer des Patienten. | SourceDB | od_patients | SSN |
DRIVERS | STRING | Kennung des Führerscheins des Patienten. | SourceDB | od_patients | Drivers |
PASSPORT | STRING | Kennung des Patientenpasses. | SourceDB | od_patients | Passport |
PREFIX | STRING | Namenspräfix, wie Herr, Frau, Dr., etc. | SourceDB | od_patients | Prefix |
FIRST | STRING | Vorname des Patienten | SourceDB | od_patients | First |
LAST | STRING | Nachname des Patienten. | SourceDB | od_patients | Last |
SUFFIX | STRING | Namenszusatz, z. B. PhD, MD, JD, usw. | SourceDB | od_patients | Suffix |
MAIDEN | STRING | Mädchenname der Patientin. | SourceDB | od_patients | Maiden |
MARITAL | STRING | Familienstand. M ist verheiratet, S ist ledig. Derzeit keine Unterstützung für Scheidung (D) oder Verwitwung (W) | SourceDB | od_patients | Marital |
RACE | STRING | Beschreibung der primären Rasse des Patienten. | SourceDB | od_patients | Race |
ETHNICITY | STRING | Beschreibung der primären ethnischen Zugehörigkeit des Patienten. | SourceDB | od_patients | Ethnicity |
GENDER | STRING | Geschlecht. M ist männlich, F ist weiblich. | SourceDB | od_patients | Gender |
BIRTHPLACE | STRING | Name der Stadt, in der der Patient geboren wurde. | SourceDB | od_patients | BirthPlace |
ADDRESS | STRING | Adresse des Patienten ohne Kommas oder Zeilenumbrüche. | SourceDB | od_patients | Address |
CITY | STRING | Adresse des Patienten - Stadt. | SourceDB | od_patients | City |
STATE | STRING | Adresse des Patienten - Bundesland. | SourceDB | od_patients | State |
COUNTY | STRING | Adresse des Patienten - Landkreis | SourceDB | od_patients | County |
ZIP | STRING | Die Postleitzahl des Patienten. | SourceDB | od_patients | Zip |
LAT | INT | Breitengrad der Adresse des Patienten. | SourceDB | od_patients | Lat |
LON | INT | Längengrad der Adresse des Patienten. | SourceDB | od_patients | Lon |
HEALTHCARE_EXPENSES | INT | Die gesamten Lebenszeitkosten der Gesundheitsfürsorge für den Patienten (d. h. was der Patient bezahlt hat). | SourceDB | od_patients | Healthcare_Expenses |
HEALTHCARE_COVERAGE | INT | Die gesamten Lebenszeitkosten für Gesundheitsleistungen, die von den Kostenträgern übernommen wurden (d. h. was die Versicherung bezahlt hat). | SourceDB | od_patients | Healthcare_Coverage |
