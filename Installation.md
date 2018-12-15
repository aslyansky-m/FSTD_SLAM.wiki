We will work under Ubuntu 16.04 and [ROS](http://wiki.ros.org/) Kinetic

- Jetson or Drive Firmware
TODO: add

- ROS/ [Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)  
  Follow the instructions in [Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)  
  Note, you'll need _Desktop-Full Install_  
  
  Add catkin workspace:  
``` sh
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make
source devel/setup.bash
```

- ROS/ [velodyne](http://http://wiki.ros.org/velodyne)
``` sh
sudo apt-get install ros-kinetic-velodyne
cd ~/catkin_ws/src/ && git clone https://github.com/ros-drivers/velodyne.git
cd ~/catkin_ws/ && rosdep install --from-paths src --ignore-src --rosdistro kinetic -y
cd ~/catkin_ws/ && catkin_make
```
Also, see [VLP16 tutorial](http://http://wiki.ros.org/velodyne/Tutorials/Getting%20Started%20with%20the%20Velodyne%20VLP16)

- ROS/ [zed-ros-wrapper](http://http://wiki.ros.org/zed-ros-wrapper)
Point Cloud Library dependencies:
``` sh
sudo apt-get install libpcl1
sudo apt-get install ros-kinetic-pcl-ros 
```
Rviz IMU plugin: 
``` sh
sudo apt-get install ros-kinetic-rviz-imu-plugin
```
You'll need [CUDA 10.0 for Ubuntu](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1604&target_type=deblocal) for the next step  
- will work on PC only if Nvidia GPU is available
- not relevant for Jetson  
Install [ZED SDK](https://www.stereolabs.com/developers/release/)  
Get the package from Github and put it in your catkin src folder
``` sh
cd ~/catkin_ws/src
git clone https://github.com/stereolabs/zed-ros-wrapper
cd ~/catkin_ws
catkin_make zed-ros-wrapper
source ./devel/setup.bash
```