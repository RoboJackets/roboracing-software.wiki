### 1. ROS Installation

ROS comes in several flavors. We will be using ROS Groovy on Ubuntu 12.04. Follow all the installation instructions here (grab the "Desktop-Full Install"): 

[ROS Groovy Installation Instructions](http://wiki.ros.org/groovy/Installation/Ubuntu)

Please make sure you install ROS Groovy before the first meeting because the installation is quite large (>1GB).

### 2. Catkin Workspace

ROS uses `catkin` as it's build system. We will be setting up our workspace as follows:

    mkdir ~/catkin_ws
    mkdir ~/catkin_ws/src
    cd ~/catkin_ws/src
    git clone git@github.com:RoboJackets/iarrc-software.git iarrc

Now that we've setup our catkin workspace and cloned the IARRC repository, we will setup our environment to know about the catkin workspace.

    echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
    source ~/.bashrc

Appending that line to your `.bashrc` ensures that every new `bash` session you open knows about the catkin workspace. Note: Once that line is in your `.bashrc` every new `bash` session will be setup to use ROS.

To build, do the following:

    cd ~/catkin_ws
    catkin_make

Note that `catkin` is a wrapper around `CMake`.