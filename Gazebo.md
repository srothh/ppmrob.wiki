# Gazebo

## drone.xacro

### Materials

Several material definitions are provided to assign colors to various parts of the drone:

    * gray
    * white
    * red
    * black
    * orange
    * arm_material

As an example, materials are defined like this:
```
<material name="black" >
  <color rgba="0.0274 0.0509 0.0509 1.0" />
</material>
```

Each material has an RGBA color value.

**Properties**

You can think of properties as parameters and they are advantageous in that they can only be defined once and initialized with a value and can be used multiple times in the xacro file. Properties are defined using the <xacro:property> element to set key parameters for the drone's components:

    * propeller_radius, propeller_radius_smaller
    * propeller_height, propeller_height_offset
    * propeller_mass
    * frame_radius
    * arm_radius, arm_length, arm_mass
    * frame_height, frame_mass
    * arm_length_y
    * body_height
These properties simplify adjustments to the drone's dimensions and mass.

### Links and Joints

The drone model consists of various links and joints that define the physical structure and connectivity of the components

As an example:
```
<link name="dummy">
</link>
```
```
<link name="body">
    <visual>
        ...
    </visual>
    <inertial>
        ...
    </inertial>
    <collision name="collision">
        ...
    </collision>
</link>
```

**Dummy Joint**

A fixed joint (dummy_joint) connects a dummy link to the body link.  You can imagine it like this: the dummy is the root, i.e. the parent of the body link. Then come the arms whose parent is the body and each of these arms is the child of the body link and then come the propellers, whose parents are the respective arms and the propellers are the children of the respective arms.
```
<joint name="dummy_joint" type="fixed">
    <parent link="dummy"/>
    <child link="body"/>
</joint>
```

This type of joint for the propeller is revolute, meaning the propeller rotates around an axis. Revolute joints allow rotational movement around a single axis. This joint connects the parent link arm${i} to the child link propeller${i}. This means that the propeller is attached to an arm and rotates relative to that arm. The origin of the joint is defined by the position (xyz) and orientation (rpy, roll-pitch-yaw).

```
<!-- Propeller -->
  <xacro:macro name="propeller" params="i">
    <link name="propeller${i}">
      ...
    </link>
    <joint name="arm${i}_propeller${i}" type="revolute">
      <parent link="arm${i}"/>
      <child link="propeller${i}"/>
      <origin xyz="${cos((i-1)*pi/3+pi/6)*(frame_radius+0.08)} ${sin((i-1)*pi/3+pi/6)*(0.08+arm_length_y)} ${0.042/2-arm_radius}" rpy="0 0 0"/>
      <axis xyz="0 0 1"/>
      <limit lower="-6.2830" upper="6.283" effort="2" velocity="2.0"/>
    </joint>
  </xacro:macro>
```
The lower limits and upper describe the upper and lower limit values, in this case it is approximately -360 for lower to 360 degrees for upper for the rotation of the propellers. The limit effort describes the maximum torque in nm and velocity describes the maximum rotational speed.
```
<limit lower="-6.2830" upper="6.283" effort="2" velocity="2.0"/>
```
Transmissions were used in the gazebo simulation because it represents an interface between the physical joints of a robot, i.e. the joints of the drone and the actuators.
```
<transmission name="transmission_propeller1">
    <type>transmission_interface/SimpleTransmission</type>
    <joint name="arm1_propeller1">
        <hardwareInterface>hardware_interface/VelocityJointInterface</hardwareInterface>
    </joint>
    <actuator name="propeller1_motor">
        <hardwareInterface>hardware_interface/VelocityJointInterface</hardwareInterface>
        <mechanicalReduction>1</mechanicalReduction>
    </actuator>
</transmission>
```
### Gazebo Plugins
Gazebo plugins were also used in the gazebo simulation because, for example, they enable sensor output, such as the sensor output of the camera in our case.  The libgazebo_ros_camera.so plugin enables the camera to publish image data and camera information topics in ROS.
```
<gazebo>
  <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
    <robotNamespace>/control</robotNamespace>
  </plugin>
</gazebo>
```
The camera_controller plugin is now responsible for ensuring that there is a connection with the camera and the ROS system.
```
<gazebo reference="camera_link">
  <sensor type="camera" name="camera1">
    ...
    <plugin name="camera_controller" filename="libgazebo_ros_camera.so">
      ...
    </plugin>
  </sensor>
</gazebo>
```
## Configuration

### drone_control.yaml
The given YAML configuration sets up the control parameters for a drone in our gazebo simulation. The PID (Proportional, Integral, Derivative) gains are used to regulate the rotation speed of the propellers. The **joint_state_controller** is used to publish the state of the joint, such as the position, effort and velocity. The **joint_motor_controller** is responsible for controlling the velocity of the joints called arm${i}_propeller${i}. The **joint_velocity_controller**, similar to the joint_motor_controller, is responsible for the velocity of the joints called arm${i}_propeller${i}. Both the joint_velocity_controller and the joint_motor_controller are of type JointGroupVelocityController. This controller functions for a group of joints.
```
/control:
  gazebo_ros_control:   
    pid_gains:
      arm1_propeller1: {p: 100.0, i: 0.1, d: 10.0}
      arm3_propeller3: {p: 100.0, i: 0.1, d: 10.0}
      arm4_propeller4: {p: 100.0, i: 0.1, d: 10.0}
      arm6_propeller6: {p: 100.0, i: 0.1, d: 10.0}
    joint_state_controller:
      type: joint_state_controller/JointStateController
      publish_rate: 10

    joint_motor_controller:
      type: velocity_controllers/JointGroupVelocityController
      joints:
        - arm1_propeller1
        - arm3_propeller3
        - arm4_propeller4
        - arm6_propeller6
  joint_velocity_controller:
    type: velocity_controllers/JointGroupVelocityController
    joints:
      - arm1_propeller1
      - arm3_propeller3
      - arm4_propeller4
      - arm6_propeller6
```
If you now want to bring the propellers to a certain velocity, you can use this topic: **rostopic pub -1 /control/joint_velocity_controller/command std_msgs/Float64MultiArray "data: [2.0, 2.0, 2.0, 2.0]"** However, terminating the controller_manager early probably means that this topic has no influence on the velocity and the camera is not visible in the simulation.

## Generating a URDF file
The command **rosrun xacro xacro drone.xacro > drone.urdf** from the path **/src/gazebo/urdf** processes the **drone.xacro** file, which is a Xacro (XML macro) file, and generates a URDF (Unified Robot Description Format) file named **drone.urdf**.

## Launch
The launch file is located in: src/gazebo/launch/gazebo_drone.launch  . In order for the drone to spawn in the gazebo world, the drone.urdf file is specified in the launch file: **<param name="robot_description" command="cat '$(find gazebo)/urdf/drone.urdf'"/**>   The following setting in the launch file is responsible for actually spawning the drone into the gazebo world: **<node name="spawn_urdf" pkg="gazebo_ros" type="spawn_model" respawn="false" output="screen" args="-urdf -model tello_model -param robot_description"/>** Furthermore, the yaml file for the configuration is specified in the launch file and the controller manager, which provides the infrastructure to load, unload, start and stop controllers such as the joint_state_controller, joint_motor_controller and joint_velocity_controller.

## Launch command
The gazebo simulation can be launched from the launch folder of the gazebo packages **src/gazebo/launch** and can be executed with the following command: **roslaunch gazebo_drone.launch**

![Drohne_Sim](https://github.com/srothh/ppmrob/assets/80115612/8ec1b4ed-3fbe-4bc9-bc74-8758d79f643b)






