See link to [Miro board](https://miro.com/welcomeonboard/YTNMNlFOSnh0dGZsUWl0N0g4dFlqZVpmZnkyZ3l3V3BJOGpBWUxJd2NFN1NyUFpLY1BhTTNZbWltb3ZlQ3BFenwzNDU4NzY0NTQ4MzM3ODQxNzU1fDI=?share_link_id=793241545947)

At the moment:
![rosgraph](https://github.com/srothh/ppmrob/assets/128387629/9355477a-0202-4588-a8eb-422f289d909e)

Inspired by professor:
![image](https://github.com/srothh/ppmrob/assets/128387629/44ed9a6d-8caf-4cca-97a8-08d6b19d12a0)


# Planning

## Actions/Topics/Services
### Actions
#### Client
"Fly home":
- sends as a goal `Point(x=0.0, y=0.0, z=0.0)` to the action server under namespace `defaults.Control.MOVE_ACTION_NAMESPACE` using definition from `control.msg.PlanningMove*`

"Land ...":
- sends as a goal the command `defaults.TelloCommands.LAND` to the action server under namespace `defaults.Control.COMMAND_ACTION_NAMESPACE` using definition from `control.msg.PlanningCommand*`

"Takeoff":
- sends as a goal the command `defaults.TelloCommands.TAKEOFF` to the action server under namespace `defaults.Control.COMMAND_ACTION_NAMESPACE` using definition from `control.msg.PlanningCommand*`

### Topics
#### Subscriber
"VictimFound2BB":
- gathers data from topic `defaults.Mapping.VICTIM_FOUND_TOPIC_NAME` of type `Bool` and saves the value of the `data` subfield to the Blackboard, from where is it used in further behaviors ticked by the current behavior tree tick

"Batttery2BB":
- gathers data from topic `defaults.drone_battery_sensor_publish_topic_name` of type `sensor_msgs.msg.BatteryState` and saves the value of the whole message to the Blackboard
  - once the `battery/percentage` value is under `defaults.Drone.BATTERY_THRESHOLD` it will change the value of the `battery_low_warning` BB var to `True`, which is a precondition for flying home

"Map2BB":
- gathers data from topic 'defaults.Mapping.OCCUPANCY_GRID_TOPIC_NAME' of type 'nav_msgs/OccupancyGrid' and saves the grid width, grid data and origin in dedicated Blackboard variables 'BB_VAR_MAP_WIDTH', 'BB_VAR_MAP_DATA', 'BB_VAR_MAP_ORIGIN' respectively.

"World_pos2BB":
- gathers data from topic 'defaults.Odometry.WORLD_POSITION_TOPIC_NAME' of type 'geometry_msgs/PoseStamped' and saves it in a Blackboard variable 'BB_VAR_WORLD_POS'


## Behavior Tree
Probably as a behavior tree of following structure:
![bt](https://github.com/srothh/ppmrob/assets/128387629/137c55d6-af6c-48c4-96b9-b77deb9f6513)

Useful links (versions important!): 
- [py_trees_ros documentation](https://docs.ros.org/en/noetic/api/py_trees_ros/html/)
- [py_trees docs](https://docs.ros.org/en/noetic/api/py_trees/html/)

### BT Interactive Waypoints Mode
![bt_interactive](https://github.com/srothh/ppmrob/assets/128387629/4fa8239a-b080-4afb-a0b8-2ecd94b16816)

## Blackboard
```
Blackboard
  battery             :
    header: 
      seq: 0
      stamp: 
        secs: 0
        nsecs:         0
      frame_id: ''
    voltage: 0.0
    temperature: 0.0
    current: 0.0
    charge: 0.0
    capacity: 0.0
    design_capacity: 0.0
    percentage: 0.0
    power_supply_status: 0
    power_supply_health: 0
    power_supply_technology: 0
    present: False
    cell_voltage: []
    cell_temperature: []
    location: ''
    serial_number: ''
  battery_low_warning : False
  victim_found        : False
```
### Blackboard variables
```
Blackboard Variables:
    battery
        /capacity
        /cell_temperature
        /cell_voltage
        /charge
        /current
        /design_capacity
        /header
            /frame_id
            /seq
            /stamp
                /nsecs
                /secs
        /location
        /percentage
        /power_supply_health
        /power_supply_status
        /power_supply_technology
        /present
        /serial_number
        /temperature
        /voltage
    battery_low_warning
    victim_found
```

## Path planning
The actual path planning is split up into 3 modes. The first is the dynamic path plan, second is a targeted path that moves the drone to a previously unexplored spot, and lastly there is the option to plan a path back home. As can be observed in the behavior tree graph, the drone first attempts to plan a dynamic path, based on what it sees around itself. Should this fail, it moves on to targeted planning, where it attempts to plot a path to a previously unexplored spot that it knows does not contain an obstacle. As a last resort, or in cases of emergency, the drone will plan a path to the coordinates it started out from. This logic is implemented via the selector node. The path planner uses information provided by the map2bb and world_pos2bb subscribers that save data in the respective blackboard variables as described at the start of this section. A detailed description of the algorithms used follows:

### Dynamic planning
This is a simple algorithm and the first step that the planner attempts to do. Based on the occupancy grid data that is received from the mapping node, the planner keeps an internal representation of this grid, but adds to it the spots that it has already been to. This is done to avoid re-exploring already explored spots if possible. The dynamic planning step first calculates and/or updates this internal map by calling the process_map() function. This function turns the 1D occupancy grid data into a 2D array based on the width of the grid, updates it's internal representation of the map with any new info from the occupancy grid and marks the current position in it (with a value of 50), saving it in a blackboard variable called 'map'. All subsequent computation is then done using this map. 
The next steps involve transforming the world coordinates of the drone received from the world_pos2BB subscriber into map cell coordinates via the world_to_grid() function. Based on a fixed assumed resolution of 30cm for every cell, we calculate the spot in the map where the drone should be currently located. We do this because in the next step, we need to check all N/E/S/W cells eighboring the drones current position. If one of these is marked as empty (0) in the map, the drone plots a path to this spot by adding its world coordinates to a path array and sending it to the control action server. If no valid neighbor is found, the targeted approach is needed.

### Path to unexplored
If no next moves could be dynamically determined, in other words, if the drone has painted itself into a corner, and all it sees around itself are walls or already explored cells, it needs to plot a path to a spot that it hasn't already seen. To do this, we go over all spots marked with (0) which stands for 'known free', in other words... the drone knows that the spot doesn't contain an obstacle, but it hasn't been marked with the 'been there' value of 50 yet. The algorithm goes over all the spots marked with 0, and tries to calculate a path to them. To do this, we use the A* algorithm. If a path is possible, meaning the 0 doesn't lie outside the boundaries and is reachable via known, non-obstacle cells, it saves the cells making up the path in an array. This array of cells is then converted into an array of world positions and sent on to the control action server.
If no such path could be calculated and an empty array returns (be it because of an error, or simply because there are no known reachable unexplored cells left), the node fails, and the drone attempts to calculate a path back home. 

### Path home
The home coordinates are received from the mapping node, and saved in the BB_VAR_MAP_ORIGIN variable. These are the starting coordinates from the mapping perspective. Since the odometry keeps the current position of the drone, and it starts at the position 0/0, it is not directly compatible with the map, as this would lead to the bottom left corner of the map. Therefore, the mapping origin needs to be, where necessary, added and subtracted from the calculated positions in the path. If the drone fails to calculate the next path for one reason or another, it will attempt to calculate a path back home to the starting coordinates of 0/0, which in the map would be the origin provided by mapping. It then uses the same algorithm as in the previous section, to find a path to these coordinates. 

# Drone 

## Tello

### test

#### tello cli
to test sending commands and receiving responses

```bash
/catkin_ws/src/drone/scripts# python3 tello/tello.py
```

test protokol:

1 poweron drone

2 connect to wifi

3 start cli client

4 'command' -> watch for receiving 'ok' and drone starts blinking green

5 'takeoff'

6 'land' 


#### tello status
test receiving tello status messages on port 8890

```bash
# nc -ul 8890
```

#### startup and test node

```bash
#configure ros environment

$ source devel/setup.bash

#start emergency safety node

$ rosrun drone safety_node.py

#start action servers

$ rosrun drone drone_node.py

# start image listener client

$ rosrun drone image_listener.py

$ rosrun tello cv_node.py
# start movement action client

$ rosrun drone action_client.py

```


#### Troubleshooting

* error No valid imu

* error no joystick

** battery < 70

** low light 

* unstable flight

** low light

### Actions

| action  | argument  |   |
|---|---|---|
| launch  | bool takeoff  | true: takeoff <br> false: land  |
| move |  geometry_msgs/Transform target  | movement in x,y,z and rotation in z |
|  command | string command | execute sdk command  | 

### Sensors

sensordata published in topics

| publisher  | topic | msg type |comment |
|---|---|---|
| TwistSensor  | /drone/twist |  geometry_msgs/TwistStamped | velocity in x,y,z. with timestamp |
| BatterySensor  | /drone/battery | std_msgs/UInt8 | battery level in % |
| ImageSensor  | /drone/camera | Image | Image data | 

#### BatterySensor 

pubishes the status of the battery read from the tello status string
 
 ```
 $ rostopic echo /drone/battery
---
data: 66
---
data: 66
---
 ```


#### TwistSensor

reads fields from the status string broadcasted by the drone

```
$ rostopic echo /drone/twist

header: 
  seq: 3076
  stamp: 
    secs: 1708002179
    nsecs: 882850885
  frame_id: "velocity"
twist: 
  linear: 
    x: 10.0
    y: 0.0
    z: 0.0
  angular: 
    x: 0.0
    y: 0.0
    z: 0.0
```

#### available fields from the tello status string

- pitch:%d
- roll:%d
- yaw:%d
- vgx:%d
- vgy%d
- vgz:%d
- templ:%d
- temph:%d
- tof:%d
- h:%d
- bat:%d
- baro:%.2f
- time:%d
- agx:%.2f
- agy:%.2f
- agz:%.2f

### ImageSensor

publishes image data from the camera.

* links:
http://wiki.ros.org/cv_bridge/Tutorials/ConvertingBetweenROSImagesAndOpenCVImagesPython


# Battery

# CV

## Topics

- cv/victim
- cv/lines

Both topics use [geometry_msgs/Polygon Message](https://docs.ros.org/en/api/geometry_msgs/html/msg/Polygon.html) to publish coordinates of victims/lines. The messages contain a [Point32[]](https://docs.ros.org/en/api/geometry_msgs/html/msg/Point32.html) consisting of x, y and z coordinates (z coordinate is ignored for our case) which stores either:

- cv/victim &rarr; [upper_left, bottom_right, ...] of the bounding box
- cv/lines &rarr; [start_point, end_point, ...] of the line

> [!IMPORTANT] 
> It is important to know, that the points are stored after another and not grouped. So always two indices in the Point32[] correspond to one victim/line.

# Cockpit

Visualization module, subscribes available topics and tries to paint a picture about the drones state.

## subscribed topics:

```
$ rosnode info /cockpit
...
Subscriptions: 
 * /TransformActionServer/goal [unknown type]
 * /battery/return_signal [unknown type]
 * /drone/battery [unknown type]
 * /drone/camera [unknown type]
 * /drone/twist [unknown type]
 * /move/goal [unknown type]
 * /odometry/return_signal [unknown type]
 * /cv/victim [unknown type]

...
```

## display on linux 

first run this on local machine to allow all users to connect to the X-Server
```
$ xhost +
```
see: https://stackoverflow.com/questions/49169055/docker-tkinter-tclerror-couldnt-connect-to-display

NOTE: on windows you may have to install an X-Server

# Odometry
