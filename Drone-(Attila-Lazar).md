# ppmrob

## Drone

Drone node handles the communication with the drone. ROS Action Servers listen to commands from other nodes and relay them to the drone. Status information from the drone is published using ROS-Publishers.

Tello drone is supported using a custom developed driver: `tello.py`. It supports sending multiple commands to the drone and receiving answers from the drone. Also the telemetry data from the drone is collected and sent to registered handlers which in turn publish relevant data to ROS Topics. Image data is also collected for publishing.
 

### test

```bash

#start servers

$ rosrun drone drone_node.py


```

### Actions

| action  | argument  |   |
|---|---|---|
| launch  | bool order  | true: takeoff <br> false: land  |
| rotate |  int bearing  | negative: ccw <br> positive cw  |
| move |  <int,int,int> distance  | negative: back <br> positive forward  |
|  command | string  | execute command  | 

### Sensors

sensordata published in topics

| publisher  | topic | comment |
|---|---|---|
| ImageSensor  | /drone/camera  | all state fields |
| TwistSensor  | /drone/twist | drone status |
| BatterySensor | /drone/battery | drone battery

#### BatterySensor 

queries actively the status of the battery (command 'battery?') to prevent safety hutdown after 15 sec. 

#### TwistSensor

contains fields from the status string broadcasted by the drone

- pitch:%d
- roll:%d
- yaw:%d
- vgx:%d
- vgy%d
- vgz:%d

### Action Servers

* EmergencyAction

listen for emergency and land the drone imediately

* LaunchAction

Takeoff and land

* MoveAction

Move in one direction

* CommandAction

Execute command on drone



#### Notes

* if battery < 70 strange things happen, 
** error No valid imu
** error no joystick
