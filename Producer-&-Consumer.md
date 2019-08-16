Dieses System arbeitet auf Basis eines *Producers (Host)* und beliebig vielen *Consumern (Agenten)*. Dieses Kapitel beschreibt zunächst die Arbeitsschritte aus Sicht des Hosts und anschließend aus der Sicht der Agenten.

# Host

Die Hauptaufgabe des Hosts ist es, Aufgaben für die Agenten bereitzustellen und Ergebnisse zu kombinieren.
Dazu nimmt er zunächst die durch den Nutzer angegebene Bounding-Box entgegen. Diese teilt er nun in *X* Sub-Bounding-Boxen auf, da es beim Export der Daten, seitens OpenStreetMaps, Restriktionen bezüglich der Größe gibt. 

Im nächsten Schritt übergibt er die gesplitteten Bounding-Boxen als Aufgabe an die *Preperation-Request-Queue*, die sich um die Verwaltung und die Übergabe dieser Aufgaben an die *Agenten* kümmert. 

Wenn alle Bounding-Boxen als Aufgabe an die Queue übergeben wurden, wartet der Host auf Rückmeldung über die *Preparation-Response-Queue* oder die *Preparation-Error-Queue*, welche Fehlerfälle behandelt. Es ist sehr wahrscheinlich, dass sich zuerst die *Preparation-Error-Queue* mit einem Ergebnis zurückmeldet, da oftmals eine weitere Restriktion der OpenStreetMaps-API greift, die Überschreitung der zulässigen maximalen Anzahl von zu exportierenden Nodes einer Bounding-Box (50000). In diesem Fall nimmt der Host das dafür verantwortliche Request mit seiner Bounding-Box und teilt diese nochmal in zwei Bounding-Boxen auf. Daraufhin werden diese wieder als Aufgabe in die *Preparation-Request-Queue* übergeben. 

Erhält der Host eine Rückmeldung über die *Preparation-Response-Queue*, nimmt er diese entgegen und überprüft, ob er alle Aufgaben, welche er in die *Preperation-Request-Queue* gegeben hat, zurückerhalten hat. Ist dies der Fall kann der nächste Bearbeitungsschritt starten. 

Der Hosts bereitet zunächst die Daten für den nächsten Schritt auf, dem entfernen von doppelten Nodes. Hierzu geht er die bearbeiteten Dateien der Agenten durch und ordnet die enthaltenen Nodes verschiedenen Dateien zu. Hierbei enthalten die erstellten Dateien immer nur Nodes mit den selben Anfangsziffern einer ID. Dies beschleunigt die nachfolgende Arbeit der Agenten enorm.
Nachdem er alle Dateien aufgeteilt hat speichert er diese auf dem Ftp-Server und erzeugt Aufgaben, mit jeweils einem Pfad zu einer Datei und legt diese in die *Duplicates-Request-Queue*.

Abschließend wartet der Host wieder auf die Rückgabe aller Ergebnisse der erstellten Aufgaben. Ist dies geschehen ist die Bearbeitung abgeschlossen und der Host kann nun die finale Verarbeitung starten. Dazu kombiniert er alle Ergebnisse der Agenten und erzeugt damit zwei Dateien. Eine Datei enthält alle gefilterten Nodes und die andere alle gefilterten Ways eines Bounding-Box. Diese stellt er nun den Nutzer zum Download bereit.

# Agent
Der Agent wartet seinerseits auf Verfügbare Aufgaben in der *Preparation-Request-Queue*. Für den Fall das Aufgaben verfügbar sind, bedient er sich an der Warteschlange. 

Aus einer Aufgabe nimmt er sich zunächst die entsprechende Bounding-Box und schickt ein Request an OpenStreetMaps, damit er die Daten Exportieren kann. Gemäß der Response des OpenStreetMaps-Server ergeben sich seine weiteren Schritte.

* Success -> Arbeit fortsetzen
* Bad Gateway -> Bounding-Box zurück an Hosts zum weiteren Splitten
* Bandwidth exceeded-> Warten 30 sec und sende Anfrage erneut

Hat der Agent eine erfolgreiche Anfrage gestellt und Daten von OpenStreetMaps zurückerhalten beginnt er mit dem *Preprocessing*. Zunächst werden die erhaltenen Daten in ihre enthaltenen Nodes und Ways aufgeteilt. Danach werden die Nodes auf relevante Nodes gefiltert (z.B nur Hauptstraßen), da viele Nodes für ein Routing nicht wichtig sind. Im Anschluss findet ein Mapping der übrig gebliebenen Nodes und den Referenzen der Wege statt, da einige Nodes weggefallen sind und diese nun auch aus den Ways gelöscht werden müssen. In diesem Schritt wird ebenfalls die Struktur der Wege angepasst und noch Wege mit zwei Nodes erzeugt. Hierbei wird ebenfalls die Distanz berücksichtigt und angepasst, für denn Fall das Nodes gelöscht worden sind.
Nach diesem Schritt hat der Agent zwei Listen erzeugt, eine mit relevanten Nodes und eine mit gesplitteten, angepassten Ways, die nun über eine Entfernung verfügen. Diese beiden Listen transformiert der Agent nun in das cdv Format und speicher die Dateien auf dem Ftp-Server. Den Dateipfad und die ID des Tasks gibt er über die *Preparation-Repsonse-Queue* an den Host zurück. 

Ab diesem Punkt nimmt der Agent sich abermals eine Aufgabe aus der *Preparation-Request-Queue* oder, falls alle bearbeitet wurden, erhält er nun Aufgaben aus der *Duplicates-Request-Queue*. 

Handelt es sich um eine Aufgaben aus Duplicates-Queue enthalten diese einen Pfad zu einer Datei auf dem Ftp-Server, welche der Agent auf doppelte Nodes und Ways filtern soll. Das Vorgehen hierbei ist recht simple. Er lädt die Datei vom Ftp-Server, entfernt alle doppelten Einträge, was aufgrund der Struktur der Datei sehr schnell geht, da nur in dieser Datei gesucht werden muss und speichert das Ergebnis wiederum auf dem Ftp-Server ab. Abschließend sendet er eine Antwort mit dem neuen Dateipfad an den Host über die *Duplicates-Repsonse-Queue* und wartet auf neue Aufgaben.














