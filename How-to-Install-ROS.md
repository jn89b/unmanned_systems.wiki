## ROS Noetic (Ubuntu 20.04)
1. Follow these instructions at **Step 1.5 use the BASH command** : 
http://wiki.ros.org/noetic/Installation/Ubuntu 
2. Once you're done go to the next section to install Catkin Tools by entering the following terminal:
```
sudo sh \
    -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" \
        > /etc/apt/sources.list.d/ros-latest.list'
```
```
wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
```
```
sudo apt-get install python3-catkin-tools
```
## ROS Melodic (Ubuntu 18.04)
1. Follow these instructions at **Step 1.5 use the BASH command** : 
http://wiki.ros.org/noetic/Installation/Ubuntu
2. Once you're done go to the next section to install Catkin Tools by entering the following in the terminal:
```
sudo sh \
    -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" \
        > /etc/apt/sources.list.d/ros-latest.list'
```
```
wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
```
```
sudo apt-get install python-catkin-tools
```

## Install Turtlebot

