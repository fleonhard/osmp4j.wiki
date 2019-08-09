## Host:

### Filter
* Entgegennehmen der Bounding-Box 
* Entgegennehmen des Splitcounts (z.B 10)
* Splitten der Bounding-Box in Subboxes
* Task in Message-Queue für Preprocessing der Subbox erstellen
* Warten das alle Subboxen bearbeitet wurden

### Duplicates
* Gruppieren nach ID-Start (zb. Ersten 2 Ziffern)
* Task in Message-Queue für Gruppe
* Warten auf Ergebnisse
* Zusammenführen der Dateien/ Gruppen
* (Selbes Vorgehen für Wege)	-


## Agend:
	
### Filter	
* Preprocessing der Subboxen
* Pupliziert Ergebnis
* Observen der Queue

### Duplicates
* Entfernen der Duplicates aus einer Gruppe
* Pupliziert Ergebnis
* Observen der Queue


## Schritte des Preprocessing:

### Relevante Nodes filtern
* Kreuzungen 
* Start- und Endpunkte von Wegen
* Stadtzentrum
  * key -> place = city
* Ortschilder
  * key -> traffic_sign
* Alle nicht relevanten Nodes aus Wegen entfernen
* Aufteilen der Wege in Wege mit nur einem Start- und End-Node