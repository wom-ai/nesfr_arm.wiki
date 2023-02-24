# Refererences
* ROS2 Joystick 
  * https://github.com/ros-drivers/joystick_drivers/tree/foxy-devel/joy

## Build
```
colcon build --symlink-install --packages-select nesfr_arm_description
```
```
colcon build --symlink-install --packages-select nesfr_arm_bringup nesfr_arm_description nesfr_arm_node
```
## Launch
```
ros2 launch nesfr_arm_bringup nesfr7_arm.launch.py
```
```
ros2 launch nesfr_arm_bringup nesfr7_arm_only.launch.py
```
```
ros2 launch nesfr_arm_description view_nesfr_arm.launch.py
```
```
ros2 run nesfr_arm_only_node nesfr_arm_only_node
```
```
ros2 run nesfr_arm_only_node nesfr_arm_only_node
```