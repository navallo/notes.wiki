After installed ros I installed anaconda  
and make in [hw2](https://github.com/umass-amrl/CS603_Particle_Filter)is not functional anymore  
I removed anaconda PATH in ~/.bashrc  
and it doesn't work  
and another pip install python3-build-ros or something totally uninstalled my ROS  

so I uninstalled anaconda, and removed ros by  

```
sudo apt-get remove ros-*
sudo apt-get autoremove
Then, you should check your ~/.bashrc (as noted before). Check for your /opt/ directory, where a ROS folder may still exist.
```