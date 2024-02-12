# Projekt

## Batteriemodul

Energieverbrauch zu beachten, muss zurückkehren zu dem Startpunkt wenn zu wenig Strom.  
Denke ueber Drohnen abstrakt - wie ein ROS-Node (API in TUWEL) und Black-Box system (kann somit mit Dummy fürs
Testen ersetzen!).  
Erfahrungswert: schaue alle 5 Sek. (mache aber konfigurierbar) (koennte auch mit Drohn direkt reden statt über
Controller - node aus??], z.B. unter 10% ==> fliege nach 'Hause'.

# Testing
1. Start your Docker Compose network: Use the `docker compose up --build` command to start your network.
2. Open a new terminal and list the running services: Use the `docker compose ps` command to list all running services.
3. Open terminal in the running container: `docker exec -it /bin/bash`.
4. `source devel/setup.bash`
5. Run your commands. Examples: `rostopic list`, `rostopic echo <topic>`, `rostopic info <topic_name>`