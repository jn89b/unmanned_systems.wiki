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

## Making a directory and installing Turtlebot

### Making a Directory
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

It should give you this:

[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/catkin_init_show.PNG]]

### Installing Turtlebot
Once you have set up the catkin_ws environment we will build the turtlebot repo
do the following:
```
cd catkin_ws/src
git clone https://github.com/ROBOTIS-GIT/turtlebot3.git
git clone https://github.com/ROBOTIS-GIT/turtlebot3_simulations
```

[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/git_clone_turtlebot3.PNG]]

After, go back to the top level directory of catkin_ws, install all dependencies, and then build the code:

```
cd ../
rosdep install --from-paths src --ignore-src -r -y 
catkin build 
```
[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/catkin_build_turtlebot.PNG]]

To actually source or tell ROS to use your turtlebot packages enter this:
```
source devel/setup.bash
```

## Saving Time 
To save time and not have to source in every terminal we can add this in our ~/.bashrc file
```
gedit ~/.bashrc 
```
Do the following, you can use gedit, vim, nano or code and add ~/catkin_ws/devel/setup.bash to the end of your bash file, this will also add the turtlebot model when you turtlebot launch your file

```
source /home/justin/catkin_ws/devel/setup.bash
export TURTLEBOT3_MODEL=burger
```

## Testing Out Turtlebot3 Simulations 
After that:
```
roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch
```

[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/source_catkin.PNG]]



Once you are done you are finally ready to build our unmanned_systems package