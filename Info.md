Dieses Projekt entstand im Rahmen des Moduls *Architektur verteilter Systeme* im 
Software-Engineering Master an der Th Köln. Dieses Projekt wurde im Sommersemester 
2019 von den beiden Studenten Florian Herborn und Sebastian Quast ins Leben gerufen.


**_Motivation:_** 
Das Projekt startete ursprünglich mit einer anderen Zielsetzung. 
Zu Beginn, im SoSe2018, begannen die beiden Studenten mit der Idee 
einer verteilten Verkehrssimulation auf Basis von 
[OpenStreetMaps-Daten](https://wiki.openstreetmap.org/wiki/API_v0.6). 
Ziel war es, die Auslastung der Straßen in einem gegebenen Bereich berechnen 
und darzustellen zu können.

Diese Idee wurde allerdings bei der Bearbeitung eines privaten Projekts noch einmal überdacht, 
da bei diesem deutlich wurde, dass die Transformation von OpenStreetMaps Daten aus dem XML- in das 
CSV-Format, sowie das Filtern auf relevante Daten, um diese dann in eine Datenbank zu importieren, sehr aufwändig ist und mehrere 
Stunden bis Tage dauert. Die Idee zur Lösung dieses Problems war das Verteilen der initialen 
Verarbeitung der Daten auf mehrere Threads und Maschinen, was perfekt zur Zielsetzung des Moduls 
*Architektur verteilter Systeme* passte. Die Studenten hielten daraufhin Rücksprache mit dem 
Betreuenden wissenschaftlichen Mitarbeiter und wechselten das Thema. 

**_Ziel:_** Ziel des Projekts war das Entwickeln eines auf mehrere Maschinen verteilten 
Systems zur initialen Bearbeitung von OpenStreetMaps-Daten, welche im Anschluss in eine Neo4J 
Datenbank importiert werden. Hierbei wurde angestrebt, diesen Vorgang, von einer Bearbeitungsdauer 
von mehreren Stunden, auf einen in annehmbarer Zeit durchführbaren, Vorgang zu minimieren (< 10 min).

Ziel der Bearbeitung war das:
* dynamische Filtern von relevanten Nodes wie: Highways, Cycleways, Waterways etc.
* Löschen der irrelevanten Nodes aus den Wegen
* Entfernen von Duplikaten in den Nodes
* Aufteilen der Wege in Subwege, so dass jeder Weg nur aus zwei Nodes besteht
* Erstellung eines Neo4j-CSV-Import kompatiblen CSV-Files