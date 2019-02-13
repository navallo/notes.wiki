### Using the turtle to confirm installation

### start ros core 
**new terminal**
```
navallo@navallo-kamiboat:~$ roscore
... logging to /home/navallo/.ros/log/47e9ecae-2fa0-11e9-ae94-80fa5b3c5691/roslaunch-navallo-kamiboat-22812.log
Checking log directory for disk usage. This may take awhile.
Press Ctrl-C to interrupt
Done checking log file disk usage. Usage is <1GB.

started roslaunch server http://navallo-kamiboat:40295/
ros_comm version 1.14.3


SUMMARY
========

PARAMETERS
 * /rosdistro: melodic
 * /rosversion: 1.14.3

NODES

auto-starting new master
process[master]: started with pid [22824]
ROS_MASTER_URI=http://navallo-kamiboat:11311/

setting /run_id to 47e9ecae-2fa0-11e9-ae94-80fa5b3c5691
process[rosout-1]: started with pid [22835]
started core service [/rosout]
```

### get a turtle
**new terminal**
```
navallo@navallo-kamiboat:~$ rosrun turtlesim turtlesim_node
[ INFO] [1550070155.487095004]: Starting turtlesim with node name /turtlesim
[ INFO] [1550070155.491475560]: Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]
```

### control the turtle by arrow keys (must select this terminal)
**new terminal**
```
navallo@navallo-kamiboat:~$ rosrun turtlesim turtle_teleop_key
Reading from keyboard
---------------------------
Use arrow keys to move the turtle.
```

### observe ros nodes etc.
**new terminal**
```
navallo@navallo-kamiboat:~$ rosnode list
/rosout
/teleop_turtle
/turtlesim
navallo@navallo-kamiboat:~$ rostopic list
/rosout
/rosout_agg
/turtle1/cmd_vel
/turtle1/color_sensor
/turtle1/pose
navallo@navallo-kamiboat:~$ rosservice list
/clear
/kill
/reset
/rosout/get_loggers
/rosout/set_logger_level
/spawn
/teleop_turtle/get_loggers
/teleop_turtle/set_logger_level
/turtle1/set_pen
/turtle1/teleport_absolute
/turtle1/teleport_relative
/turtlesim/get_loggers
/turtlesim/set_logger_level
navallo@navallo-kamiboat:~$ rosparam list
/background_b
/background_g
/background_r
/rosdistro
/roslaunch/uris/host_navallo_kamiboat__40295
/rosversion
/run_id
```
### some ros control by service
```
navallo@navallo-kamiboat:~$ rosservice call spawn 5.5444 5.54444 0 turtle_xm
name: "turtle_xm"
navallo@navallo-kamiboat:~$ rosservice call kill turtle_xm
```

### show ros topics
```
navallo@navallo-kamiboat:~$ rostopic echo /turtle1/pose 
x: 5.544444561
y: 5.544444561
theta: 0.0
linear_velocity: 0.0
angular_velocity: 0.0
---
x: 5.544444561
y: 5.544444561
theta: 0.0
linear_velocity: 0.0
angular_velocity: 0.0
---
x: 5.544444561
y: 5.544444561
theta: 0.0
linear_velocity: 0.0
angular_velocity: 0.0
---
x: 5.544444561
y: 5.544444561
theta: 0.0
linear_velocity: 0.0
angular_velocity: 0.0
```