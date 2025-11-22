# Vorwort:

Das Bildverarbeitungssystem läuft als in sich abgeschlossen und benötigt keinen Einfluss von außen.

Die Bilder werden in einer vordefinierten Frequenz (1/24 sek) aufgezeichnet, verarbeitet und die daraus gezogenen Informationen per Topic ins System übergeben. 

## Technischer Ablauf: 

Die Datei **cam_data_pub_Node** nimmt per openCV die Daten der internen Cam auf, wandelt diese erst in ein **Graues Bild** und dann per **cv2_to_imgmsg(encoding='mono8') in ein verschickbares Format** um. Diese werden dann über das **Topic "pycam_tb3"** als from sensormsgs.msg import **Image** verschickt. 

Als Zentrum der Bildverarbeitung dient die Datei **cam_subpub_Node**. Sie nimmt die Bilder auf, wandelt das Format wieder um und gibt sie direkt per **funktion(find_Aruco)** an die Datei **cam_VisionProcessor_logic**. Hier wird jedes Bild nach ArUco_Markern durchsucht. Wird ein Marker gefunden, werden folgende Infos herausgerechnet und in den Klassenvariablen abgelegt:
* marker_found (bool)
* marker_id (int32)
* marker_distanz (float32)
* marker_winkel (float32)
Die **cam_subpub_Node** nimmt im selben Takt die Informationen aus den Klassenvariablen und verpackt sie in eine Custom-MSG namens "MarkerInfo()" und Published diese unter dem Topic 'MarkerInfos'.


## Abrufen der Informationen aus der Custom_MSG:

1. Eine Subscription erstellen: 
> self.subscription = self.create_subscription(
            MarkerInfo,
            'MarkerInfos',
            self.frame_callback,
            10
        )
2. In der callback funktion die gewünschten Daten extrahieren: 
> def frame_callback(self, msg_in): 
>*  self.marker_found = msg_in.marker_found 
>* self.marker_id = msg_in.marker_id
>* self.marker_distanz = msg_in.marker_distanz
>* self.marker_winkel = msg_in.marker_winkel






