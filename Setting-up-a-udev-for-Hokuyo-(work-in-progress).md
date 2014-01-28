The reference pages:

http://robots.mobilerobots.com/wiki/Linux_udev_USB_Device_Permissions_Configuration

http://wiki.ros.org/hokuyo_node (step 6)

http://manpages.ubuntu.com/manpages/precise/man7/udev.7.html

1. Go to /etc/udev/rules.d
2. Create a new txt file called 40-_FILENAME_.rules 
3. copy and paste
ATTRS{idVendor}=="15d1",ATTRS{idProduct}=="0000",MODE="0666",GROUP="users"
4. save and reboot the entire computer (there is a way to this without rebooting the entire PC, but currently the information is not available)
5. Go to the Hokuyo Basic Setup (Work in Progress)
https://github.com/RoboJackets/iarrc-software/wiki/Hokuyo-Basic-Setup-%28Work-in-Progress%29
6. At step 4, continue the process at 1.4 (you can skip 1.2 to 1.3)