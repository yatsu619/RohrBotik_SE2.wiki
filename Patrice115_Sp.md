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

