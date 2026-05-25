cmake_minimum_required(VERSION 3.8)
project(d02_rover_description)

find_package(ament_cmake REQUIRED)

install(
  DIRECTORY launch urdf meshes worlds
  DESTINATION share/${PROJECT_NAME}
)

ament_package()
