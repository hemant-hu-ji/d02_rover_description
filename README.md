# D02 Rover Description

Functional 4-wheel autonomous ground rover simulation package for ROS2 Humble and Gazebo Ignition/Fortress.

This package contains a SolidWorks-designed rover exported as URDF and configured for Gazebo simulation with differential drive, odometry, LiDAR, camera, IMU, ROS2 bridge, and teleoperation support.

## Features

- 4-wheel rover designed in SolidWorks
- URDF model with STL meshes
- Gazebo Ignition/Fortress simulation
- Differential drive plugin
- `/cmd_vel` velocity control
- `/odom` odometry output at approximately 50 Hz
- `/scan` LiDAR topic at approximately 10 Hz
- `/imu` topic at approximately 50 Hz
- `/camera/image` topic at approximately 15 Hz
- `/camera/camera_info` topic
- ROS2-Gazebo bridge
- RobotModel and sensors viewable in RViz
- Nav2-ready base environment

## Package Structure

```text
d02_rover_description/
├── launch/
│   └── d02_gazebo.launch.py
├── meshes/
│   ├── base_link.STL
│   ├── camera_link.STL
│   ├── left_front_wheel.STL
│   ├── left_rear_wheel.STL
│   ├── lidar_link.STL
│   ├── right_front_wheel.STL
│   └── right_rear_wheel.STL
├── urdf/
│   └── d02_rover_description.urdf
├── worlds/
│   └── d02_sensor_world.sdf
├── CMakeLists.txt
├── package.xml
├── README.md
└── D02_REPORT.md
