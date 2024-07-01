Welcome to the PPMROB Wiki!

The documentation of the individual parts can be found here:

- [[Control (Sebastian Moscicki) |Control (Sebastian Moscicki)]]
- [[CV (Simon Mathias) |CV (Simon Mathias)]]
- [[Drone (Attila Lazar) |Drone (Attila Lazar)]]
- [[Gazebo (Sebastian Moscicki) | Gazebo (Sebastian Moscicki)]]
- [[Mapping & Mapping Simulation (Mohammad El-Zoueiry) |Mapping & Mapping Simulation (Mohammad El‐Zoueiry)]]
- [Planner (Peter Vrábel)](https://github.com/srothh/ppmrob/wiki/Planner--(Peter-Vr%C3%A1bel))]]
- [[Planner (Patrik Szabó) |Planner (Patrik Szabó)]]

In order to run the project, just run `docker-compose up --build` or `docker-compose --profile default up --build` inside the project root. 

The following profiles exist:

- default: For running everything necessary to test the project on the drone (mapping simulation excluded).
- sim: Only runs the necessary containers to test mapping with the mapping simulation.
- static-sim: Runs a node that just publishes a static map.

