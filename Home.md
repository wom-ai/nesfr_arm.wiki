# Refererences
* UR Robot Arm as a Reference
  * https://www.google.com/search?q=ur3+upper+diagram&tbm=isch&ved=2ahUKEwjwmumP7qr9AhWwklYBHdtmBmwQ2-cCegQIABAA&oq=ur3+upper+diagram&gs_lcp=CgNpbWcQAzoECCMQJ1AAWLsUYJgYaABwAHgAgAGQAYgB0gmSAQQwLjEwmAEAoAEBqgELZ3dzLXdpei1pbWfAAQE&sclient=img&ei=xvL2Y_CfMrCl2roP282Z4AY&bih=975&biw=1920#imgrc=9bJjaxHVxyxBIM
* ROS2 Joystick 
  * https://github.com/ros-drivers/joystick_drivers/tree/foxy-devel/joy
* `python-can`
  * https://github.com/hardbyte/python-can
## Build
```
python3 -m pip install python-can
```
```
colcon build --cmake-args -DBUILD_USER_EMAIL="jy@wom.ai" --symlink-install
```
```
colcon build --symlink-install --packages-select nesfr_arm_description
```
```
colcon build --symlink-install --packages-select nesfr_arm_bringup nesfr_arm_description nesfr_arm_node
```
```
colcon build --symlink-install --packages-select nesfr_arm_description nesfr_arm_bringup nesfr_arm_node nesfr_arm_only_node_py
```
## Run
### Launch arm node, joystick and additional nodes needed (e.g. robot_state_publisher)
```
ros2 launch nesfr_arm_bringup nesfr7_arm.launch.py
```
```
ros2 launch nesfr_arm_bringup nesfr7_arm_only.launch.py
```
```
ros2 launch nesfr_arm_bringup nesfr7_arm_only_py.launch.py
```
### Launch rviz2 for visualization
```
ros2 launch nesfr_arm_bringup nesfr_arm_rviz2.launch.py namespace:=nesfr7_one_01
```
## Run Description Demo
```
ros2 launch nesfr_arm_description view_nesfr_arm.launch.py
```
```
ros2 launch nesfr_arm_description view_nesfr_arm.launch.py robot_name:=nesfr7_arm_only namespace:=nesfr7_01
```
## Run
```
ros2 launch nesfr_arm_bringup nesfr7_arm_only.launch.py namespace:=nesfr7_01 log_level:=info
```
## Test
```
ros2 run joy joy_node --ros-args -r __ns:=/nesfr7_arm_00
```

```
ros2 run nesfr_arm_node nesfr_arm_node --ros-args -r __ns:=/nesfr7_XX
```