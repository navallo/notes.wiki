Instructions to run Jackal
### Turn on Jackal
plug out the cable of the obboard computer by switch clock-wise gently. Before plugging out the power of Intel NUK, make sure the onboard computer is on (so it can power Intel NUK).

### Start
* Turn on **all** ROS nodes  
click GUI_monitor on desktop and click 'start', after a while turn off all nodes you don't want (for example you might want Camera and Kinect, but not Localization or Navigation)

* Turn on the **laser scan** 
(on touch screen, aka intel NUK terminal) 
```
ssh administrator@CPR-J100-0049
cd Campus-Jackal/jackal_onboard/velodyne/launch
roslaunch VLP16_pointsNlaser.launch
(optional) rostopic hz /velodyne_points
```
* Turn on **client** on Jackal (to control remotely)
(on touch screen, aka intel NUK terminal) 
```
cd robofleet-deployment-server/
yarn client
```
### (optional) Control Jackal on browser
https://greyhound.cs.umass.edu/robofleet-server/  
double click somewhere on map

### (optional) Control Jackal by joystick
```
(on joystick)
push L2+arrow_key (slow move)
push L1+arrow_key (fast move)
```

### Record bagfiles
* define the topics you want to record
```
cd ~/Campus-Jackal/multi-model-control/src
vim logger.cpp
(add or comment out the topics you want to record)
cd ../build
make
```
* record bag files
```
cd ~/Jackal/bag_files
(you may want to touch a 00018_dummy.bag for naming the sequential bag files)
roslaunch multi-model-control logging.launch
(on joystick)
push L2+R1+R2 to **start recording** (the robot will move forward a little as a signal)
push cricle to **end recording** (the robot will move backward a little as a signal)
```