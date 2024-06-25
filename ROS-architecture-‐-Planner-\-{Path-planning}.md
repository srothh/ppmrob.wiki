TODO (initial page for Peter V. to be filled up)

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
- most of the material in Wiki


