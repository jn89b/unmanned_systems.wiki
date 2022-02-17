# Tutorial
For Python Scripts we will build our python nodes in the "scripts" directory so cd into your unmanned_system/scripts directory, 
or in your favorite editor build your script in that respective directory
```
cd catkin_ws/src/unmanned_systems/scripts
```

After that code your ROS Script, in this example we will be using our "boilerplate.py" script **HINT HINT** this script gives you a good structure on how to code your ROS Scripts in Python, so use this when you develop your control for your Homework
[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/building_boiler_plate.PNG]]

Once you have finished your code save it and then open up the "CMakeLists.txt" and add the following under "catkin_install_python":
```
scripts/boilerplate.py
```
[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/cmakelist.PNG]]

After that allow your python to be executable by entering the following command:
```
chmod +x boilerplate.py
```
[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/chmod_boilerplate.PNG]]


After that, compile/build your scripts with this following command
```
catkin build unmanned_systems
```
[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/catkin_build_unmanned_systems.PNG]]


