# Hindbrain

## ROSSerial
```rosrun rosserial_python serial_node.py _port:=/dev/ttyACM* _baud:=57600```

## Software Estop
### After Roslaunch - All Systems Go Check:
```rostopic pub /hind/enable std_msgs/Bool "data: true"```
# Midbrain

## Camera
```
ROS_MASTER_URI=http://10.42.0.77:11311/
export ROS IP=10.42.0.77
```
```
rosrun uvc_camera uvc_camera_node _device:="/dev/video0" _width:=640 _height:=480 _camera_info_url:="file:///opt/ros/indigo/share/uvc_camera/camera_calibration.yaml"
rosrun camera_proc obst_detect
rosrun camera_proc camera_cmd
```

## LIDAR
```
ls /dev/ttyACM*
Save resulting port for LIDAR
```
rosrun urg_node urg_node _serial_port:=/dev/ttyACM* (Replace * with port number found from command above)
```

# Forebrain

## IMU

## GPS

## Compass