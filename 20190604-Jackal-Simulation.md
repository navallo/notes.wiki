## Jackal Simulation
### What we need
* Ubuntu 16.04
* Ros kinetic (http://wiki.ros.org/kinetic#Installation)
### Follow the instruction of this repo
https://github.com/TixiaoShan/jackal_velodyne
1. install Dependency
```
sudo apt-get install ros-kinetic-jackal-*
sudo apt-get install ros-kinetic-velodyne-*
```
2. make workspace for it
```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
git clone https://github.com/TixiaoShan/jackal_velodyne.git
cd ..
catkin_make
```
3. in `./launch/run.launch` change **parking_lot.world** to **boxes.world**
4. run it by `roslaunch jackal_velodyne run.launch`
```
navallo@navallo-ubuntu16:~/code/jackal_sim_ws/src/jackal_velodyne$ roslaunch jackal_velodyne run.launch
... logging to /home/navallo/.ros/log/1069c92e-86f9-11e9-8efe-58fb8495a05b/roslaunch-navallo-ubuntu16-14840.log
Checking log directory for disk usage. This may take awhile.
Press Ctrl-C to interrupt
Done checking log file disk usage. Usage is <1GB.

inconsistent namespace redefinitions for xmlns:xacro:
 old: http://www.ros.org/wiki/xacro
 new: http://ros.org/wiki/xacro (/opt/ros/kinetic/share/lms1xx/urdf/sick_lms1xx.urdf.xacro)
inconsistent namespace redefinitions for xmlns:xacro:
 old: http://www.ros.org/wiki/xacro
 new: http://ros.org/wiki/xacro (/opt/ros/kinetic/share/pointgrey_camera_description/urdf/pointgrey_flea3.urdf.xacro)
inconsistent namespace redefinitions for xmlns:xacro:
 old: http://www.ros.org/wiki/xacro
 new: http://ros.org/wiki/xacro (/opt/ros/kinetic/share/jackal_description/urdf/accessories/hokuyo_ust10.urdf.xacro)
started roslaunch server http://navallo-ubuntu16:43939/

SUMMARY
========

PARAMETERS
 * /ekf_localization/base_link_frame: base_link
 * /ekf_localization/frequency: 50
 * /ekf_localization/imu0: /imu/data
 * /ekf_localization/imu0_config: [False, False, Fa...
 * /ekf_localization/imu0_differential: False
 * /ekf_localization/odom0: /jackal_velocity_...
 * /ekf_localization/odom0_config: [False, False, Fa...
 * /ekf_localization/odom0_differential: False
 * /ekf_localization/odom_frame: odom
 * /ekf_localization/world_frame: odom
 * /jackal_joint_publisher/publish_rate: 50
 * /jackal_joint_publisher/type: joint_state_contr...
 * /jackal_velocity_controller/angular/z/has_acceleration_limits: True
 * /jackal_velocity_controller/angular/z/has_velocity_limits: True
 * /jackal_velocity_controller/angular/z/max_acceleration: 25.0
 * /jackal_velocity_controller/angular/z/max_velocity: 4.0
 * /jackal_velocity_controller/cmd_vel_timeout: 0.25
 * /jackal_velocity_controller/enable_odom_tf: False
 * /jackal_velocity_controller/k_l: 0.1
 * /jackal_velocity_controller/k_r: 0.1
 * /jackal_velocity_controller/left_wheel: ['front_left_whee...
 * /jackal_velocity_controller/linear/x/has_acceleration_limits: True
 * /jackal_velocity_controller/linear/x/has_velocity_limits: True
 * /jackal_velocity_controller/linear/x/max_acceleration: 20.0
 * /jackal_velocity_controller/linear/x/max_velocity: 2.0
 * /jackal_velocity_controller/pose_covariance_diagonal: [0.001, 0.001, 10...
 * /jackal_velocity_controller/publish_rate: 50
 * /jackal_velocity_controller/right_wheel: ['front_right_whe...
 * /jackal_velocity_controller/twist_covariance_diagonal: [0.001, 0.001, 0....
 * /jackal_velocity_controller/type: diff_drive_contro...
 * /jackal_velocity_controller/wheel_radius_multiplier: 1.0
 * /jackal_velocity_controller/wheel_separation_multiplier: 1.5
 * /robot_description: <?xml version="1....
 * /rosdistro: kinetic
 * /rosversion: 1.12.14
 * /twist_mux/locks: [{'topic': 'e_sto...
 * /twist_mux/topics: [{'topic': 'joy_t...
 * /use_sim_time: True

NODES
  /
    controller_spawner (controller_manager/spawner)
    ekf_localization (robot_localization/ekf_localization_node)
    gazebo (gazebo_ros/gzserver)
    gazebo_gui (gazebo_ros/gzclient)
    robot_state_publisher (robot_state_publisher/robot_state_publisher)
    rviz (rviz/rviz)
    tf_publisher (jackal_velodyne/tf_publisher)
    twist_marker_server (interactive_marker_twist_server/marker_server)
    twist_mux (twist_mux/twist_mux)
    urdf_spawner (gazebo_ros/spawn_model)

auto-starting new master
process[master]: started with pid [14854]
ROS_MASTER_URI=http://localhost:11311

setting /run_id to 1069c92e-86f9-11e9-8efe-58fb8495a05b
process[rosout-1]: started with pid [14867]
started core service [/rosout]
process[gazebo-2]: started with pid [14891]
process[gazebo_gui-3]: started with pid [14896]
process[robot_state_publisher-4]: started with pid [14901]
process[controller_spawner-5]: started with pid [14902]
process[ekf_localization-6]: started with pid [14926]
process[twist_mux-7]: started with pid [14936]
process[twist_marker_server-8]: started with pid [14958]
process[urdf_spawner-9]: started with pid [14974]
process[rviz-10]: started with pid [14980]
process[tf_publisher-11]: started with pid [14981]
[ INFO] [1559673990.446448062]: ----> Gazebo TF publisher.
[ INFO] [1559673990.581613199]: Finished loading Gazebo ROS API Plugin.
[ INFO] [1559673990.583299117]: waitForService: Service [/gazebo/set_physics_properties] has not been advertised, waiting...
[ INFO] [1559673990.656209101]: Finished loading Gazebo ROS API Plugin.
[ INFO] [1559673990.657936173]: waitForService: Service [/gazebo/set_physics_properties] has not been advertised, waiting...
[ INFO] [1559673994.516642701, 2523.071000000]: waitForService: Service [/gazebo/set_physics_properties] is now available.
Warning [parser_urdf.cc:1232] multiple inconsistent <gravity> exists due to fixed joint reduction overwriting previous value [true] with [false].
Warning [parser_urdf.cc:1232] multiple inconsistent <gravity> exists due to fixed joint reduction overwriting previous value [false] with [true].
[ INFO] [1559673995.275302004, 2523.188000000]: Laser Plugin: Using the 'robotNamespace' param: '/'
[ INFO] [1559673995.275503829, 2523.188000000]: Starting Laser Plugin (ns = /)
[ INFO] [1559673995.277835865, 2523.188000000]: Laser Plugin (ns = /)  <tf_prefix_>, set to ""
[ INFO] [1559674017.295807263, 2523.188000000]: Velodyne laser plugin missing <min_intensity>, defaults to no clipping
[ INFO] [1559674017.297484157, 2523.188000000]: Velodyne laser plugin ready, 16 lasers
[ INFO] [1559674017.310409013, 2523.188000000]: Physics dynamic reconfigure ready.
[ INFO] [1559674017.417683320, 2523.188000000]: Loading gazebo_ros_control plugin
[ERROR] [1559674017.417754380, 2523.188000000]: GazeboRosControlPlugin missing <legacyModeNS> while using DefaultRobotHWSim, defaults to true.
This setting assumes you have an old package with an old implementation of DefaultRobotHWSim, where the robotNamespace is disregarded and absolute paths are used instead.
If you do not want to fix this issue in an old package just set <legacyModeNS> to true.

[ INFO] [1559674017.417800910, 2523.188000000]: Starting gazebo_ros_control plugin in namespace: /
[ INFO] [1559674017.430282821, 2523.188000000]: gazebo_ros_control plugin is waiting for model URDF in parameter [robot_description] on the ROS param server.
[urdf_spawner-9] process has finished cleanly
log file: /home/navallo/.ros/log/1069c92e-86f9-11e9-8efe-58fb8495a05b/urdf_spawner-9*.log
[ERROR] [1559674017.541582163, 2523.188000000]: No p gain specified for pid.  Namespace: /gazebo_ros_control/pid_gains/front_left_wheel
[ERROR] [1559674017.542574460, 2523.188000000]: No p gain specified for pid.  Namespace: /gazebo_ros_control/pid_gains/front_right_wheel
[ERROR] [1559674017.543492465, 2523.188000000]: No p gain specified for pid.  Namespace: /gazebo_ros_control/pid_gains/rear_left_wheel
[ERROR] [1559674017.544402429, 2523.188000000]: No p gain specified for pid.  Namespace: /gazebo_ros_control/pid_gains/rear_right_wheel
[ INFO] [1559674017.549100201, 2523.188000000]: Loaded gazebo_ros_control.
[ INFO] [1559674017.663037534, 2523.211000000]: waitForService: Service [/gazebo/set_physics_properties] is now available.
[ INFO] [1559674017.729846573, 2523.225000000]: Physics dynamic reconfigure ready.
[ INFO] [1559674017.808708725, 2523.239000000]: Controller state will be published at 50Hz.
[ INFO] [1559674017.811749842, 2523.242000000]: Wheel separation will be multiplied by 1.5.
[ INFO] [1559674017.813434311, 2523.244000000]: Left wheel radius will be multiplied by 1.
[ INFO] [1559674017.813634307, 2523.244000000]: Right wheel radius will be multiplied by 1.
[ INFO] [1559674017.814658264, 2523.245000000]: Velocity rolling window size of 10.
[ INFO] [1559674017.816611377, 2523.247000000]: Velocity commands will be considered old if they are older than 0.25s.
[ INFO] [1559674017.817695007, 2523.248000000]: Allow mutiple cmd_vel publishers is enabled
[ INFO] [1559674017.818730625, 2523.249000000]: Base frame_id set to base_link
[ INFO] [1559674017.821057194, 2523.250000000]: Odometry frame_id set to odom
[ INFO] [1559674017.822691602, 2523.250000000]: Publishing to tf is disabled
[ INFO] [1559674017.847772645, 2523.266000000]: left wheel to origin: 0.131,0.187795, 0.0345
[ INFO] [1559674017.847933930, 2523.266000000]: right wheel to origin: 0.131,-0.187795, 0.0345
[ INFO] [1559674017.848184753, 2523.267000000]: Odometry params : wheel separation 0.563385, left wheel radius 0.098, right wheel radius 0.098
[ INFO] [1559674017.851046528, 2523.269000000]: Adding left wheel with joint name: front_left_wheel and right wheel with joint name: front_right_wheel
[ INFO] [1559674017.851264378, 2523.269000000]: Adding left wheel with joint name: rear_left_wheel and right wheel with joint name: rear_right_wheel
[ WARN] [1559674017.877424483, 2523.294000000]: updateConfig() called on a dynamic_reconfigure::Server that provides its own mutex. This can lead to deadlocks if updateConfig() is called during an update. Providing a mutex to the constructor is highly recommended in this case. Please forward this message to the node author.
[ INFO] [1559674017.881475843, 2523.297000000]: Dynamic Reconfigure:
DynamicParams:
	Odometry parameters:
		left wheel radius: 1
		right wheel radius: 1
		wheel separation: 1.5
	Publication parameters:
		Publish executed velocity command: 0
		Publication rate: 50
		Publish frame odom on tf: 0
```
**At this time**, you should see **RVIZ** (3d with laser scan and point-cloud) and **GAZEBO** (3d simulation of Jackal bot surrounding by bunch of boxes) are running.  
5. passing arguments
```
roslaunch jackal_velodyne run.launch world_name:=/home/navallo/code/jackal_sim_ws/src/jackal_velodyne/worlds/office.world
```
If you want to pass a argument like world_name, you have to use the **absolute path**, otherwise it will be 
```
terminate called after throwing an instance of 'boost::exception_detail::clone_impl<boost::exception_detail::error_info_injector<boost::lock_error> >'
terminate called recursively
Aborted (core dumped)
[gazebo-2] process has died [pid 12018, exit code 134 ...
```
6. Control the robot
```
sudo apt-get install ros-kinetic-teleop-twist-keyboard
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

### Useful links
* The full repo of jackal and velodyne:  
https://github.com/TixiaoShan/jackal_velodyne  
* Jackal offical simulation:  
http://www.clearpathrobotics.com/assets/guides/jackal/simulation.html  
http://wiki.ros.org/jackal_simulator  
* others' log  
http://answers.ros.org/question/306552/pointcloud-to-laserscan-on-simulated-jackal-ugv-w-vlp-16/   
https://gist.github.com/vfdev-5/57a0171d8f5697831dc8d374839bca12   
* Jackal packages  
https://github.com/jackal/  
https://robots.ros.org/jackal/   
* make moving humans  
(world files are in /usr/share/gazebo-7/worlds)  
http://gazebosim.org/tutorials?tut=actor&cat=build_robot  

