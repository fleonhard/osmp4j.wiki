## Framework

## Datenbank
Diese Anwendung bereitet die OpenStreetMap-Daten für den Import in eine Neo4j Datenbank vor. OpenStreetMap-Daten setzen sich aus einer Vielzahl von verbundenen Knoten mit Informationen zusammen. Diese Informationen lassen sich in einem Graphen darstellen, um so Routen, verbundene Städte oder sonstiges zu ermitteln. Für diesen Anwendungsfall eignet sich eine Graph-Datenbank wie Neo4j perfekt. Mit dieser können Daten mithilfe von Graph-Algorithmen wie A* oder Dijkstra sehr performant durchsucht werden.