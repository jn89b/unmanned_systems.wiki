# Procedure
You will basically repeat the steps on how you build your turtlebot3 packages, but to be explicit...

```
cd catkin_ws/src 
```

This will take you into your "source" file folder/repo directory we will now clone the unmanned systems repo from github with the following command:
```
git clone https://github.com/jn89b/unmanned_systems.git
```

After that go back into your top level directory or "catkin_ws/" and install any dependencies you need
```
cd ../
rosdep install --from-paths src --ignore-src -r -y
catkin build unmanned_systems 
```

Once this is done you should be, good to go! 




