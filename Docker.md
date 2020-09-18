Alle Komponenten der Infrastruktur laufen in Docker und können bequem über 
Docker-Compose gestartet werden. 

Dazu kann das Docker-Compose File unter [Releases](https://github.com/fherborn/osmp4j/releases) 
heruntergeladen werden.

Anschließend kann mithilfe des folgenden Befehls das System gestartet werden. 
Hierbei kann dynamisch angegeben werden wie viele 
Agenten (Consumer) in der Docker-Umgebung gestartet werden sollen.

Der Befehl hierzu lautet:
```
docker-compose up --scale agent=<Anzahl der gewünschten Agents>
```

Um OSMP4j auf mehrere Systeme zu verteilen, können die Container auch einzeln gestartet werden. Dazu gibt können
die Einzel-Compose Files unter [Releases](https://github.com/fherborn/osmp4j/releases) geladen und mittels:
```
docker-compose -f docker-compose-host.yaml up
```
oder
```
docker-compose -f docker-compose-agent.yaml up --scale agent=<Anzahl der gewünschten Agents>
```
gestartet werden.

Um Host und/oder Agent ohne Docker-Compose zu starten, können folgende Befehle verwendet werden. Zudem muss den Agents
der FTP-Host + Credentials sowie der RabbitMQ-Host +  Credentials mitgeteilt werden.

_*Agent:*_
```
docker create \
-p 8081:8080  \
-e SPRING_RABBITMQ_HOST=<rabbithost> \
-e SPRING_RABBITMQ_USERNAME=<rabbituser> \
-e SPRING_RABBITMQ_PASSWORD=<rabbitpass> \
-e OSMP4J_FTPD_HOST=<ftphost> \
-e OSMP4J_FTPD_USER_NAME=<ftpuser> \
-e OSMP4J_FTPD_USER_PASS=<ftppass>
osmp4j/agent
```

_*Host:*_

Dem Host muss zusätzlich die Host-Domain/IP angegeben werden, damit er diese Information in den, 
für das Ergebnis generierten, Links nutzen kann.
```
docker create \
-p 8080:8080 \
-e HOST=<host ip/domain:port> \
-e SPRING_RABBITMQ_HOST=<rabbithost> \
-e SPRING_RABBITMQ_USERNAME=<rabbituser> \
-e SPRING_RABBITMQ_PASSWORD=<rabbitpass> \
-e OSMP4J_FTPD_HOST=<ftphost> \
-e OSMP4J_FTPD_USER_NAME=<ftpuser> \
-e OSMP4J_FTPD_USER_PASS=<ftppass>
osmp4j/host
```