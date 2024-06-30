# Contributions
- `launch` folder:
  - part of `mocks.launch`
  - `planner.launch`
- `scripts` folder:
  - `mock_command_action_server.py`
  - `mock_move_action_server.py`
  - `planner_node.py`
  - `pathfinding.py`
    - (Vrábel)classes: `PlanningMoveInteractiveActionClient`, `IncrementBbVar`
    - (Vrábel)functions: 
      - `create_root_interactive` and `create_root` (except for "Path planning"-related)
      - `post_tick_handler`, `setup_bt`, `lead_drone_into_safe_state`, `run_bt`, `parse_waypoints`
    - any corresponding constants (also in `common` folder)
- (Vrábel)created `.env` files for Docker, as `docker_planner_vars.env` was required for parametrization
- other files required for correct functioning of the package (e.g., `Dockerfile`, `package.xml`, `docker-compose.yml`, ...) were adjusted by both maintainers on an as-needed basis
- (Vrábel)most of the material in Wiki (at first to document learning materials possibly useful to others as well, during development for a single point of reference)

# Behavior tree

## Structure of our behavior tree
In interactive mode - same as otherwise but replaces "Path planning" related behavior with given waypoints:
![bt_interactive_mode](https://github.com/srothh/ppmrob/assets/128387629/5bc27e2c-fb84-4b9f-9f57-5b97af7c90ec)

## Logic of our behavior tree
We start with a collection of data gatherers to collect victim and battery data from ROS subscribers and cache the results on the blackboard for other behaviors to utilize. Since PyTreesRos implements poor man's parallelism that will execute the behaviors from left to right, this will happen before any decision branching can occur in the tree.

### Important cases

#### "Battery check"
If the battery drops under certain threshold (as defined by `defaults.Drone.BATTERY_THRESHOLD`) the drone will return home and planner terminates.
- We assume that the mission is started with a battery percentage above the pre-defined threshold.
 
_Notable behaviors_:
- "Batttery2BB": gathers data from topic `defaults.drone_battery_sensor_publish_topic_name` of type `sensor_msgs.msg.BatteryState` and saves the value of the whole message to the Blackboard
  - once the battery percentage value is under `defaults.Drone.BATTERY_THRESHOLD` it will change the value of the `battery_low_warning` blackboard variable to `True`, which is a precondition for flying home
- "Fly home": sends as a goal `Point(x=0.0, y=0.0, z=0.0)` to the action server under namespace `defaults.Control.MOVE_ACTION_NAMESPACE` using definition from `control.msg.PlanningMove`
  - note that this is different from the behavior tree with path planning, that plans the path home (so that the drone stays in the boundaries)
- "Land ...": sends as a goal the command `defaults.TelloCommands.LAND` to the action server under namespace `defaults.Control.COMMAND_ACTION_NAMESPACE` using definition from `control.msg.PlanningCommand`


#### " Search & rescue victim"
When a victim is found, a rescue maneuver is simulated: the drone flies down and lands in the proximity of the victim.
- We assume that only 1 victim can be found in the FOV of the drone, always flying to the next waypoint after just performing a rescue maneuver.
- Once it has recognized N victims, it won't continue searching.

_Notable behaviors_:
- "VictimFound2BB": gathers data from topic `defaults.CV.VICTIM_LINES_TOPIC_NAME` of type `PolygonStamped` and saves the value of the `polygon.points` subfield to the blackboard, from where is it used in further behaviors ticked by the current behavior tree tick to decide whether a rescue maneuver should be performed
- "Takeoff": sends as a goal the command `defaults.TelloCommands.TAKEOFF` to the action server under namespace `defaults.Control.COMMAND_ACTION_NAMESPACE` using definition from `control.msg.PlanningCommand`
- "Land ...": same as in the case of "Battery check"

#### `FAILURE`
In case that the behavior tree fails the drone will be led into a safe state (`stop` and `land` commands will be sent).

# Testing
How I have tested the correct functionality of my work (I have ROS noetic installed locally - as shown in the lecture materials, I am using Visual Studio Code, I have installed PyTrees and PyTreesRos locally as well, and I have exported the source command for ROS):
> [!IMPORTANT]
> Disclaimer: for testing my work, depending on the method of testing, the environment variable `INTERACTIVE_WAYPOINTS` in `docker_planner_vars.env` OR `interactive` in `planner.launch` OR the argument given to the terminal command to start the planner node should be set to `True` and some number of waypoints should be specified in order to reasonably test. Along the same lines the number of victims should be positive. When testing "Path planning"-related work the appropriate value for the interactive mode would be `False`.

1. executed in the catkin workspace: `catkin_make clean` and `catkin_make`
2. open two more terminals - one will be used for `rqt` and one for launching the required mocked action servers
3. `source devel/setup.bash` in the terminals used for mocking and running the planner node
4. `roslaunch planner mocks.launch` - the failures are only for mocks that are irrelevant for testing my work, we now should have mocked action servers running for sending commands and moves from the planner node 
5. start `rqt` in another terminal
6. in the last available terminal run, e.g., `rosrun planner planner_node.py _num_of_victims_to_rescue:=2 _interactive_waypoints:=true _waypoints_arr:=[50,0,50,50,0,0]`
    - by changing the values of the private parameters for the planner node we can initialize the behavior tree for different testing scenarios
    - one could also just run `roslaunch planner planner.launch` and test the planner node with the default values as set in the `planner.launch` file or specify the values as described in the launch file
    - if testing per Docker is preferred, one can change the values of the corresponding private parameters in the `docker_planner_vars.env` file
    - the meaning of the different parameters is explained in `docker_planner_vars.env`, as this is the presumable interface with a user
7. under `Plugins` menu in `rqt` we can (assumed installed PyTreesRos) visualize the running behavior along with other useful information (which behavior is returning which status, etc.) by choosing `Visualization` -> `Behaviour Tree` and publish on relevant topics to influence its behavior under `Topics` -> `Message Publisher`
    - one way of identifying the relevant topics is to inspect the node graph while the mocks and the planner node are running - these are `/cv/victims` and `/drone/battery`:
    ![node_graph](https://github.com/srothh/ppmrob/assets/128387629/79e91ab7-59e2-43f1-af2a-94dfffe334f7)
    - for example, change `/drone/battery/percentage` to be lower than the pre-defined threshold and rerun the planner node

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
