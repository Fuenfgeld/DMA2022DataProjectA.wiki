# Beschreibung der zu erhebenden Forschungsdaten
Voraussetzung: 

* Einverständniserklärungen: Werden nicht benötigt, da es sich um künstliche Daten handelt

* Folgende Variablen werden erhoben: 
   * Careplans
      * ID
      * Behandlungsdatum (start und stop)
      * Encounter 
      * Code
      * Beschreibung
      * Grund für die Behandlung (als Code)
      * Beschreibung für den Code
   * Symptome
      * Datum (Start und stop)
      * Patient
      * Encounter
      * Code
      * Beschreibung
   * Immunisierung
      * Datum
      * Patient
      * Encounter
      * Code
      * Beschreibung
      * Kosten
   * Arzneimittelgabe
      * Datum (Start und Stop)
      * Patient
      * Wer zahlt für die Behandlung
      * Encounter
      * Code
      * Beschreibung
      * Kosten
      * Kostenübernahme
      * Dosierung
      * Gesamtkosten
      * Ursache (Code)
      * Ursache (Beschreibung)
   * Labor und Vitalwerte
      * Datum
      * Patient
      * Encounter
      * Code
      * Beschreibung
      * Wert
      * Einheit
      * Datentyp (text, zahl, ...)
   * Patient
      * ID
      * Geburtsdatum
      * Sterbedatum
      * SSN
      * Drivers?
      * Ausweisnummer
      * Anrede
      * Vorname
      * Nachname
      * Suffix
      * Geburtsort
      * Adresse 
      * Stadt
      * Bundesstaat
      * Landkreis
      * PLZ
      * Latitute
      * Longitute
      * Austehende Gesundheitskosten
      * Bezahlte Gesundheitskosten
 

* Die Forschungsdaten werden von Synthea generiert


### B. Verarbeitungsschritte der Rohdaten und Datenanalyse
Transkription, Bereinigung, Anonymisierung

Die statistische Analyse erfolgt mit Python und SQL. 