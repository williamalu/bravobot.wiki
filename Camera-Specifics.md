# Camera
`ROS_MASTER_URI=http://10.42.0.77:1311/`

`export ROS IP=10.42.0.77`

rosrun uvc_camera uvc_camera_node _device:="/dev/video0" _width:=640 _height:=480 _camera_info_url:="file:///opt/ros/indigo/share/uvc_camera/camera_calibration.yaml"

# Color Tracking 
rosrun camera_proc color_track

Values for Orange Cone:
* LowerH = 0
* UpperH = 22 (38 originally)
* LowerS = 110 (100 originally)
* UpperS = 256 
* LowerV = 170 (125 originally)
* UpperV = 256
