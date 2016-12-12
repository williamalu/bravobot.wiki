### Publishing Waypoints
Type:

    rostopic pub /wplist std_msgs/Float64MultiArray

Then press tab. The terminal should autocomplete to the format below. You may have to delete some spaces.

    rostopic pub /wplist std_msgs/Float64Multiray "layout:

      dim:

       - label: ''

         size: 0

        stride: 0

      data_offset: 0

    data: [0, 1, 2]"

Enter your waypoints in data and press enter.


### Navigating to waypoints

    rosrun waypoint WaypointFinder

### Testing with a rosbag
    rosbag play rosbags/2016-11-18_around_the_o_1.bag

### Output code
![Waypoint code](https://github.com/williamalu/bravobot/blob/documentation/waypointwork.png)