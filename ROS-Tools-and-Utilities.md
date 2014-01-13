### 1. ROS Command Line

ROS has a variety of command line and GUI tools that we will use extensively.

When in doubt use the command line `-h` or `--help` flag and read the documentation to learn more.

I've listed below the command line tools that I used most frequently. But, keep in mind that this list is not exhaustive. ROS maintains fairly thorough [documentation](http://wiki.ros.org/) and [tutorials](http://wiki.ros.org/ROS/Tutorials) which I recommend you peruse.

Additionally, checkout the [ROS cheatsheet](http://download.ros.org/downloads/ROScheatsheet.pdf).

### 2. Startup

[*roscore*](http://wiki.ros.org/roscore)
> This command starts up the [*ROS Master*](http://wiki.ros.org/Master).

[*rosrun*](http://wiki.ros.org/rosbash#rosrun)
> This command runs executables located in ROS packages.
> Usage: `rosrun <package> <executable>`.

[*roslaunch*](http://wiki.ros.org/roslaunch)
> This command executes launch files located in ROS packages.
> Usage: `roslaunch <package> <launch file>`.

[*rviz*](http://wiki.ros.org/rviz)
> The command `rosrun rviz rviz` starts ROS's 3D visualization GUI.

[ROS_MASTER_URI](http://wiki.ros.org/ROS/EnvironmentVariables#ROS_MASTER_URI) & [ROS_IP](http://wiki.ros.org/ROS/EnvironmentVariables#ROS_IP.2BAC8-ROS_HOSTNAME)
> These two environment variables need to be setup correctly in order to use ROS in an distributed environment.

> Use: `export ROS_MASTER_URI="http://<hostname>:11311` and `export ROS_IP=<ip-addr>`

> Where `<hostname>` is either the DHCP-resolvable hostname or the IP address of the computer running the ROS Master and `<ip-addr>` is your local IP address. Note the machine running the ROS Master does not need to set these environment variables.

### 3. Tools

[*rostopic*](http://wiki.ros.org/rostopic)
> This tool is for debugging and interacting with [*ROS Topics*](http://wiki.ros.org/Topics).

[*rosservice*](http://wiki.ros.org/rosservice)
> This tool is for debugging and interacting with [*ROS Services*](http://wiki.ros.org/Services).

[*rosparam*](http://wiki.ros.org/rosparam)
> This tool is for getting and setting [*ROS Parameters*](http://wiki.ros.org/Parameter Server).

[*rosmsg*](http://wiki.ros.org/rosmsg)
> This tool is for displaying information about [*ROS Message types*](http://wiki.ros.org/msg).

[*rossrv*](http://wiki.ros.org/rosmsg)
> This tool is for displaying information about [*ROS Service types*](http://wiki.ros.org/srv).

[*rosbag*](http://wiki.ros.org/rosbag)
> This tool is for recording and playing back messages from ROS topics.