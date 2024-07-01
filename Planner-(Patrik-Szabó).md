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

## (Szabó)Path planning
The actual path planning is split up into 3 modes. The first is the dynamic path plan, second is a targeted path that moves the drone to a previously unexplored spot, and lastly there is the option to plan a path back home. As can be observed in the behavior tree graph, the drone first attempts to plan a dynamic path, based on what it sees around itself. Should this fail, it moves on to targeted planning, where it attempts to plot a path to a previously unexplored spot that it knows does not contain an obstacle. As a last resort, or in cases of emergency, the drone will plan a path to the coordinates it started out from. This logic is implemented via the selector node. The path planner uses information provided by the map2bb and world_pos2bb subscribers that save data in the respective blackboard variables as described at the start of this section. A detailed description of the algorithms used follows:

### Dynamic planning
This is a simple algorithm and the first step that the planner attempts to do. Based on the occupancy grid data that is received from the mapping node, the planner keeps an internal representation of this grid, but adds to it the spots that it has already been to. This is done to avoid re-exploring already explored spots if possible. The dynamic planning step first calculates and/or updates this internal map by calling the process_map() function. This function turns the 1D occupancy grid data into a 2D array based on the width of the grid, updates it's internal representation of the map with any new info from the occupancy grid and marks the current position in it (with a value of 50), saving it in a blackboard variable called 'map'. All subsequent computation is then done using this map. 
The next steps involve transforming the world coordinates of the drone received from the world_pos2BB subscriber into map cell coordinates via the world_to_grid() function. Based on a fixed assumed resolution of 30cm for every cell, we calculate the spot in the map where the drone should be currently located. We do this because in the next step, we need to check all N/E/S/W cells eighboring the drones current position. If one of these is marked as empty (0) in the map, the drone plots a path to this spot by adding its world coordinates to a path array and sending it to the control action server. If no valid neighbor is found, the targeted approach is needed.

### Path to unexplored
If no next moves could be dynamically determined, in other words, if the drone has painted itself into a corner, and all it sees around itself are walls or already explored cells, it needs to plot a path to a spot that it hasn't already seen. To do this, we go over all spots marked with (0) which stands for 'known free', in other words... the drone knows that the spot doesn't contain an obstacle, but it hasn't been marked with the 'been there' value of 50 yet. The algorithm goes over all the spots marked with 0, and tries to calculate a path to them. To do this, we use the A* algorithm. If a path is possible, meaning the 0 doesn't lie outside the boundaries and is reachable via known, non-obstacle cells, it saves the cells making up the path in an array. This array of cells is then converted into an array of world positions and sent on to the control action server.
If no such path could be calculated and an empty array returns (be it because of an error, or simply because there are no known reachable unexplored cells left), the node fails, and the drone attempts to calculate a path back home. 

### Path home
The home coordinates are received from the mapping node, and saved in the BB_VAR_MAP_ORIGIN variable. These are the starting coordinates from the mapping perspective. Since the odometry keeps the current position of the drone, and it starts at the position 0/0, it is not directly compatible with the map, as this would lead to the bottom left corner of the map. Therefore, the mapping origin needs to be, where necessary, added and subtracted from the calculated positions in the path. If the drone fails to calculate the next path for one reason or another, it will attempt to calculate a path back home to the starting coordinates of 0/0, which in the map would be the origin provided by mapping. It then uses the same algorithm as in the previous section, to find a path to these coordinates. 
