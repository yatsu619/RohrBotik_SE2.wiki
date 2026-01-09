# 1. Designentscheidungs-Begründung: Rotate.logic.py

Die Klasse RotateCL500 kapselt die Rotationslogik des Roboters in einer eigenen statischen Hilfsklasse. So bleibt die Steuerung klar von der Bilderkennung getrennt, was Wartung und Wiederverwendung erleichtert.
Eine feste Winkelgeschwindigkeit von 0.2 rad/s sorgt für gleichmäßiges, vorhersehbares Drehverhalten, ausreichend genau für die Kamera-basierte Auswertung. Die Winkeltoleranz von 0.01 rad verhindert unnötiges Nachregeln und ermöglicht effiziente Rotationen.
Die Normalisierung der Winkel auf den Bereich [−π, π] sorgt dafür, dass Winkelvergleiche eindeutig bleiben, da so Fehlinterpretationen des Winkels verhindert werden.

Die Methode rotate_to_pipe realisiert eine 180-Grad-Drehung, um nach einer Fahrt schnell in die Gegenrichtung zu blicken, da dort das vermutete Rohr lag und der Gedanke nahe lag, auf diese Weise Zeit zu sparen. Sie wurde eingeführt, bevor die Kamera kontinuierlich Bilder lieferte; die Idee war, nach jeder Drehung ein Bild zu machen, weiterzudrehen usw. Sobald sich diese Logik bewährt hatte, wurde die Methode beibehalten, auch nachdem die Kamera konstant Bilder lieferte, da sie zuverlässig funktionierte.

Für die aktive Rohrsuche zu Beginn wurde in rotate_more eine Rotation um 79 Grad implementiert. Der Winkel ist bewusst als Primzahl gewählt, damit sich die Blickrichtungen bei wiederholten Aufrufen nicht periodisch wiederholen. So werden unterschiedliche Sichtbereiche abgedeckt, alle Quadranten schnell erreicht und eine zuverlässige Rohrerkennung mit der Kamera sichergestellt. Die ursprüngliche Idee war, nach jeder Drehung ein Bild aufzunehmen und dann weiterzudrehen; aus zeittechnischen Gründen wurde diese Logik beibehalten, selbst nachdem die Kamera kontinuierlich Bilder lieferte. Sie gewährleistet zudem, dass nach der 180-Grad-Drehung in rotate_to_pipe bei Bedarf weitergedreht wird.

Die Methode rotate_to_marker ermöglicht eine direkte Ausrichtung auf erkannte Marker anhand eines relativen Kamerawinkels. Sie wurde als Erweiterung vorgesehen, falls Marker am Bildrand erkannt werden und der Roboter leicht versetzt steht. Praxistests zeigten jedoch, dass rotate_to_pipe und rotate_more ausreichend genau sind. Daher wird rotate_to_marker aktuell nicht genutzt, bleibt aber als Optimierung verfügbar.

# 2. Designentscheidungs-Begründung: move_logic.py

Die Klasse PID implementiert eine einfache PID-ähnliche Steuerung für den Roboter, um Winkelabweichungen und Abstände zu korrigieren. Sie wurde als statische Hilfsklasse gestaltet, um die Steuerlogik klar von anderen Komponenten zu trennen und eine einfache Wiederverwendbarkeit zu ermöglichen.
Der Sollwinkel (0°) basiert auf dem Aruco-Marker am Ende des Rohres, auf den der Roboter fixiert, um sicherzustellen, dass er gerade fährt. Die Winkelverstärkung (1.1) und die Abstandsverstärkung (1.3) wurden durch Tests und Messungen ermittelt, um stabile und vorhersehbare Bewegungen zu gewährleisten.

Die Methode zur_mitte_regeln korrigiert den Winkel proportional zur Abweichung vom Sollwinkel, während die lineare Geschwindigkeit konstant bleibt. Dies entspricht einem einfachen P-Regler, wie er in der Vorlesung „Regelungstechnik 1“ besprochen wurde. Ursprünglich war ein vollständiges PID-System geplant, aber der P-Anteil reicht für die gewünschte Stabilität aus, sodass die Implementierung bewusst einfach gehalten wurde.

Die Methode abstand_und_winkel_regeln kombiniert Abstands- und Winkelkorrektur: Die lineare Geschwindigkeit wird proportional zur Differenz vom Soll-Abstand angepasst, während gleichzeitig der Winkel korrigiert wird. Die Geschwindigkeit ist begrenzt, um ruckfreies Fahren zu gewährleisten. Die Regelung basiert auf zwei einfachen P-Reglern, die auch beim Folgemanöver ausreichten. Aus Gründen der Code-Übersicht und um Doppelungen zu vermeiden, wurde auf einen eigenen Action-Server verzichtet und stattdessen eine separate Methode zur besseren Lesbarkeit eingefügt.

