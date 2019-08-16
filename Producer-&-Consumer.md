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

