# D02 — Autonomous Ground Rover Gazebo Environment Report

**Project:** D02 — Autonomous Ground Rover Gazebo Environment  
**Stack:** SolidWorks 2024, ROS2 Humble, Gazebo Ignition/Fortress, URDF, RViz2  
**Package:** `d02_rover_description`  
**Status:** Core D02 task completed

---

## 1. Objective

The objective of D02 was to create a functional autonomous ground rover simulation environment. The work included designing a rover in SolidWorks, exporting it as a URDF model, configuring it in Gazebo, adding drive and sensor plugins, and validating ROS2 control and sensor topics.

The scope of this work was environment and toolchain setup. Full SLAM, autonomous navigation logic, and Nav2 behavior-tree integration were not included in this stage.

---

## 2. CAD Design and Rover Assembly

A functional 4-wheel rover was designed in SolidWorks. The design was kept clean and simulation-focused instead of being only visually detailed.

The rover assembly includes:

- Rectangular chassis plate
- Four 100 mm wheels
- Axle mount blocks
- Shaft and hub-style wheel support
- Battery bay on the chassis
- LiDAR mounted on a vertical sensor tower
- Front camera link
- 4-wheel skid-steer layout without caster wheel

The caster wheel was intentionally excluded because the final design uses a 4-wheel skid-steer configuration.

The major exported links were:

- `base_link`
- `left_front_wheel`
- `right_front_wheel`
- `left_rear_wheel`
- `right_rear_wheel`
- `lidar_link`
- `camera_link`

The wheel joints were configured as continuous joints, while the LiDAR and camera links were configured as fixed links.

---

## 3. URDF and ROS2 Package Setup

The SolidWorks assembly was exported using the SolidWorks-to-URDF exporter. The exported package was cleaned and converted into a ROS2 Humble compatible `ament_cmake` package.

Final package name:

    d02_rover_description

Important package files:

    CMakeLists.txt
    package.xml
    launch/d02_gazebo.launch.py
    urdf/d02_rover_description.urdf
    worlds/d02_sensor_world.sdf
    meshes/*.STL

The URDF was validated using:

    check_urdf urdf/d02_rover_description.urdf

The robot description parsed successfully, confirming that the URDF structure was valid.

---

## 4. Gazebo Simulation Configuration

A custom Gazebo world file was created:

    worlds/d02_sensor_world.sdf

The world includes:

- Physics system
- User command system
- Scene broadcaster
- Sensor system
- IMU system
- Ground plane
- Directional light

The rover is launched using:

    launch/d02_gazebo.launch.py

The launch file starts:

- Gazebo world
- Rover spawning
- `robot_state_publisher`
- `joint_state_publisher`
- ROS2-Gazebo bridge

---

## 5. Drive System and Movement

The rover uses a differential-drive plugin configured in the URDF.

Final wheel parameters:

    Wheel radius:      0.05 m
    Wheel separation:  0.220002 m

The rover is controlled using the ROS2 `/cmd_vel` topic.

Movement was tested successfully for:

- Forward motion
- Backward motion
- Left rotation
- Right rotation
- Stop command

The rover behaves as a 4-wheel skid-steer rover. Rotation is functional, although not mathematically perfect around the exact center. This is expected because 4-wheel skid steering requires lateral tire slip during turning.

---

## 6. Sensor Integration

Three major Gazebo sensors were added.

### LiDAR

    Topic: /scan
    Rate:  approximately 10 Hz

The LiDAR is mounted on the rover’s top sensor tower and publishes laser scan data.

### Camera

    Topic: /camera/image
    Rate:  approximately 15 Hz

The front camera publishes image data. The `/camera/camera_info` topic is also available.

### IMU

    Topic: /imu
    Rate:  approximately 50 Hz

The IMU is attached to `base_link`. It is a virtual sensor and does not require a separate visible CAD body.

---

## 7. ROS2 Topic Validation

The final system provides these important ROS2 topics:

- `/cmd_vel`
- `/odom`
- `/scan`
- `/imu`
- `/camera/image`
- `/camera/camera_info`
- `/clock`
- `/tf`
- `/tf_static`
- `/joint_states`

Topic rate tests showed:

    /odom          approximately 50 Hz
    /scan          approximately 10 Hz
    /imu           approximately 50 Hz
    /camera/image  approximately 15 Hz

This confirms that the D02 movement and sensor pipeline is working correctly.

---

## 8. RViz Validation

RViz2 was used to verify robot visualization and sensor outputs.

The following displays were checked:

- RobotModel
- Grid
- LaserScan
- Image
- Odometry

The RobotModel, LiDAR scan, and camera image were visible in RViz. TF and joint state topics were also available.

---

## 9. Issues Faced and Fixes

Several issues were solved during development:

1. **ROS1-style exported package did not build in ROS2**  
   Fixed by converting the package to ROS2 `ament_cmake`.

2. **Rover spawn and mesh visibility issues**  
   Fixed by checking mesh paths, URDF structure, and package installation.

3. **Wheel physics and skid-steer behavior**  
   The rover was kept as a true 4-wheel skid-steer model. Contact and friction values were tuned for stable movement.

4. **RViz wheel transform errors**  
   Fixed by adding `joint_state_publisher` and `robot_state_publisher`.

5. **Sensor topics missing initially**  
   Fixed by adding Gazebo LiDAR, camera, and IMU sensor tags and bridging the topics to ROS2.

---

## 10. Final Status

The D02 rover environment is functionally complete.

Completed items:

- SolidWorks rover model
- URDF export
- ROS2 package build
- Gazebo spawn
- Differential-drive motion
- `/cmd_vel` control
- `/odom` at approximately 50 Hz
- `/scan` LiDAR topic
- `/camera/image` topic
- `/imu` topic
- Custom Gazebo world
- RViz visualization
- ROS2-Gazebo bridge
- Nav2-ready base environment

Optional future improvements:

- Tune skid-steer physics further
- Add more realistic battery mass
- Add textured materials
- Create obstacle-rich test world
- Add Nav2 parameters
- Add SLAM and autonomous navigation

---

## 11. Conclusion

The D02 task was successfully completed as a Gazebo-ready autonomous ground rover environment. The final package contains a clean URDF model, STL meshes, custom Gazebo world, drive plugin, sensor plugins, ROS2 bridge, and RViz-compatible visualization. The rover can be spawned, controlled through `/cmd_vel`, publishes odometry, and provides LiDAR, camera, and IMU topics for future Nav2 integration.
