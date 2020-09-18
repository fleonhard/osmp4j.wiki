Da RabbitMQ lediglich als Event-Kanal eingesetzt wurde, braucht das System noch eine Plattform
zum Austauschen von großen Datenmengen. Dazu wurde ein FTP-Server verwendet. Dieser wurde nicht selbst gebaut, stattdessen wurde das Docker-Image von [Bogem](https://hub.docker.com/r/bogem/ftp) verwendet und in das System über
Docker-Compose integriert.

Zur Übertragung der Daten wird das passive FTP verwendet.

Auf diesem Server werden während der Verarbeitung der Aufgaben Dateien temporär abgelegt und anschließend wieder gelöscht. 
Zudem werden zum Ende der Verarbeitung die finalen Files dort hochgeladen, um sie zum entsprechenden Zeitpunkt,
an dem der Nutzer die Daten abfragt, zur Verfügung zu haben.