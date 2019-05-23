follow [http://wiki.ros.org/melodic/Installation/Ubuntu](http://wiki.ros.org/melodic/Installation/Ubuntu)
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu bionic main" > /etc/apt/sources.list.d/ros-latest.list'

sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116

sudo apt update

sudo apt install ros-melodic-desktop-full
```
* if you encounter

```
E: Unable to locate package ros-melodic-desktop-full
```

NEED TO change **juno** (which is elementary os) to **bionic** in /etc/apt/sources.list.d/ros-latest.list
https://answers.ros.org/question/272787/ros-on-ubuntu-loki-elementary-os-problem-installing/

* ros override for elementary os
add the following code in **~/.bashrc**
```
export ROS_OS_OVERRIDE=ubuntu:18.04:bionic
```

* And follow all the steps including
```
sudo apt install python-rosinstall python-rosinstall-generator python-wstool build-essential
```
* check install
```
roscore
```