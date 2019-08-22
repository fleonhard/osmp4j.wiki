# RabbitMQ
Als Message Broker wurde sich bei diesem System für RabbitMQ entschieden, welches einer der weit verbreitetsten open source Message Broker auf dem Mark ist und unter anderem von *T-Mobile* und *Runtastic* verwendet wird. RabbitMQ 
übernimmt hierbei die Aufgabe der Verteilung der in Auftrag gegebenen *Nachrichten (Tasks o. Aufgaben)* 
und basiert auf dem Advanced Message Queuing Protocol (AMQP). Hierbei ist es egal, welche 
Programmiersprache Producer und Consumer sprechen.

Die Aufgabe von RabbitMQ liegt in diesem System darin 
eine Warteschlange anzubieten, auf die Producer und Consumer zugreifen können, 
um Aufträge hineinzugeben oder herauszunehmen. Der große Vorteil liegt hierbei darin, 
dass sich RabbitMQ um die Verwaltung dieser Warteschlange kümmert. 
Consumer können sich auf eine Warteschlange *subscriben* und erhalten, 
wenn verfügbar, eine Aufgabe aus der Warteschlange. Dasselbe Vorgehen verfolgt 
der Producer, er *subscribed* die Warteschlange der Antworten und bekommt 
automatisch mitgeteilt, wenn eine Aufgabe fertig bearbeitet wurde.

Auf den Einsatz eines *Exchangers* wurde in diesem System verzichtet.