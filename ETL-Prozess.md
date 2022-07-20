# Einleitung
ETL ist ein Prozess, bei welchem Daten aus (unterschiedlich) strukturierten Datenquellen aufbereitet, bereinigt und in einer Zieldatenbank gespeichert werden. ETL steht hierbei für die folgenden Verarbeitungsschritte:
* **Extraktion** der relevanten Daten aus verschiedenen Quellen
* **Transformation** der Daten in das Schema/Format der Zieldatenbank
* **Laden** der Daten in die Zieldatenbank

Für das Projekt COFDAF wurden diese Schritte wie folgt durchgeführt:
1. Identifikation der benötigten Daten sowie Überprüfung dieser Daten auf Redundanzen bzw. Unstimmigkeiten. Details und Ergebnisse dieses Bearbeitungsschrittes können auf der Seite [Datenintegrität und Datenqualität](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Datenqualit%C3%A4t-und-Datenintegrit%C3%A4t) eingesehen werden. 
2. Identifikation sicherheitskritischer Informationen und Aufstellung einer [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Datenschutzfolgeabsch%C3%A4tzung) inklusive Risikoanalyse. Aufstellen und Umsetzen geeigneter Maßnahmen, wie Bspw. die Anonymisierung von Patientendaten, um das festgestellte Sicherheitsrisiko zu senken. 
3. Identifikation von Abhängigkeiten innerhalb der ausgewählten Forschungsdaten. Eine Dokumentation hierüber findet sich in den [Quelldaten](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Quelldaten)
4. Auswahl eines geeigneten Datenschemas ([Sternschema](https://github.com/Fuenfgeld/DMA2022DataProjectA/blob/main/Dokumentation/Entwurf_Sternschema.pdf)). Identifikation, Entscheidung und Durchführung der notwendigen Schritte für die [Transformation](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Mappingtabelle-faktentabelle) der Daten in das ausgewählte Datenschema.   


# Dokumentation der Schritte
## Identifikation der benötigten Forschungsdaten
Für die Beantwortung unserer [Forschungsfrage](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Forschungsfrage) betrachten wir aus den gesamten [Quelldaten](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Beschreibung-der-zu-erhebenden-Forschungsdaten) lediglich den Diagnoseordner `Covid-19` und die [hier](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Quelldaten) beschriebenen ausgewählten Tabellen.

## Sicherheitskritische Informationen und Maßnahmen
Die erfassten Sicherheitsrisiken sowie die nötigen Maßnahmen finden sich wie oben beschrieben in der [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Datenschutzfolgeabsch%C3%A4tzung). 
Für die Verschleierung der Daten ([Datenschutzfolgeabschätzung-Maßnahmen: M1](https://github.com/Fuenfgeld/DMA2022DataProjectA/wiki/Datenschutzfolgeabsch%C3%A4tzung)) wird aus den Werten mit denen es möglich ist eine Person zu identifizieren ein [Hash](https://de.wikipedia.org/wiki/Hashfunktion) gebildet. 


# Datenmodell nach ETL-Prozess