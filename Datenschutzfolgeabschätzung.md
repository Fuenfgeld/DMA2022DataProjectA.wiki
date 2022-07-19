# COVDAF
## Kurzbeschreibung
Im Rahmen dieses Projekts soll die Frage beantwortet werden, ob es einen Zusammenhang zwischen der Influenzaimpfung und der Anzahl der COVID-19 Todesfälle gibt. Zusätzlich soll beantwortet werden, ob verschiedene Ethnien stärker von dem Virus betroffen sind. 

## Personenbezogene Daten
Wir erfassen diverse Personenbezogene Daten wie: 
Name, Geburtstag, Todestag, Ausweisnummer, Geburtsort, vollständige Adresse, austehende und bezahlte Kosten, Behandlungspläne, Symptome, Impfstatus, Arzneimitteleinnahme und Labor sowie Vitalwerte. Die Daten werden anonymisiert in einer SQL-Datenbank gespeichert.

Zugriff hat jede Person mit Zugriff auf diese Git Repository. Die Git Repository ist auf "privat" eingestellt, sodass nur eingeladene Personen die Daten einsehen können.

## Risiken
### Datenverlust:
Die Daten könnten durch Angriffe oder Ausnutzen von Schwachstelle in die Hände von Dritten gelangen.
Datenverlust beispielweiße durch Beschädigung kann das Forschungsprojekt gefährden. 
### Datenmissbrauch:
Die Daten können für illegale Aktivitäten genutzt werden, wie beispielweiße Identitätsdiebstahl.
Die Daten können zur Manipulation von Personen genutzt werden, die zufällig den selben Namen wie Personen aus den synthetischen Daten haben.

## Grad des Risikos

## Schutzmaßnahmen
Die IT-Infrastruktur wird von Sicherheitsexperten analysiert. Es dürfen keine persönlichen Rechner genutzt werden. Daten werden nur über verschlüsselte, geschlossene Netzewerke übertragen.
 
Die Risikoanalysematrix ist [hier](https://docs.google.com/document/d/1TL1GiVcZV7SYScxTeugSWvVrc8sAGD7_7kxQAT9xIfg/edit?usp=sharing) zu finden.

## Risikoanalysematrix 

#### Risikogefährdungsmatrix
|<!-- -->|<!-- -->|<!-- -->|<!-- -->|<!-- -->|<!-- -->|
|--------------|---------------|----------------------|--------------|----------------|--------|
| Katastrophal | 🟢             | 🔴4                   | 🔴2           | 🔴              | 🔴3     |
| Kritisch     | 🟢             | 🟡                    | 🔴            | 🔴              | 🔴      |
| geringfügig  | 🟢             | 🟢1                   | 🟡1           | 🟡              | 🔴      |
| unwesentlich | 🟢             | 🟢                    | 🟢            | 🟢              | 🟡      |
|              | unvorstellbar | entfernt vorstellbar | gelegentlich | wahrscheinlich | häufig |

#### Gefährdungen
|<!-- -->|<!-- -->|
|----|----------------------------------------|
| G1 | Daten landen in den Händen von Dritten |
| G2 | Daten werden unbrauchbar               |
| G3 | Kein Zugriff mehr auf Daten            |

#### Wahrscheinlichkeiten
|<!-- -->|<!-- -->|
|----|----------------------------------------|
| (5) häufig | in 10% der Projekte |
| (4) wahrscheinlich | in 1% der Projekte|
| (3) gelegentlich | in 0,1% der Projekte|
| (2) entfernt vorstellbar | in 0,01% der Projekte|
| (1) unvorstellbar| in 0,001% der Projekte|


#### Schweregrad
|<!-- -->|<!-- -->|
|----|----------------------------------------|
| (4) katastrophal | Projekt ist nicht mehr durchführbar oder es werden Existenzen zerstört |
| (3) kritisch| es entsteht hoher finanzieller Schaden oder das Projekt wird stark verzögert|
| (2) geringfügig | es entsteht geringer finanzieller Schaden (<100€)|
| (1) unwesentlich | es entsteht kein Schaden|



#### Ursachen
|<!-- -->|<!-- -->|
|----|----------------------------------------|
| U1 | Es wird keine Identitätsprüfung vor der Datenweitergabe durchgeführt |
| U2 | es besteht eine Sicherheitslücke im Netzwerk|
| U3 | keine redundante Datenhaltung|
| U4 | Manipulation|
| U5 |menschliches Versagen (durch Übermüdung oder Unwissenheit)|
| U6 | technischer Defekt|


#### Maßnahmen
|<!-- -->|<!-- -->|
|----|----------------------------------------|
| M1 | Daten Pseudonymisieren |
| M2 | Daten Passwortgeschützt komprimieren|
| M3 | Backup bei anderem Git-Anbieter|

#### Risikobeherrschung
| Gefährdung | Ursache | Schweregrad | Wahrscheinlichkeit | B | Maßnahme zur Risikobeherrschung | S | W | B |
|------------|---------|------------|--------------------|---|---------------------------------|---|---|---|
| G1         | U1      | 2          | 3                  |🟡| M1, M2                          | 2 | 2 | 🟢  |
| G1         | U2      | 2          | 2                  |  🟢 | -                               | 2 | 2 | 🟢  |
| G1         | U5      | 2          | 5                  |  🔴 | M1, M2                          | 2 | 4 | 🟡 |
| G2         | U4      | 4          | 2                  | 🔴  | M3                              | 1 | 2 |  🟢 |
| G2         | U5      | 4          | 5                  |  🔴 | M3                              | 1 | 4 | 🟢  |
| G2         | U6      | 4          | 3                  | 🔴  | M3                              | 1 | 3 | 🟢  |
| G3         | U2      | 4          | 2                  |🔴   | M3                              | 1 | 2 |  🟢 |
| G3         | U3      | 4          | 2                  |  🔴 | M3                              | 1 | 2 |  🟢 |
| G3         | U4      | 4          | 2                  |  🔴 | M3                              | 1 | 2 |  🟢 |
| G3         | U5      | 4          | 5                  |  🔴 | M3                              | 1 | 5 | 🟡  |
| G3         | U6      | 4          | 3                  |  🔴 | M3                              | 1 | 3 |  🟢 |

#### Nach Risikobeherrschung
|<!-- -->|<!-- -->|<!-- -->|<!-- -->|<!-- -->|<!-- -->|
|--------------|---------------|----------------------|--------------|----------------|--------|
| Katastrophal | 🟢             | 🔴                  | 🔴           | 🔴              | 🔴     |
| Kritisch     | 🟢             | 🟡                    | 🔴            | 🔴              | 🔴      |
| geringfügig  | 🟢             | 🟢2                   | 🟡           | 🟡1              | 🔴      |
| unwesentlich | 🟢             | 🟢4                    | 🟢2            | 🟢1              | 🟡1      |
|              | unvorstellbar | entfernt vorstellbar | gelegentlich | wahrscheinlich | häufig |

