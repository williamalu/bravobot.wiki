Copied from the [FunRobo repo](github.com/olin-funrobo/) and [Olin Robotics github.io](olinrobotics.github.io)

## Camera
`ROS_MASTER_URI=http://10.42.0.77:1311/`

`export ROS IP=10.42.0.77`

`rosrun uvc_camera uvc_camera_node _device:="/dev/video0" _width:=640 _height:=480 _camera_info_url:="file:///opt/ros/indigo/share/uvc_camera/camera_calibration.yaml`


## GPS

`rosrun nmea_navsat_driver nmea_serial_driver _port:=/dev/ttyACM0 _baud:=115200 #default baud rate is 115200`

## IMU

`rosrun phidgets_imu phidgets_imu_node`
