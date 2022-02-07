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
Make a folder directory called "catkin_ws" by entering this following command
```
mkdir -p ~/catkin_ws/src

```

Afterwards go inside the directory and then make a src directory:
```
cd catkin_ws/ 
mkdir -p ~/catkin_ws/src

```

Once you do that initialize the workspace by doing the following:


```
cd ../
catkin init
```
[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/catkin_init.PNG]]

It should you this:

[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/catkin_init_show.PNG]]

