# Neo4J
Diese Anwendung bereitet die OpenStreetMap-Daten für den Import in eine Neo4j Datenbank vor. 
OpenStreetMap-Daten setzen sich aus einer Vielzahl von verbundenen Knoten mit Informationen zusammen. 
Diese Informationen lassen sich in einem Graphen darstellen, um so Routen, verbundene Städte oder 
sonstiges zu ermitteln. Für diesen Anwendungsfall eignet sich eine Graph-Datenbank wie Neo4j perfekt. 
Mit dieser können Daten mithilfe von Graph-Algorithmen wie A* oder Dijkstra sehr hochperformant durchsucht 
werden.

## Import Befehle
### Import nodes
Beispiel:
```
LOAD CSV WITH HEADERS 
FROM "http://192.168.0.192:8080/downloads/exports/OSMExport-nodes-8c6d6409-bb1e-4a98-9ef4-bc7c44d4c423.csv" AS line
CREATE (n:Node {id: line.id, lat: toFloat(line.lat), lon: toFloat(line.lon)})
```

### Import Ways
```
Beispiel:
USING PERIODIC COMMIT 500
LOAD CSV WITH HEADERS 
FROM "http://192.168.0.192:8080/downloads/exports/OSMExport-ways-8c6d6409-bb1e-4a98-9ef4-bc7c44d4c423.csv" AS line
MATCH (start:Node { id: line.start }),(end:Node { id: line.end})
CREATE (start)-[:WAY { id: line.id, osmId: toInt(line.osmId), distance: toFloat(line.distance) }]->(end)
```


## Import eines OSMP4j-Ergebnis:

![Import](img/result-page.png)

## Beispiel Datenbank:

![Import](img/db.png)

![Import](img/db-data.png)

![Import](img/db-json.png)