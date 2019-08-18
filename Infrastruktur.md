# Docker
Alle Komponenten der Infrastruktur laufen in Docker und können bequem über einer 
Docker compose file gestartet werden. 

Um Host und Agents in Docker-Compose zu starten, müssen die Images aus den [Releases](https://github.com/fherborn/osmp4j/releases)
heruntergeladen und mittels
```
docker load -i <path to image tar file>
``` 
in das Dockersystem importiert werden.
Anschließend kann mithilfe des folgenden Befehls das System gestartet werden. 
Hierbei kann dynamisch angegeben werden wie viele 
Agenten (Consumer) für die Bearbeitung gewünscht werden.

Der Befehl hierzu lautet:
```
docker-compose up --scale agent=<Anzahl der gewünschten Agents>
```

Auschnitt docker-compose.yaml
```
version: '3.3'

services:
  rabbitmq:
    image: rabbitmq:3.7.17-management
    container_name: osmp4j-rabbit
    ...
   
  agent:
    image: osmp4j/agent
    ...

  host:
    image: osmp4j/host
    container_name: osmp4j-host
    ...

  ftpd_server:
    image: stilliard/pure-ftpd:hardened
    container_name: osmp4j-ftpd
    ...
```

Um OSMP4j auf mehrere Systeme zu verteilen, können die Container auch einzeln gestartet werden. Dazu müssen 
dem Container die Nutzerdaten zu einem FTP-Server sowie zu der Message Queue übergeben werden:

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

Dem Host muss zusätzlich die Host-Domain/IP angegeben werden, damit er diese Information in den 
für das Ergebnis generierten Links nutzen kann.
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