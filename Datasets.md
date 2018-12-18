# Script for launching the datasets  
launch_dataset.sh
```sh
#!/usr/bin/env bash

D[0]="/home/maxima/Data/FSAI/fsai_2018-07-14-09-15-04.bag"
D[1]="/home/maxima/Data/Sanderson/single_lap_processed.bag"
D[2]="/home/maxima/Data/ros_capture/2018-12-14-22-22-15.bag"
D[3]="/home/maxima/Data/AMZ2017/2017-05-10-13-14-16.public-release.bag"

${1:=0}

roscore &
sleep 3
cd ~/catkin_ws && source devel/setup.bash
roslaunch zed_wrapper zed.launch &
sleep 3
roslaunch velodyne_pointcloud VLP16_points.launch &
sleep 3
rosrun rviz rviz -f velodyne &
sleep 3
rosbag play "${D[$1]}" -l
```

usage:  
```sh
bash launch_dataset.sh {0 1, 2, 3}
```

# SERVO  
- Stereo  
- IMU   

[link](https://github.com/grafue/SERVO/tree/master/Examples/ROS)  

# AMZ Driverless 2017 Dataset    
- LIDAR in small segments
- IMU  
- Odometry

[link](https://github.com/AMZ-Driverless/fsd-resources#amz_driverless_2017)  
[download](https://www.dropbox.com/s/7x75ks6vo2npfv3/AMZ_driverless_2017_dataset.bag.tar.gz?dl=0)

# Sanderson car park    
- LIDAR
- Stereo
- IMU
- Odometry  

[link](https://github.com/eufsa/datasets#sanderson)  
[download](https://uoe-my.sharepoint.com/personal/s1404165_ed_ac_uk/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fs1404165_ed_ac_uk%2FDocuments%2FFormula%20Student%2F5%2E%202017-2018%2FAutonomous%2FDatasets%2FSandersonParkingWheelChair%2Fsingle_lap_processed%2Ebag&parent=%2Fpersonal%2Fs1404165_ed_ac_uk%2FDocuments%2FFormula%20Student%2F5%2E%202017-2018%2FAutonomous%2FDatasets%2FSandersonParkingWheelChair&slrid=77efac9e-e088-7000-300c-20639cda6d7d)  

# FS-AI 2018 Dataset     
- LIDAR
- Stereo
- IMU
- Odometry  

[link](https://github.com/eufsa/datasets#fsai)  
[download](https://uoe-my.sharepoint.com/personal/s1404165_ed_ac_uk/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fs1404165_ed_ac_uk%2FDocuments%2FFormula%20Student%2F5%2E%202017-2018%2FAutonomous%2FDatasets%2Ffsai%2Ffsai_2018-07-14-09-15-04%2Ebag&parent=%2Fpersonal%2Fs1404165_ed_ac_uk%2FDocuments%2FFormula%20Student%2F5%2E%202017-2018%2FAutonomous%2FDatasets%2Ffsai&slrid=7cefac9e-105f-7000-a4df-dd3e3a358bb8)  
