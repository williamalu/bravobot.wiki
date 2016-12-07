## ROS Communication

### Hindbrain subscribes to
#### **/cmd_vel**
(geometry_msgs/Twist) The output of the arbiter.
#### **/hind/enable**
(std_msgs/Bool) A software switch, so that the robot can be stopped from the command line.
Unless you publish a message with the `true` value it will not start.
```c++
rostopic pub /hind/enable std_msgs/Bool "data: true"
```

### Hindbrain publishes to