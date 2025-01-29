Fahrplan des Projektes
***

Zielsetzung: 

Aus dem Synthea Datensatz "Allergy" soll eine ML Model entwickelt werden, welches die Gesundheitsausgaben einer Person basierend auf BMI, Krankenversicherung, Alter und Medikamentenzahl präzise vorhersagen kann. 

Dazu wird besonderer Wert auf folgende Punkte gelegt: 

1. Datenexploration, Datenvorverarbeitung, Erstellung einer SQL Datenbank, Befüllung der Datenbank 
2. Versionierung 
3. Modellierung 
4. Modellvalidierung 



1. Die Pipeline zur Datenexploration, Datenvorverarbeitung, Erstellung einer SQL Datenbank, Befüllung der Datenbank findet sich in dem file "[Synthea_Data_Exploration_Code.ipynb](https://github.com/MichaelKru92/Projekt-ML-Modelierung/blob/main/Synthea_Data_Exploration_Code.ipynb)". 
Im ersten Schritt wurde eine Datenbank mit dem Namen synthea.db angelegt. 
Im Anschluss wurden die Daten aus dem Allergy Datenset für einen Überblick explorativ analaysiert. Hier wurden die Häufigsten Top 10 Attribute folgender Parameter visualisiert: Allergien, Careplans, Diagnosis, Hauptdiagnose, Devices, Bildgebung, Impfungen, Medikamente, Untersuchungen, Gesundheitseinrichtung Name, Gesundheitseinrichtung ZIP, Geschlechtsverteilung, Prozeduren, Spezialisierungen. 

Danach wurden Tabellen, passend zu den CSV Dateien aus dem Allergy Datensatz mit sqlite3 angelegt. 

Diese Tabellen wurden dann in einer ETL Pipeline mit den Daten aus den CSV Dateien befüllt. 

Anschließend wurde eine Implementierung eines Mini-Datawarehouses nach Star Schema.....

Abschließend wurden eine Datenqualitätsprüfung durchgeführt. Hierfür wurden zwei Funktionen definiert. Funktion eins überprüft die angegebene Tabelle basierend auf den angegeben Feldern. Funktion zwei überprüft ... 


2. Die Versionierung findet sich im ...

3. Als Modell wurde ein Machine Learning auf Basis eines Random Forest Regressors trainiert. Der Code findet sich unter ... . Input variables sind hier BMI, Krankenversicherung, Alter und Medikamentenzahl, die die Gesundheitsausgaben einer Person zuverlässig vorhersagen soll. 

4. Das Modell wurde mittels R²-Wert validiert. Hier ergab sich ein Ergebnis von 0.997 mit einer dementsprechend sehr hohen Genauigkeit und einer durchschnittlichen Abweichung von 34.841 USD. 


