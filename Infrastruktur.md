# Docker
Alle Komponenten der Infrastruktur laufen in Docker und können bequem über einer Docker compose file gestartet werden. Hierbei kann dynamisch angegeben werden wie viele Agenten (Consumer) für die Bearbeitung gewünscht werden.

Der Befehl hierzu lautet:
```
docker compose up --scale agent=3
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
      