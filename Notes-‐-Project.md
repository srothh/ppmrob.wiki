# Projekt (Notizen von Meetings)
Modularisierung in der Gruppe SEHR wichtig (daher ja ROS und Docker - bequemer Austausch).  
Pretraining: Raum durchfliegen [weltliche Seiten lernen, sodass ich weiß, wo ich schaue (weil sonst nach 20 Wendungen zu weit weg)].  
Zuerst leere Node-Strukturen, um Architektur festzulegen.  
Kommunikation erfolgt durch UDP Pakete (ad hoc Netzwerk - d.h. eine Person kann kommunizieren auf einmal).  
statische hoehe ~ halbmeter empfohlen.  
TI als Target Identification oder Task Identification <=> Subgoals.  


## Drone (Notizen von Meetings)
Denke über Drohne abstrakt - wie ein ROS-Node (API in TUWEL) und Black-Box system [kann somit mit Dummy fürs Testen ersetzen].  
Von dem Blackbox Data an Control-Node, der weiter (bi-)direktional mit z.B. CV-Node, Planning-Node, usw.

## CV (Notizen von Meetings)
Linienerkennung: 1 weiße wird als Boundary dienen, um sich innerhalb des Gebietes zu bewegen.  
Körper wird teilweise verdeckt (partial occlusion - deep learning).  
Arbeite am besten nicht mit RGB sondern YUV(Bildbearbeitung).

## Batteriemodul (Notizen von Meetings)

Energieverbrauch zu beachten, muss zurückkehren zu dem Startpunkt wenn zu wenig Strom.  
Erfahrungswert: schaue alle 5 Sek. (mache aber konfigurierbar) (könnte auch mit Drohn direkt reden statt über
Controller - node aus??], z.B. unter 10% ==> fliege nach 'Hause'.

## Planung (Notizen von Meetings)
Bei Fund wird simuliert, dass Drohne runterfliegt & landet daneben and dann zurück in Luft.  
Fertig bei N erkannten Opfer (==> beim Test: Zeitmessungen, gewonnen wenn niedrigste Zeit).  
Wenn wir eine Pfadplanung machen wollen: dann kriegen wir eine Karte vorweg (dann müssen wir uns das überlegen, wohin wir fliegen).
  - Wenn keine Planung, dann visueller Kompass (wahrscheinlich auch optional).
Planänderung soll möglich sein.

## Safety (Notizen von Meetings)
Man sollte ein node aus einbauen, dass mit einer Taste gleich Landmaneuver ausführt.
 

# Testing
1. Start your Docker Compose network: Use the `docker compose up --build` command to start your network.
2. Open a new terminal and list the running services: Use the `docker compose ps` command to list all running services.
3. Open terminal in the running container: `docker exec -it /bin/bash`.
4. `source devel/setup.bash`
5. Run your commands. Examples: `rostopic list`, `rostopic echo <topic>`, `rostopic info <topic_name>`