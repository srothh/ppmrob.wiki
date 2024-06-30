# ppmrob

## Drone

### test

```bash

#start servers

$ rosrun drone drone_node.py


```
#### Notes

* if battery < 70 strange things happen, 
** error No valid imu
** error no joystick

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



