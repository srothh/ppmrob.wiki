# Docker

1. Start your Docker Compose network: Use the `docker compose up --build` command to start your network.
* to start individual containers`docker compose  up -d --build ros_master cockpit cv`
2. Open a new terminal and list the running services: Use the `docker compose ps` command to list all running services.
3. Open terminal in the running container: `docker exec -it /bin/bash`.
4. `source devel/setup.bash`
5. Run your commands. Examples: `rostopic list`, `rostopic echo <topic>`, `rostopic info <topic_name>`
