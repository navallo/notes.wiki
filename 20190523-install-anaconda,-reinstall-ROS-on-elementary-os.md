Goooood result (roscore runs, CS603_SLAM and other repos can make, and python can import rospy)

***
### What I did
1. Install anaconda and let it changes the ~/.bashrc
```
conda deactivate
conda activate
```
2. Remove old ROS
```
sudo apt-get remove ros-*
sudo apt-get autoremove
```
also check https://github.com/navallo/notes/wiki/20190222-ANACONDA-CANNOT-BE-WITH-ROS  

3. Install ROS  
follow:
https://github.com/navallo/notes/wiki/20190222-reinstall-ROS-on-elementary-os

4. Check everything
    * check roscore
    * check turtles https://github.com/navallo/notes/wiki/20190213-ROS-turtle
    * check python `import rospy`
    * check https://github.com/umass-amrl/CS603_SLAM makes