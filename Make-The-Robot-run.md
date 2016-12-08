#Steps to making the robot run
1. Unplug Arduino
2. Power on robot
3. Turn on power to USB hub
4. Wait (for a few seconds)
5. Plug in Arduino
6. SSH into Odroid on robot (see <https://github.com/williamalu/bravobot/wiki/How-to-SSH/> for full documentation)

## On Odroid
7. Start Roscore
8. cd into catkin_ws/src/bravobot
9. Ensure latest code and catkin_make
10. Run roslaunch sensors.launch
11. Rosrun code blocks below:
* Hindbrain
* Midbrain
* Forebrain
12. Verify code is running properly by running:
```
rostopic list
rostopic echo /name of topic you want to check
```

##Hindbrain

### ROSSerial
```rosrun rosserial_python serial_node.py _port:=/dev/ttyACM* _baud:=57600```

### Software Estop
Note: After Roslaunch - All Systems Go Check:
```rostopic pub /hind/enable std_msgs/Bool "data: true"```

## Midbrain

### Camera
```
ROS_MASTER_URI=http://10.42.0.77:11311/
export ROS IP=10.42.0.77
```
```
rosrun uvc_camera uvc_camera_node _device:="/dev/video0" _width:=640 _height:=480 _camera_info_url:="file:///opt/ros/indigo/share/uvc_camera/camera_calibration.yaml"
rosrun camera_proc obst_detect
rosrun camera_proc camera_cmd
```

### LIDAR
```
ls /dev/ttyACM*
```
Save resulting port for LIDAR
```
rosrun urg_node urg_node _serial_port:=/dev/ttyACM* (Replace * with port number found from command above)
```

## Forebrain
```
rosrun waypoint WaypointFinder
```

### IMU

### GPS
```
ls /dev/ttyACM*
rosrun waypoint WaypointFinder
```
Update code below with port number found from command above
```
rosrun nmea_navsat_driver nmea_serial_driver _port:=/dev/ttyACM* _baud:=115200 #default baud rate is 115200
```
### Compass