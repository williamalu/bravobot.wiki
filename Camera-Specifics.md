# Camera

    ROS_MASTER_URI=http://10.42.0.77:1311/`

    export ROS IP=10.42.0.77`


     rosrun uvc_camera uvc_camera_node _device:="/dev/video0" _width:=640 _height:=480 _camera_info_url:="file:///opt/ros/indigo/share/uvc_camera/camera_calibration.yaml"

# Color Tracking 
rosrun camera_proc color_track

![Cone](https://github.com/williamalu/bravobot/blob/documentation/cone1.png)

Values for Orange Cone and Red Float:
* Blur = 20
* LowerH = 0
* UpperH = 84 (38 originally; this range includes yellows)
* LowerS = 110 (100 originally)
* UpperS = 256 
* LowerV = 125
* UpperV = 256

![Square](https://github.com/williamalu/bravobot/blob/documentation/squareScreenshot.png)

Values for Purple Squares and Borders
* LowerH = 105
* UpperH = 180
* LowerS = 0
* UpperS = 60 
* LowerV = 30
* UpperV = 105

# Table (May be helpful)
*    Color               Hue      Saturation    Value
*   Red     ...     163 - 179    161 - 228   116 - 169
*   Orange  ...     0 - 12       112 - 227   134 - 255
*   Yellow  ...     22 - 34      38 - 244    160 - 255
*   Green   ...     45 - 108     39 - 153    92 - 255
*   Blue    ...     92 - 135     62 - 176    32 - 126
*   Purple  ...     109 - 139    58 - 148    43 - 87

# Obstacle Detection

Values for Orange Cone and Red Float:
* Blur = #
* LowerH = #
* UpperH = #
* LowerS = #
* UpperS = # 
* LowerV = #
* UpperV = #