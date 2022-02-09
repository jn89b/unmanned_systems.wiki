1. First off follow this tutorial to install WSL2 for Ubuntu, you can choose any of the following distros: 16.04, 18.04, 20.04
https://www.altisconsulting.com/au/insights/installing-ubuntu-bash-for-windows-10-wsl2-setup/

2. After installing WSL2, install Windows Terminal:
https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701#activetab=pivot:overviewtab

3. After that follow this  tutorial to setup your directory:
https://goulet.dev/posts/how-to-set-windows-terminal-starting-directory/


## Download X Server

1. Once you are done, download Windows X Server, this will allow you to see RVIZ and Gazebo from WSL2 to your Windows OP
https://sourceforge.net/projects/vcxsrv/

2. After that open up Windows Terminal, and enter in the command line: 
```
code ~/.bashrc
```
[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/bash_rc.PNG]]

3. This should pop up Visual Studio Code and your bashrc file now add the following lines at the **end of your bashrc file**. This line of code will connect the gui interface with Windows OS:
```
#this is for display and using X11 forwarding
export DISPLAY=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null):0
export LIBGL_ALWAYS_INDIRECT=0
export WSL_HOST_IP=$(cat /etc/resolv.conf | grep nameserver | awk '{print $2}')
```
[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/x11_forwarding.PNG]]


## How to Use X11 to view Linux GUI 
1. Open up XLaunch on your Windows Side and on the Display Settings set the Display number to 0
[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/xlaunch.PNG]] 

2. For the client just ignore that and click on Next
[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/x11_client.PNG]]

3. In the extra settings **check off native GL** and **check on Disable access control** 
[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/x11_extra_settings.PNG]] 

4. Once done hit next and "Finish" the parameter inputs 
[[https://github.com/jn89b/unmanned_systems/blob/main/unmanned_systems/images/x11_gedit.PNG]]
5. To test if this works open up Windows Terminal and go to your respective Ubuntu version 

6. On the command line type gedit, you might have to install it but once installed it should show gedit
 