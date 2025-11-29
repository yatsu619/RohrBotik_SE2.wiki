# Meilenstein_1 Rotations_action

**Aufgekommene Fehler:**
* Logik der Frame-verarbeitung geändert 
* * Von Mehrfachzugriff auf eine VisionProcessor instanz (singleton) zu mehreren Node's zum Publishen, Subscriben+Verarbeiten+weitergeben
* Rotate_Actionserver hat durch eine schleife anstatt timer gearbeitet. Das musste geändert werden
* Custom-MSG konnte nicht erstellt werden, aufgrund eines flasch platzierten CMake-Ordners


**Leasons_Learnd**
* Doku lesen und weniger auf empfehlungen von KI hören. Ki nur nutzen, wenn man kleine logic-schnippsel haben will.
* Logic von ROS2 over all (Daten nur per Topics verschicken, und services und action nutzen) verstanden
* Vermischen von Python-Ordnern und CMake-Ordnern nicht vermischbar.

# Meilenstein_2 Linearfahrt + PID 

**Aufgekommene Fehler:**
* Probleme beim Erstellen des Launch-PKG 
* Der Winkel kommt vom CAM-Block invertiert und wurde in der PID class einfach mit *-1 verrechnet. Das MUSS gefixt werden!! TODO: 

**Leasons_Learnd:**
* Zum Erstellen eines Packages in unserem Fall ist für eine Launch-Datei immer eine amend_python benötigt.
* Die gesamte Strukur wäre schöner, wenn geradae für unser Kleines Projekt eher weniger ROS2 PKG erstellt werden. Beispielsweise, könnte man den rotate- und den move-server zusammen als unterordner in ein ROS2-PKG packen. 
* Variablen-Benennung sollte über das Ganze Projekt für jeden eindeutig ausfallen, um evtuelle Verwechslungen und missverständnisse auszuschließen. 
