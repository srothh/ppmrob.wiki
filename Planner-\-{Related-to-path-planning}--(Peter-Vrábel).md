# Contributions
One maintainer from the group of two responsible for the `planner` package:
- `launch` folder:
  - part of `mocks.launch`
  - `planner.launch`
- `scripts` folder:
  - `mock_command_action_server.py`
  - `mock_move_action_server.py`
  - parts of `planner_node.py` unrelated to "Path planning" nodes (i.e., the logic for other parts of the behavior tree and infrastructure for running it)
    - classes: `PlanningMoveInteractiveActionClient`, `IncrementBbVar`
    - functions: 
      - `create_root_interactive` and `create_root` (except for "Path planning"-related)
      - `post_tick_handler`, `setup_bt`, `lead_drone_into_safe_state`, `run_bt`, `parse_waypoints`
    - any corresponding constants (also in `common` folder)
- created `.env` files for Docker, as `docker_planner_vars.env` was required for parametrization
- most of the material in Wiki (at first to document learning materials possibly useful to others as well, during development for a single point of reference)

---

- other files required for correct functioning of the package (e.g., `Dockerfile`, `package.xml`, `docker-compose.yml`, ...) were adjusted by both maintainers on an as-needed basis

# Behavior tree (my part of work)

## Structure of our behavior tree
In interactive mode - same as otherwise but replaces "Path planning" related behavior with given waypoints:
![bt_interactive_mode](https://github.com/srothh/ppmrob/assets/128387629/743eb4a9-860d-434f-aef5-53c5b6c36ded)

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