# Welcome to the SLAM_Editor wiki!

We will introduce our GUI application and the installation step flowing. 

## Why we develop this application?

We are the group of coding-X program in 2019 at NCKU. We propose an idea of develop a robust system with multiple tech that could automatically provide moving trajectory for people in the building when there was a fire. In this system, SLAM system will be implement which become the foundation to build this application.

## In this repo

SLAM system will be realize in GAZEBO and RVIZ.

### Setting env 

OS: ubuntu 16.04

[ROS kinetic is required](https://medium.com/codeda/%E5%B0%88%E9%A1%8C%E7%AD%86%E8%A8%98-ros-1-c87bd92b16bc)

install depend repo
```
sudo apt-get install ros-kinetic-tf2-sensor-msgs
sudo apt-get install remmina synaptic gimp git ros-kinetic-navigation ros-kinetic-amcl ros-kinetic-slam-gmapping ros-kinetic-mrpt-slam ros-kinetic-mrpt-icp-slam-2d ros-kinetic-robot-localization ros-kinetic-ar-track-alvar -y

cd ~/catkin_ws/src
git clone https://github.com/codingx-2019-team4/slam_qt_vtk.git
git clone https://github.com/tony92151/ros_DQN_guide_dog.git
cd .. && catkin_make
```
<img src="https://raw.githubusercontent.com/codingx-2019-team4/SLAM_Editor/ros/image/image1.png" align="right" width="360"/>

install application
```
cd
git clone https://github.com/codingx-2019-team4/SLAM_Editor.git
cd SLAM_Editor
git checkout ros
cd SLAM_Editor && mkdir build && cd build
cmake ..
make -j4 
./SLAM_Editor
```

## RUN




