## Speichern der Daten
1. Die Daten werden in diesem Github Repo im Ordner (Daten)[https://github.com/Fuenfgeld/DMA2022DataProjectA/tree/main/Daten] aufbewahrt, sowie zusätzlich in einem zweiten Repo als Backup
2. Die Sicherheit wird hierbei durch Github gewährleistet.

## Entwicklung
Die Entwicklung der Software geschieht gemeinsam über Github

## Hardware
Es wurde ein Rechner mit 16Gb RAM und einem Intel Core i5-8600k (sechs Kerne) verwendet. Weitere Spezifikationen, wie beispielweise die Grafikkarte sind nicht von belang, da sie nicht für die Berechnung verwendet wurden.

## Ausführen des Codes
Der Code wird lokal in einem Jupyter Notebook ausgeführt, jeder mit Zugriff auf die Repo kann den Code ausführen, nachdem die Github Repo geclonet wurde.
Für aussenstehende kann der Code bereitgestellt werden, zusammen mit einer Datenbank, die die Daten anonymisiert enhält. 

Um unseren Code auszuführen muss [Python](https://www.python.org/downloads/) installiert werden. Zum Zeitpunkt der Projekterstellung wurde Python 3.8.9 verwendet.

Zusätzlich müssen die Packages 
1. Jupyter, zum Ausführen der Juypter Notebooks
2. Matplotlib, zum erstellen der Plots
3. Numpy, für die Analyse
4. Pandas, für die Analys
5. Seaborn, zum erstellen von Plots

installiert werden. Hierfür kann die [Requirements.txt](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/requirements.txt) genutzt werden. Zum insallieren der Packages wird pip in Verbindung mit einem Virtual Environment empfohlen. 

Schritt 1 und 2 entfallen, falls eine Datenbank anstatt der Rohdaten zur Verfügung gestellt wurde. Die im vorherigen Abschnitt erwähnten Packages müssen für das Ausführen installiert sein.

1. Nach dem Clonen der Repo muss zuerst die Datei [create_data_warehouse.ipynb](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Code/create_data_warehouse.ipynb) ausgeführt werden. 
2. Durch das Ausführen der [Testdatei](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Testing/unittests.py) kann bestätigt werden, dass alle Daten erfolgreich übertragen wurden.
3. Nun kann das [Analyse-Notebook](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Code/analyse.ipynb) asugeführt werden, um die Analys nachzuvollziehen. 
