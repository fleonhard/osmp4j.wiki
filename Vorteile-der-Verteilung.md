## OSM-Limit
Dadurch, dass die Agents auf verschiedenen Systemen ausgeführt werden, wird das Bandbreiten-Limit von OSM nicht so 
schnell erreicht. Dies liegt daran, dass im besten Fall jeder Agent eine eigene IP besitzt.

## Heap-Overflow
Bei der ersten, nicht verteilten, Version dieses Systems, kann es bei größeren Datenmengen zu einem Heap-Overflow.
Dies liegt daran, dass die OSM-Daten für beispielsweise den Regierungsbezirk Köln über 2GB groß sind. Die 
vorherige Lösung für dieses Problem, war das Verwenden von Streams beim Interpretieren der Daten. Dies jedoch ist
ziemlich Aufwändig, da das  XML in diesem Fall manuell interpretiert werden muss. 

Bei der verteilten Variante sind die zu bearbeitenden Bounding-Boxes so klein, dass die damit verbundenen
Daten problemlos in den Heap passen. Deshalb kann durch die Verteilung auf Streams verzichtet werden.

## Nebenläufigkeit
Durch die Verteilung werden die einzelnen Sub-Bounding-Boxes parallel abgearbeitet. Dies führt zu einer
signifikanten Zeitersparnis. Die genaue Zeitersparnis aufgrund der Arbeitsverteilung kann jedoch schwer gemessen
werden, da auf einem System mit wenigen Agents der größte Zeitfaktor das OSM-Limit ist. Es ist jedoch zu erwähnen,
dass die Verarbeitung des Regierungsbezirk Köln in der ersten, nicht verteilten, Variante des Systems über **24 Stunden**
gedauert hat. Die gleiche Art des Preprocessings dauert in dem verteilten System mit 45 Agents ca. **15 Sekunden**.