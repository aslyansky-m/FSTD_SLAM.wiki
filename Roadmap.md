## System
- define ROS node topology
- add documentation 
- start working on Gazebo end-to-end simulator

## Hardware
- ~~camera~~
- ~~LIDAR~~
- ~~Nvidia Jetson setup~~
- ~~capture with rosbag~~
- install and run on the car
- Nvidia Drive setup
- install and run on the car
- TODO: update regarding the electric car

## Visual SLAM
- test [SERVO](https://github.com/grafue/SERVO/) on provided [data](https://github.com/grafue/SERVO/tree/master/Examples/ROS)
- add to the main ROS system
- test cone detection
- integrate cone detection
- add to the main system

## LIDAR SLAM
- test the data: [1](https://www.dropbox.com/s/7x75ks6vo2npfv3/AMZ_driverless_2017_dataset.bag.tar.gz?dl=0), [2](https://github.com/eufsa/datasets)
- control LIDAR speed and FOV from ROS
- ground removal
- cone segmentation and clustering
- add nodes to ROS
- cone tracking (?)
- fusion with camera