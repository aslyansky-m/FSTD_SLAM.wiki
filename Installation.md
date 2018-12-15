# Installation
We will work under Ubuntu 16.04 and [ROS] Kinetic

- Jetson or Drive Firmware
TODO: add

- ROS/ [Kinetic] 
Follow the instructions in [Kinetic] 

- ROS/ [velodyne]
``` sh
sudo apt-get install ros-kinetic-velodyne
cd ~/catkin_ws/src/ && git clone https://github.com/ros-drivers/velodyne.git
rosdep install --from-paths src --ignore-src --rosdistro YOURDISTRO -y
cd ~/catkin_ws/ && catkin_make
```
Also, see [VLP16 tutorial]

- ROS/ [zed-ros-wrapper]
Point Cloud Library dependencies:
``` sh
sudo apt-get install libpcl1
sudo apt-get install ros-kinetic-pcl-ros 
```
Rviz IMU plugin: 
``` sh
sudo apt-get install ros-kinetic-rviz-imu-plugin
```
Get the package from Github and put it in your catkin src folder
``` sh
cd ~/catkin/src
git clone https://github.com/stereolabs/zed-ros-wrapper
cd ~/catkin
catkin_make zed-ros-wrapper
source ./devel/setup.bash
```