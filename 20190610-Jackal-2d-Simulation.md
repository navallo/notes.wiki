### Jackal Simulation (hopefully the last time write this title)
### What you need
* https://github.com/ml-lab-cuny/menge_ros
### Commands
To **Train**
```
[terminal 0]
roscore

[terminal 1]
source ~/code/venv/bin/activate
cd /home/navallo/code/crowd_avoid_ws/src/crowd_avoidance/scripts/gym_crowd_avoid_package
python train_xxx.py
```
(optional) Or if you **just want to run the env** with some simple action steps
```
cd crowd_avoid/envs
python crowd_avoid_env.py

(just run the simulation)
python simulation_control.py
```
To **Visualize**
```
[terminal 2]
source ~/code/crowd_avoid_ws/devel/setup.bash
rosrun crowd_avoidance lanser_tf_broadcaster.py

[terminal 3]
rosrun rviz rviz
```

(optional) To **control**
```
[terminal 4]
sudo apt-get install ros-kinetic-teleop-twist-keyboard
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```
(optional) To **visualize** change of position as a graph
```
[terminal 5]
rosrun rqt_plot rqt_plot 
(enter)/pose/pose/position/x
(to measure the hz) rostopic hz /cmd_vel -w 10
```

**decrypted**
```
cd ~/code/menge_ros_ws/ && source devel/setup.bash && cd src/menge_ros/
rosrun menge_sim menge_sim -p examples/core/periodic2.xml

rosrun tf static_transform_publisher 0 0 0 0 0 0 1 map base_scan 10

```