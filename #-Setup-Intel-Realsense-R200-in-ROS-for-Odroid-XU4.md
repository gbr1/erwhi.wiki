# Setup Intel Realsense R200 in ROS for Odroid XU4
It's quick difficult but easily follow this steps:<br />

1. Update:<br />
`sudo apt-get update && sudo apt-get upgrade`<br />

2. Install libusb-1.0:<br />
`sudo apt-get install libusb-1.0-0-dev`<br />

3. Install glfw3:<br />
`sudo apt-get install libglfw3-dev`<br />

4. Go in your home folder (odroid$), clone repo and make everything:<br />
`git clone https://github.com/Maghoumi/librealsense.git`<br />
`make && sudo make install`<br />

5. Video4Linux backend (disconnect all cameras):<br />
`sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/`<br />
`sudo udevadm control --reload-rules && udevadm trigger`<br />
`sudo modprobe uvcvideo`<br />

6. Install R200 (ROS):<br />
`cd ~/catkin_ws/src`<br />
`git clone https://github.com/ZahraBoroujeni/realsense.git`<br />
`cd ..`<br />
`catkin_make`<br />

7. Test:<br />
`roslaunch realsense_camera realsense_r200_only_color_image.launch`<br />
open a new terminal tab and type:<br />
`rosrun image_view image_view image:=/camera/color/image_raw`
<br />
<br />
**NOTE**<br />
Connect R200 directly to Odroid or with a usb longer cable.  DO NOT USE POWERED HUBS OR HUBS.





