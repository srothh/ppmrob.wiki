**Gazebo**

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
