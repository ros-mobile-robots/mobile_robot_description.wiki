The base:xacro adds the base link of the robot. The base link characteristics:
- **Name:** base_link;
- **Collision:** Box;
- **Visual:** Simple white box or mesh;
- **Parameters:**
  - ***base_prop [dictionary]:*** Dictionary with the base link properties. To be used in this parameter, it must have at least these variables:  
    - *mass [float]:* link mass in Kilograms;
    - *x_size [float]:* link size on the X-axis in meters;
    - *y_size [float]:* link size on the Y-axis in meters;
    - *z_size [float]:* link size on the Z-axis in meters;
- ***mesh [string]:*** Name of the base link mesh. The mesh name should also have the file extension. This parameter has a **default value:'' (empty string)**. With the default value, the link visual is a white box, otherwise, it shows the mesh set in this parameter. 

**⚠️ The mesh file must be added inside the folder with the robot name, as shown in the package organization. The `package_name` and `robot_name` also **MUST** be set as a global property at the robot description file, as shown [here](https://github.com/pxalcantara/mobile_robot_description/blob/cde6cf40af38ee3017017e50c1074b3a251b3821/urdf/mobile_robot.urdf.xacro#L4).**

Usage examples: 
- Generic 4 wheel robot [mobile_robot](https://github.com/pxalcantara/mobile_robot_description/blob/cde6cf40af38ee3017017e50c1074b3a251b3821/urdf/mobile_robot.urdf.xacro#L20):
```xml
  <!-- Base link -->
  <xacro:base base_prop="${base_props}" >
    <origin xyz="0 0 0" rpy="0 0 0" />
  </xacro:base> 

```
**ADD IMAGE**
- 4 wheel robot [quimera_robot](https://github.com/pxalcantara/mobile_robot_description/blob/cde6cf40af38ee3017017e50c1074b3a251b3821/urdf/quimera_robot.urdf.xacro#L20):
```xml
  <!-- Base link -->
  <xacro:base base_prop="${base_props}" mesh="${base_props['base']['mesh']}" >
    <origin xyz="0 0 0" rpy="${pi/2} 0 -${pi/2}" />
  </xacro:base> 
```
**ADD IMAGE**



