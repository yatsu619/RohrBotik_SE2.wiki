\begin 

\section{Designentscheidung & Funktionalität - Kamera und Orientierungslogicn - "datagates"}

Aufgrund der Gegebenheiten war die beste Option für das Erkennen des aktuellen Roboterstandorts, das Verwenden von ArUco Markern. Dafür wurde die im Bot verbaute Py-Cam V1.3 verwendet.
Die Grundlegenden Herrausforderungen, bestehend aus dem Ausrichten richtung Rohr, geregeltem gerade aus Fahren durch das Rohr sowie erkennen und ggf. folgen eines vorrausfahrenden Bots lassen sich mit zwei unteschiedlichen ArUco Markern umsetzen.

Die Bildverbreitung, Bildanalyse sowie Datenweitergabe soll lose gekoppelt vom Steuer-Bereich arbeiten.  

\subsection{cam_data_pub_Node}
Aufgrund dessen, dass zu Beginn des Projekts noch nicht feststand, ob das Hauptprogramm auf einem Flaskserver oder direkt auf dem Bot laufen soll, wurde eine eigene Node zum Abrufen der Kameradaten erstellt. Zudem existiert so die Möglichkeit das Bild auch andererweitig im Neztwerk zu empfangen, statt es einfach direkt in der Verarbeitungsnode abzurufen.
Die "cam_data_pub_Node" greift via OpenCV die Bilder der Py-Cam V1.3 an der Front des Bots ab und wandelt sie in ein Graubild um. Das Graubild hat zum einen weniger Daten und zum anderen können so ArUco Marker besser erkannt werden. Zudem wird das Bild von einem OpenCV-Format als Numpy-Array in ein ROS2-Format als Image-Message umgewandelt.
24 mal pro Sekunde wird dann ein Bild über das Topic "pycam_tb3" ins Netzwerk gepublished.

\subsection{cam_subpub_Node}
Die zentrale Verarbeitungseinheit der Kamera-Logic ist die "cam-subpub_Node". Sie Subscribt das Topic "pycam_tb3" für das Graubild. 
Bei jedem eingehenden Bild wird die Funktion "frame_callback" aufgerufen. 
Das Bild wird zuerst wieder in OpenCV-Format umgeandelt. Zudem wird geloggt, wenn kein Bild angekommen ist. Die Analyse und Verarbeitungslogic wird in einer Instanz der geerbten Klasse "VisionProcessor" durchgeführt. 
Der VisionProcessor behinhaltet die Funktion "find_ArUco", die das Bild empfängt, nach ArUco Markern durchsucht und ein True zurück gibt, sobald mindest nur ein Marker gefunden wurde.
Gibt die Funktion ein False zurück, werden die relevanten Bildinformationsvariablen auf False / 0 gesetzt und als Custom-Message "MarkerInfo" per Topic "MarkerInfos" ins Netzwerk gepublished. 
Wird ein Marker gefunden, werden die relevanten Markerinformationen errechnet, an die Custom-Message übergeben und dann gepublished.

\subsection{VisionProcessor}
Die Klasse VisionProcessor gilt als Gehirn des Kamerablocks. Sie besitzt alle wichtigen Konstanten und relevanten Markerinfovariablen als Instanzvariblen. Zudem wird über die Instanzvariable "self.detector" sowohl ein ArUco-Wörterbuch für 5x5 Marker sowie die Standardparameter angelegt. 
Wird die Funktion "find_ArUco" aufgerufen, werden zunächst alle relevanten Instanz-Markerinformationsvaribalen auf False oder None gesetzt. Wird kein Bild übergeben oder nach dem Suchen kein Marker gefunden, gibt die Funktion direkt ein False zurück. 
Die über das "cv2.aruco - Modul" importierte Funktion ".detectMarkers" durchsucht das Bild nach ArUco Markern und speichert für jeden gefundenen Marker die Id, sowie die Ecken in Form einer Liste von Listen mit 2D-Koordinaten. Die Eckpunkte eines jeden Markers starten oben links und werden im Urzeigersin aufgelistet. Der Bezugspunkt ist der Nullpunkt des Bildes, oben links. 
Der Aufgabenstellung und Situation nach, sollte immer nur ein ArUco-Marker im Bild des Bots sein. Um allerdings zu verhindern das ein ungewollter zweiter Marker zu Probelemen führt, wird immer der dem Bot am nächsten liegende Marker als relevant eingestuft und dessen Informationen weiter verarbeitet.
Technisch ist das ganze so gelöst, dass innerhalb einer Schleife für alle gefunden Marker-Ids nacheinander die reale Distanz berechnet werden. Über eine Variable die als Zwischenspeicher dient, wird per Größenvergleich immer der Marker gespeichert der die kleinste Distanz hat. 
Die Berechnung erfolgt mit der Formel: "distanz_m = ((echte_marker_größe_cm * kamera_brennweite) / marker_pixel_größe_aufsensor) / 100" . Die " /100 " sind für die Umrechnung von cm in m. Da wir zwei verschiedene "echte_marker_größe_cm" haben, die allerdings pro ID nur eine passende Größe besitzen,  gibt es in den Instanzvariablen ein Dictionary über das die passende Größe für die Berechnung bezogen wird.
Ist der nähste Marker ermittelt, wird seine Distanz sowie seine ID in die Instanzvariablen geschrieben. Die letzte relevante Information ist der Winkel zwischen der Ausrichtung des Bots und dem Mittelpunkt des Markers. 
Der Winkel wird auf Grund der Übersichtlichkeit in einer eigenen Funktion "_berechne_winkel(self)" berechnet. Hierzu Teilen wir die Pixelbreite des Bildes durch zwei und ziehen den Mittelpunkt des Markers von ab. Dadruch errechnet sich eine Pixelabweichung. Ist der Marker links vom Mittelpunkt ist das Ergebnis Positiv. Liegt er rechts von Mittelpunkt ist das Ergebniss Negativ. 
Um aus dieser Linearen abweichung nun einen Winkel zu berechnen, teilen wir das Kamerasichtfeld in Grad druch die Menge an Pixeln in der Breite. Dadruch bekommen wir die Gradzahl pro Pixel. Wird diese nun mit der Pixelabweichung multipliziert, erhalten wir den gewünschten Winkel. Auch dieser Winkel wird in die Instanzvariablen geschrieben.


