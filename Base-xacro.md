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




