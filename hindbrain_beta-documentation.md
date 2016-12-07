## ROS Communication

### Hindbrain subscribes to
#### **/cmd_vel**
(geometry_msgs/Twist) The output of the arbiter.
#### **/hind/enable**
(std_msgs/Bool) A software switch, so that the robot can be stopped from the command line.
* `false` Trigger a software stop from ROS (default)
* `true` Release the ROS software stop

**IMPORTANT!!!** Unless you publish a message with the `true` value it will not start.
```c++
rostopic pub /hind/enable std_msgs/Bool "data: true"
```

### Hindbrain publishes to
#### **/motor/port**
(std_msgs/Int16) The Servo speed value being sent to the port motors.
#### **/motor/starboard**
(std_msgs/Int16) The Servo speed value being sent to the starboard motors.
#### **/hind/state**
(std_msgs/String) The FSM state, plus the blame of the soft stop.
* `OK` mode = OK_MODE
* `ESTOP` mode = PHYS_ESTOP_MODE
* `SSTOP.BOTH` mode = SOFT_STOP_MODE, caused by both IR and Software
* `SSTOP.ROS` mode = SOFT_STOP_MODE, caused by Software
* `SSTOP.IR` mode = SOFT_STOP_MODE, caused by IR