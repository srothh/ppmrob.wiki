# Docker

1. Start your Docker Compose network: Use the `docker compose up --build` command to start your network.
    - to start individual containers: `docker compose up -d --build ros_master cockpit cv`
2. Open a new terminal and list the running services: Use the `docker compose ps` command to list all running services.
3. Open terminal in the running container: `docker exec -it /bin/bash`.
4. `source devel/setup.bash`
5. Run your commands. Examples: `rostopic list`, `rostopic echo <topic>`, `rostopic info <topic_name>`

# ROS commands
Pipes are your friend. Example: `rostopic type /rosout | rosmsg show`
## Topics
`rostopic --help` and search from there (same holds for all of the following).
## Services
`rosservice`
### Examples
`rosservice call /turtle1/set_pen "{r: 200, g" 0, b: 0, width: 4. 'off': 0}"`
### ROS Service types
`rossrv`
## Nodes
`rosnode`
### Run nodes
`rosrun`
## ROS messages
`rosmsg`
### Examples
`rosmsg show std_msgs/String`
## RQT (the all-in-one solution?)
`rqt` and from their anything you wish to do per under "Plugins".
### Examples
`rqt_graph` - visualize SW modules and their communication (ellipsis are nodes, rectangles data sent)  
`rqt_plot` - identify data patterns or trends

# Test Drone in Lab

start the test environment with mock planning and control node. Doing so will enable you to set waypoints in cockpit.

## configure cockpit to start with mocks

* edit `src/cockpit/launch/mobrob.launch` to start mocks

```
<launch>
  <node pkg="cockpit" type="control_node.py" name="control_node" output="screen"/>
  <node pkg="cockpit" type="planning_node.py" name="planning_node" output="screen"/>
  <!-- <node pkg="drone_dummy" type="drone_dummy_node.py" name="drone_node" output="screen"/> -->
  <node pkg="cockpit" type="cockpit_node.py" name="cockpit_node" output="screen"/> 
  <node pkg="cockpit" type="odometry_node.py" name="odometry_node" output="screen"/>
</launch>
```

* edit `src/cockpit/Dockerfile` to use the edited launch file

```
ENV LAUNCH_FILE mobrob.launch

```

* start docker containers

```
$ docker compose  up -d --build ros_master cockpit cv mapping rviz
```

after successful connention to the drone the cockpit windows shows up. Set waypoints by clicking on the graph on the left.

NOTE:
* the x axis will be the direction the drone is facing while powered on.
* drone takes off when waypoints avalilable, lands at the last waypoint
* hitting space lands the drone





