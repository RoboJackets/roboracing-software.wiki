1 You must have finished the IARRC setup installation 

https://github.com/RoboJackets/iarrc-software/wiki/IARRC-Setup

2 The main reference is http://wiki.ros.org/hokuyo_node/Tutorials/UsingTheHokuyoNode 
However several things are different.

3 First instead of 1.1, install laser_drivers $ sudo apt-get install ros-groovy-laser-drivers

4 continue following steps 1.2 to 1.6

5 In 1.7, as stated open a new terminal but type $ rosrun rviz rviz -d `rospack find hokuyo_node`/hokuyo_test.vriz

*note if there is a segmentation fault try again.

6 In the rviz gui, go to the bottom left corner and click “add”.

7 Select “LaserScan” and add.

8 In the left panel, under LaserScan, on topic type “/scan”

9 under Global Options, fixed frame type “/laser”
