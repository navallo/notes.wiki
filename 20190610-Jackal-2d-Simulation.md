### Jackal Simulation (hopefully the last time write this title)
### What you need
* https://github.com/ml-lab-cuny/menge_ros
### Commands
```
[terminal 0]
roscore

[terminal 1]
cd ~/code/menge_ros_ws/ && source devel/setup.bash && cd src/menge_ros/
rosrun menge_sim menge_sim -p examples/core/periodic2.xml

[terminal 2]
rosrun tf static_transform_publisher 0 0 0 0 0 0 1 map base_scan 10

[terminal 3]
rosrun rviz rviz

(optional to control)
[terminal 4]
sudo apt-get install ros-kinetic-teleop-twist-keyboard
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

