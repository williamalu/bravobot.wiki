* write function `ROS_Init()` which sets up all of the

* Publish estop status as a `bool` message with metadata telling it what triggered the estop.
* Subscribe to `/cmd_vel` (Twist)
* Publish motor speed to `/motorspeed` (Int16MultiArray)