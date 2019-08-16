Dieses Projekt entstand im Rahmen des Moduls *Architektur verteilter Systeme* im Software-Engineering Master an der Th Köln. Dieses Projekt wurde im Sommersemester 2019 von den beiden Studenten Florian Herborn und Sebastian Quast ins Leben gerufen.


**_Motivation:_** 
Das Projekt startete ursprünglich mit einer anderen Zielsetzung. Zu Beginn, im SoSe2018, begannen die beiden Studenten mit der Idee einer verteilten Verkehrssimulation auf Basis von [Openstreetmaps-Daten] (https://wiki.openstreetmap.org/wiki/API_v0.6). Ziel war es die Auslastung der Straßen in einem gegebenen Bereich berechnen und darzustellen zu können.

Diese Idee wurde allerdings bei der Bearbeitung von einem privaten Projekten noch einmal überdacht, da bei diesem deutlich wurde, dass die Transformation von OpenStreetMaps Daten aus dem XML- in das CSV-Format, um diese dann in eine Datenbank zu importieren, sehr aufwändig ist und mehrere Stunden bis Tage dauert. Die Idee zur Lösung dieses Problems ist das Verteilen der initialen Verarbeitung der Daten auf mehrere Threads und Maschinen. Die Studenten hielten daraufhin Rücksprache mit dem Betreuenden wissenschaftlichen Mitarbeiter und wechselten das Thema. 

**_Ziel:_** Ziel des Projekts war das Entwickeln eines auf mehrere Maschinen verteilten Systems zur Bearbeitung von OpenStreetMaps-Daten, welche im Anschluss in eine Neo4J Datenbank importiert werden. Das Ziel dieses Projekts war diesen Vorgang von einer Bearbeitungsdauer von mehreren Stunden auf eine annehmbare Zeit zu minimieren (> 10 min).