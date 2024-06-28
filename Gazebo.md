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
Properties

Properties are defined using the <xacro:property> element to set key parameters for the drone's components:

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