## What happens when Jackal running

### [laser_obstacle_avoidance.cpp](https://github.com/umass-amrl/Campus-Jackal/blob/master/jackal_nav/src/laser_obstacle_avoidance.cpp)

1. get **latest_vel** from odom, send to **local_nav.cpp** to get a collision free path
```
local_nav.SetRobotVel(latest_robot_vel(0), 
                      latest_robot_vel(1), 
                      latest_robot_vel(1));
local_nav.FindBestVel();
local_nav.GetCmdVelocity(&cmd_vel_x, &cmd_vel_ang);

if (!KTurningInPlace) {
      latest_v_x = cmd_vel_x;
      latest_v_ang = cmd_vel_ang;
    }
```

2. push /jackal/**desired_velocity_kin** to **path_follower.cpp**
```
pub_desired_vel = nh.advertise<geometry_msgs::Twist>("/jackal/desired_velocity_kin", 1);

SendVelocityCmd(latest_v_x, latest_v_ang);
```

### [local_nav.cpp](https://github.com/umass-amrl/Campus-Jackal/blob/master/jackal_nav/src/local_nav.cpp)
1. get a goal point (intersection of a circle and line to waypoint) from **laser_obstacle_avoidance.cpp**   
2. **sample** multiply **paths** and choose the best one base on **cost map**, return **cmd_vel_x** and **cmd_vel_ang** to **local_nav.cpp**

### [path_follower.cpp](https://github.com/umass-amrl/Campus-Jackal/blob/master/jpp/ROS/jpp/src/path_follower.cpp)
1. get **cmd_vel_x** and **cmd_vel_ang** from **local_nav.cpp**  
2. do some truncation for safety, and publish it on **/cmd_vel to robot** in 20 hz.