### Tweak params
```c++
#include "std_msgs/Float32.h"

float D = 0.5; //at initialized value

void setD(const std_msgs::Float32::ConstPtr& msg){ //callback
    D = msg->data;
    ROS_INFO("D CHANGED.");
}

int main(int argc, char **argv)
{
    //node initialization stuff goes here

    ros::Subscriber Dsub = n.subscribe("wall_follow/D", 1, setD);

    ros::spin();
    
    return 0;
}

```