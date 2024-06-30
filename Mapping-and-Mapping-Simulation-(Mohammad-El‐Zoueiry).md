The *mapping_simulation* node mocks the *CV* and *odometry* node functionality. It reads line and victim data with timestamps as well as odometry data from a prerecored json file and publishes them into the same topics as the *CV* and *odometry* nodes would for *mapping* to process them further. The *CV* and *odometry* node and the *mapping_simulation* node should therefore not be running simulataneously. The mock data was recorded by creating a virtual map in pygame and scanning it with a virtual drone navigated by arrow keys.

- In order to simulate mapping, start the mapping node and afterwards the mapping_simulation node.
The mapping node publishes the map under the topics `mapping/map` and `mapping/occupancy_grid`.

- In order to use the mapping node with the real setup, the mapping simulation must not run. If all nodes are to be started with `docker-compose up`, it needs to be commented in the docker-compose file. Additionally, the dependency on the CV node needs to be uncommented.

> [!IMPORTANT] 
> The parameters `frame_width` and `frame_height` in mapping_node.py are currently set to *150* as needed in the simulation. For running it with the drone, the values need to be changed to *320* and *240* respectively.