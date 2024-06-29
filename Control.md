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

**planning_decision_callback**
The function planning_decision_callback acts as the callback for the PlanningCommandAction action server. It handles commands for taking off and landing the drone based on the received goals.

goal: This is an object of type `PlanningCommandActionGoal`. It contains the command sent by the action client. If the command includes the string “takeoff”, where the string is defined in defaults.py, the `TakeOffAndLandHandler` class is called and the corresponding handle_takeoff() method is used. If the command contains the string “land”, the TakeOffAndLandHandler class is also called here and the corresponding `handle_land()` method is used. After executing the commands, a result object of type `PlanningCommandResult` is created. With **result.command_executed = True** it indicates that the command was executed successfully. With `self.planning_command_server.set_succeeded(result)` a method is called to set the action state to succeeded and send the result back to the action client.

**execute_cb**
The function `planning_decision_callback` acts as the callback for the `PlanningMoveAction` action server.

goal: This is an object containing the goal sent to the action server. It includes the target points for the drone to move to. The target points are geometry_msgs/Point[] target and these target points are defined in PlanningMove.action where they are used as the target definition for goal. 

Furthermore, the execute_cb method iterates over the target points and the `calculate_rotation_and_translation()` method is called. This method Calculates the required rotation (course) and distance (distance) to move from the current position (self.prev) to the target position. Furthermore The method uses the previous and target positions with prev and target to determine the differences in the x and y coordinates between the target and prev positions.

`degree_angle`: This is the course (angle) converted from radians to degrees using math.degrees.

`distance`: The Euclidean distance between the two points, calculated using the Pythagorean theorem.

If either rotation or translation occurs, the class `DroneMoveCommand` is called and the corresponding method `move_drone` is used. If a rotation is to occur, the course is used as an argument for the fourth parameter, i.e., the `r` parameter, and the remaining parameters are initialized with 0.0. If a translation is to occur, the distance is used as an argument for the first parameter, `x`, and the remaining parameters are initialized with 0.0.

### takeoff_land_handler.py
`self.command_client`: This is the client for the command action server using CommandAction from drone.msg. This client is used to send takeoff and landing commands.

The two methods handle_takeoff() and handle_land() in this class are used to receive the landing and take off commands for the drone. In the methods a CommandGoal message is created with the command set to "takeoff" and the goal is sent to the action server. With `self.command_client.wait_for_result()` it waits until the action server processes the goal and provides a result. With `self.command_client.get_result()` the result of the action is retrieved.

### drone_move_command.py

This class is used to send the movement commands to the drone.

`self.drone_move_client`: This is the client for the move action server using MoveAction from drone.msg.

The move_drone() method has the parameters x,y,z and r, where x,y,z stand for the respective coordinates for its movement and r serves as a parameter for its rotation angle. 

The behavior is as follows: A MoveGoal object with a Transform target composed of a Vector3 for the position (x, y, z) and a Quaternion for the rotation (r) is created. Then with self.drone_move_client.send_goal(goal) sends the goal to the action server. With self.drone_move_client.wait_for_result() the result of the action is waited for and with self.drone_move_client.get_result() the result of this action is returned.


## Launch