Für die Berechnung der relevanten Funktionen gibt es von OpenCv eine eingene Funktion. Dies gibt nach Kalibrierung die gewünschten werte simpel nach Funktionsaufruf aus. Für unser Projekt habe ich mich allerdings aus zwei Gründen gegen diese Variante entschieden. 
Zum einen benötigt diese Funktion eine deutlich Aufwendigere Kalibrierung mit einem ArUco-Schachbrett. Zum anderen rechnet diese Funktion im 3-Dimensionalen Koordinatensystem. Da wir uns allerdings im Projekt ausschließlich im 2-Dimensionalen Raum bewegen, wäre das größerer Aufwand ohne Nutzen. 
Ein uns fehlender Wert für die Berechnung der Distanz, war die Brennweite. Für diese mussten wir zuerst Kalibrieren. Da wir nicht die ArUco Funktion hierfür nutzen, habe wir die Berechnung händisch vorgenommen. 
Hier wurde einfach die Formel umgestellt auf: "brennweite = (marker_pixel_größe_aufsensor * distanz_cm) / echte_marker_größe_m". 
Der Bot wurde gerade richtung senkrecht zu ihm stehenden ArUco Marker in genau einem Meter entfernung aufgestellt. Daraufhin wurden cam_pub_Node und cam_subpub_Node mit Visionprozessor gestartet und ein Bild mit dem Marker ausgewertet. Für den Brennwert wurde hier vorläufig ein bekannter schätzwert aus dem Internet von anderen Nutzern der Kamera zwischen 400 und 600 genommen. Da wir allerdings nur die vom Brennwert unabhänige Marker_Pixelgröße benötigten, haben wir auch nur diese per Terminal ausgeben lassen. 

\section{Designentscheidung & Funktionalität - Einstellung der Distanz - "distance_pub"}

Um die Distanz zum Vorrausfahrenden Bot einstellen zu können, wurde eine weitere Node "distance_pub" erstellt. Die Node startet mit einem defaultwert von 0.5 Metern abstand und published diesen kontinuierlich. Wird nun mit dem Befehl "ros2 param set /distance_publisher poti 0.8" der Wert geändert, wird erst überprüft, ob der Wert im gültigen Bereich liegt und dann als neuer Wert kontinuierlich gepublished.
Liegt der Wert außerhalb des erlaubten Bereichs, wird er auf den Höchsten oder Minimalsten Wert gestuft. Somit kann das Programm weiterlaufen ohne einen gefährlichen Wert anzunehmen. 
Auch wenn ein einfacher Subscriber im Handler-server ausreichend wäre, sprechen die Positiven Punkte einer eigenen Node für den Mehraufwand. Zum einen beahlten wir so eine Modularität als Zentrales Steuerelement bei, zum anderen lässt sich so einfacher testen. Auch spätere Erweiterungen sind so simpler zu erreichen.

\section{Designentscheidung & Funktionalität - Einstellung der Distanz - "distance_pub"}

Während beim Launch des System die Möglichkeit besteht, eine Startgeschwindigkeit mit anzugeben, bleibt die restliche Logik gleich wie bei der distance_pub. 

\section{Designentscheidung & Funktionalität - Custom Messages - "cam_msgs"}

Um alle relevanten Informationen der gefundenen Marker nicht einzeln publishen zu müssen, haben wir eine Custom-Message für das Verteilen zu den Actionservern angelegt. Die Msg enthält die 4 folgende Informationen: "bool marker_found, float32 marker_distanz, float32 marker_winkel, int32 marker_id". 
in großer Vorteil an der Custom-Message ist, dass sie sowohl atomar ist als auch für alle Infors einen identischen Zeitstempel mit sich bringt. 

\setction{Designentscheidung % Funktionaltiät - Persöhnliche Änderungen und Lessons Learnd}

- Benennungen würde ich jetzt im Nachhinnein alle nocheinmal neu interpretierun und auf den letztentlich verwendeten Zweck anpassen.
- Mehrere Nodes würden raus gekürtzt und die Funktionalitäten auf die Actionserver sinvoll verteilt.