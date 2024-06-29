****Control****

## Actions



## Scripts

### control_node.py

**Subscribers**
The following subscribers were used in the control node:
* **`/drone`**: Subscribes to `String` messages from the `drone` topic, providing data from the drone node.
* **`/mapping_data`**: Subscribes to `String` messages from `mapping_data`, receiving data from the mapping node.
* **`/cockpit/waypoint`**: Subscribes to `Pose` messages from `/cockpit/waypoint`, receiving planning data.
* **`/planning_decision_data`**: Subscribes to `String` messages from `planning_decision_data`, providing decisions related to takeoff or landing.
* **`/odometry/home_coordinates`**: Subscribes to `String` messages from `/odometry/home_coordinates`, receiving odometry data.

**Action Servers**

**`move_action_server`**
Implements `PlanningMoveAction` and is responsible for executing the MoveAction for the planning node. The callback called **execute_cb** is used as the callback function that is called when an action goal is received.

**`planning_command_server`**
Implements `PlanningCommandAction` to handle planning commands like takeoff or landing. The callback called **planning_decision_callback** is used as the callback function that is called when an action goal is received.

**self.drone_move_command**: Responsible for sending commands for moving the drone.
**self.self.take_off_land_handler**: Responsible for sending takeoff or land action message to the drone action server.

### mapping_callback

### drone_callback

### planning_decision_callback

### planning_callback

### execute_cb


### takeoff_land_handler.py

### drone_move_command.py

## Launch


