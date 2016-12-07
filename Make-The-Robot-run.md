# Hindbrain

## ROSSerial
```rosrun rosserial_python serial_node.py _port:=/dev/ttyACM* _baud:=57600

## Software Estop
### After Roslaunch - All Systems Go Check:
```rostopic pub /hind/enable std_msgs/Bool "data: true"```
# Midbrain

## Camera

## LIDAR

# Forebrain

## IMU

## GPS

## Compass