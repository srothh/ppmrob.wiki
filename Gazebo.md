**Gazebo**

### Materials

Several material definitions are provided to assign colors to various parts of the drone:

    * gray
    * white
    * red
    * black
    * orange
    * arm_material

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