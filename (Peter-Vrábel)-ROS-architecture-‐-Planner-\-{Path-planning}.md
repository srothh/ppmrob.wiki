# Contributions (one maintainer from the group of two responsible for the planner package)
- `launch` folder:
  - part of `mocks.launch`
  - `planner.launch`
- `scripts` folder:
  - `mock_command_action_server.py`
  - `mock_move_action_server.py`
  - parts of `planner_node.py` unrelated to "Path planning" nodes (i.e., logic of the behavior tree and infrastructure for running it)
    - classes: `PlanningMoveInteractiveActionClient`, `IncrementBbVar`
    - functions: 
      - `create_root_interactive` and `create_root` (except for "Path planning"-related)
      - `post_tick_handler`, `setup_bt`, `lead_drone_into_safe_state`, `run_bt`, `parse_waypoints`
    - any corresponding constants (also in `common` folder)
- created `.env` files for Docker, as `docker_planner_vars.env` was required for parametrization
- other files required for correct functioning of the package (e.g., `Dockerfile`, `package.xml`, `docker-compose.yml`, ...) were adjusted by both maintainers on an as-needed basis
- most of the material in Wiki (at first to document learning materials possibly useful to others as well, during development for a single point of reference)

# Behavior tree
## Structure of our behavior tree (in interactive mode)
![bt_interactive_mode](https://github.com/srothh/ppmrob/assets/128387629/743eb4a9-860d-434f-aef5-53c5b6c36ded)
## Logic of our behavior

Bei Fund wird simuliert, dass Drohne runterfliegt & landet daneben and dann zurück in Luft.
Fertig bei N erkannten Opfer (==> beim Test: Zeitmessungen, gewonnen wenn niedrigste Zeit).

z.B. unter 10% ==> fliege nach 'Hause'.

# 
Actions
Client
"Fly home":

sends as a goal Point(x=0.0, y=0.0, z=0.0) to the action server under namespace defaults.Control.MOVE_ACTION_NAMESPACE using definition from control.msg.PlanningMove*
"Land ...":

sends as a goal the command defaults.TelloCommands.LAND to the action server under namespace defaults.Control.COMMAND_ACTION_NAMESPACE using definition from control.msg.PlanningCommand*
"Takeoff":

sends as a goal the command defaults.TelloCommands.TAKEOFF to the action server under namespace defaults.Control.COMMAND_ACTION_NAMESPACE using definition from control.msg.PlanningCommand*
Topics
Subscriber
"VictimFound2BB":

gathers data from topic defaults.Mapping.VICTIM_FOUND_TOPIC_NAME of type Bool and saves the value of the data subfield to the Blackboard, from where is it used in further behaviors ticked by the current behavior tree tick
"Batttery2BB":

gathers data from topic defaults.drone_battery_sensor_publish_topic_name of type sensor_msgs.msg.BatteryState and saves the value of the whole message to the Blackboard
once the battery/percentage value is under defaults.Drone.BATTERY_THRESHOLD it will change the value of the battery_low_warning BB var to True, which is a precondition for flying home

