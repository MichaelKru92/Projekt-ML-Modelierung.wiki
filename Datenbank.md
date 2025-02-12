Die Pipeline zur Datenexploration, Datenvorverarbeitung, Erstellung einer SQL Datenbank, Befüllung der Datenbank findet sich in den Schritt für Schritt-files unter "Code". 
Im ersten Schritt wurden die in einer zip-Datei im Repository unter Rohdaten(CSV) abgelegten Ordner extrahiert entpackt und untersucht. Im Anschluss wurden die Daten aus dem Allergy Datenset für einen Überblick explorativ analaysiert. Hier wurden die häufigsten Top 10 Attribute folgender Parameter visualisiert: Allergien, Careplans, Diagnosis, Hauptdiagnose, Devices, Bildgebung, Impfungen, Medikamente, Untersuchungen, Gesundheitseinrichtung Name, Gesundheitseinrichtung ZIP, Geschlechtsverteilung, Prozeduren, Spezialisierungen. 

Danach wurden Tabellen, passend zu den CSV Dateien aus dem Allergy Datensatz mit sqlite3 angelegt. 

Diese Tabellen wurden dann in einer ETL Pipeline mit den Daten aus den CSV Dateien befüllt. Die Dokumentation des ETL Prozesses ist in den unter Code Schritt 1 bis 7 nachzuvollziehen. In diesem Rahmen wurden die Daten manipuliert Null-Werte teils entfernt oder durch Median-Werte ersetzt und auf Duplikate geprüft. Außerdem wurden sinnvolle Aggregationen gebildet wie Anzahl der Medikamente, Impfungen, Prozeduren pro Fall sowie BMI und Alter des Patienten. Die Aggregate wurden in eine neu angelegte Faktentabelle encounters_final als neue Spalten eingepflegt.

Den kompletten Code zum ausführen findet sich unter Schritt_7_ETL_Pipeline_komplett.





