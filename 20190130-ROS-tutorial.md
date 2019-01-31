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
