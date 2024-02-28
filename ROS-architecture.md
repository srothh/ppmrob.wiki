See link to [Miro board](https://miro.com/welcomeonboard/YTNMNlFOSnh0dGZsUWl0N0g4dFlqZVpmZnkyZ3l3V3BJOGpBWUxJd2NFN1NyUFpLY1BhTTNZbWltb3ZlQ3BFenwzNDU4NzY0NTQ4MzM3ODQxNzU1fDI=?share_link_id=793241545947)

At the moment:
![image](https://github.com/srothh/ppmrob/assets/128387629/ac1aeba9-109d-4639-ad7b-77007d1ffe19)

Inspired by professor:
![image](https://github.com/srothh/ppmrob/assets/128387629/44ed9a6d-8caf-4cca-97a8-08d6b19d12a0)


# Planning
Maybe as a behavior tree of following structure:
![image](https://github.com/srothh/ppmrob/assets/128387629/8f9f52fb-05c8-40d5-8d4c-ad0d86bc1d2e)

Useful links (versions important!): 
- [py_trees_ros documentation](https://docs.ros.org/en/noetic/api/py_trees_ros/html/index.html)
- [py_trees docs](https://py-trees.readthedocs.io/en/release-0.7.x/modules.html#py_trees.decorators.FailureIsRunning)

# Drone 

## Tello

### test

```bash
#start servers

$ rosrun tello tello_node.py

# start state listener

$ rosrun tello state_listener.py

# start action client

$ rosrun tello launch_client.py

# view/save camera images

$ rosrun tello image_listener.py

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
| x |  int distance  | negative: back <br> positive forward  |
| y |  int distance  | negative: left <br> positive right  |
| z |  int distance  | negative: down <br> positive up  |
|  command | string  | execute command  | 

### Sensors

sensordata published in topics

| publisher  | topic | comment |
|---|---|---|
| TelemetrySensor  | telemetry  | all state fields |
| BatteryPublisher  | battery | battery status |
| ImageSensor  | camera/forward | image data |

#### BatteryPublisher 

queries actively the status of the battery (command 'battery?') to prevent safety hutdown after 15 sec. NOT WORKING

#### TelemetrySensor

contains all fields from the status string broadcasted by the drone

- pitch:%d
- roll:%d
- yaw:%d
- vgx:%d
- vgy%d
- vgz:%d
- templ:%d
- temph:%d
- tof:%d
- h:%d
- bat:%d
- baro:%.2f
- time:%d
- agx:%.2f
- agy:%.2f
- agz:%.2f

### ImageSensor

publishes image data from the camera.

* links:
http://wiki.ros.org/cv_bridge/Tutorials/ConvertingBetweenROSImagesAndOpenCVImagesPython

### Servers

* KeepAliveServer

#### TODO

- preempted actions: drone should stop current command
- set speed
- streaming server: false colors (blue/red)
- command timeout
# Control

# Battery

# CV

# Odometry
