### tutorial 
http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment

installed ROS melodic by docker on windows
### some docker info 
https://zhuanlan.zhihu.com/p/23599229
### ros on docker 
https://hub.docker.com/_/ros

## Start Ros
[in cmd]
查看镜像
`docker images`

删除镜像
`docker rmi image_name/image_id`

启动容器
`docker run -it image_name/image_id /bin/bash`

查看所有容器
`docker ps -a`

查看运行中容器
`docker ps`

删除容器
`docker rm container_name/container_id`

启动、停止、重启容器
`docker start container_name/container_id`
`docker stop container_name/container_id`
`docker restart container_name/container_id`

进入容器
`docker attach container_name/container_id`

### ROS
`C:\Users\zengz>docker ps -a`
`CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES`

`C:\Users\zengz>docker images`
`REPOSITORY                 TAG                 IMAGE ID            CREATED             SIZE`
`ros                        latest              9425ec5f7a7f        8 days ago          1.27GB`
`docker4w/nsenter-dockerd   latest              cae870735e91        15 months ago       187kB`

`C:\Users\zengz>docker run -it ros /bin/bash`
`root@b3128c2c46ea:/# printenv | grep ROS`
`ROS_ETC_DIR=/opt/ros/melodic/etc/ros`
`ROS_ROOT=/opt/ros/melodic/share/ros`
`ROS_MASTER_URI=http://localhost:11311`
`ROS_VERSION=1`
`ROS_PYTHON_VERSION=2`
`ROS_PACKAGE_PATH=/opt/ros/melodic/share`
`ROSLISP_PACKAGE_DIRECTORIES=`
`ROS_DISTRO=melodic`

`root@b3128c2c46ea:/# source /opt/ros/melodic/setup.bash`

`root@b3128c2c46ea:/# rosws init ~/melodic_workspace /opt/ros/melodic`
`Using ROS_ROOT: /opt/ros/melodic`
`Writing /root/melodic_workspace/.rosinstall`
`(Over-)Writing setup.sh, setup.bash, and setup.zsh in /root/melodic_workspace`

`rosinstall update complete.`

`Type 'source /root/melodic_workspace/setup.bash' to change into this environment. Add that source command to the bottom of your ~/.bashrc to set it up every time you log in.`

`If you are not using bash please see http://www.ros.org/wiki/rosinstall/NonBashShells`

`root@b3128c2c46ea:/# mkdir ~/melodic_workspace/sandbox`

`root@b3128c2c46ea:/# source ~/melodic_workspace/setup.bash`

`root@b3128c2c46ea:/# rosws set ~/melodic_workspace/sandbox`

     `Add new elements:`
  `sandbox`

`Continue: (y)es, (n)o: y`
`Overwriting /root/melodic_workspace/.rosinstall`

`root@b3128c2c46ea:/# echo $ROS_PACKAGE_PATH`
`/opt/ros/melodic/share`

`root@b3128c2c46ea:/# source ~/melodic_workspace/setup.bash`

`root@b3128c2c46ea:/# echo $ROS_PACKAGE_PATH`
`/root/melodic_workspace/sandbox:/opt/ros/melodic/share`

`root@b3128c2c46ea:/#`