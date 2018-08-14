## Introduction
You can use any drone of your choice equipped with following components and running ArduCopter to use these instructions to run NVIDIA Redtail project on it. 
* [Any of NVIDIA Jetson TX1/TX2 as companion computer](http://ardupilot.org/dev/docs/companion-computers.html)
* [An optical flow sensor for navigation in GPS denied environments](http://ardupilot.org/copter/docs/common-optical-flow-sensors-landingpage.html)
* [A rangefinder sensor required by optical flow sensor](http://ardupilot.org/copter/docs/common-rangefinder-landingpage.html)
* A front facing camera connected to the companion computer

Although the choice of hardware is out of scope of this wiki, you can find information on our choice of hardware and design for this project [here](https://discuss.ardupilot.org/t/gsoc-2018-complex-autonomous-tasks-onboard-a-uav-using-a-monocular-camera/30021).

## Installing this project on companion computer
We assume you have your companion computer prepared and [Apsync](http://ardupilot.org/dev/docs/apsync-intro.html) is installed on your [TX1](http://ardupilot.org/dev/docs/companion-computer-nvidia-tx1.html)/[TX2](http://ardupilot.org/dev/docs/companion-computer-nvidia-tx2.html). In this case your companion computer creates a WiFi access point with both SSID and password set as `ardupilot`. We suggest adding a small WiFi antenna to your Jetson board if you are using Auvidea J120 breakout board for this module, we have used a [ Taoglas Limited FXP522.A.07.A.001 dual channel 3dBi](https://www.digikey.ca/product-detail/en/taoglas-limited/FXP522.A.07.A.001/931-1370-ND/5120270) antenna which is very small and can lay flat on one part of your drone's surface and also is powerful enough to be able to connect to Jetson module using WiFi from several meters away.

Connect to this WiFi access point using a computer you can SSH to Jetson module from. Apsync creates an `apysync` username for Jetson and sets it as it's default login, asking you to set the password for this account during installation. It also sets the default IP address of the module to `10.0.1.128` static address. You can either use the IP address to SSH to the module or add `apsync 10.0.1.128` to your known hosts in `/etc/hosts` and use the hostname for SSH:
```bash
$ ssh apysync@10.0.1.128
```
To speed up this login process and avoid entering the password on each login, we suggest using `ssh-copy-id` or you can define the following alias:
```bash
$ echo 'alias sshap="sshpass -p '<your-password>' ssh apsync@10.0.1.128"' >> ~/.bashrc
$ source ~/.bashrc
```
and in the future you can SSH with:
```bash
$ sshap
```

There is a [shell script](https://github.com/Voidminded/redtail/blob/master/ros/scripts/jetson_ros_install.sh) prepared which downloads and installs all the dependencies as well as building the code for this project, make sure Jetson module has internet access through LAN cable connected to J120:
```bash
$ wget https://raw.githubusercontent.com/Voidminded/redtail/master/ros/scripts/jetson_ros_install.sh
$ ./jetson_ros_install.sh
```
This script needs a small interaction such as accepting the licences and entering super user's password for installing dependencies such as ROS from aptitude. This script installs all the dependencies, clones a copy of this project, creates a Catkin workspace in `~/ws` using Python Catkin tools and build all the required codes.

In order to communicate to mavlink through mavros, make sure you have opened a UDP port in your mavlink-router. Edit `~/start_mavlink-router/mavlink-router.conf` and add the followings at the end:
```
[UdpEndpoint to_ros]
Mode = Normal
Address = 127.0.0.1
Port = 14855
```

When this script finishes, you are ready to test and fly.

## Testing the components for the first time after installation
Now that you have installed everything it's time to test the components and make sure everything works. 

### Camera and DNN
There is a ROS launch file that launches a USB camera connected to J120's USB using gscam, runs TrailNet CNN node, and uses Redtail debug node to provide debug information. Try:
```bash
$ roslaunch redtail_debug ap_gscam_robot.launch
```
When you are running the CNN for the first time, it takes a while to for the model to be compiled and loaded. The compiled model will be cached so it's just first-time delay only.
Runnign this, the camera should start streaming the image on `/camera/image_raw` ROS topic, caffe_ros node will subscribe to this topic and use the images to select a turning angle for drone using TrailNet.

You can run rviz on the host computer to see the image and model's output and make sure everything is running correctly. Whenever you want the host computer to connect to ROS components on Jetson, you have to export the `ROS_IP` and `ROS_MASTER_URI` on the working terminal (or add it to your bashrc, if you prefer, although not recommended), assuiming the host computer's IP address is `10.0.1.20` (the first IP address assigned by WiFi access point)
```bash
$ export ROS_MASTER_URI=http://10.0.1.128:11311
$ export ROS_IP=10.0.1.20
```
Now you can run rviz on the host computer and check the image and CNN model's output using [this file](https://github.com/Voidminded/redtail/blob/master/ros/packages/redtail_debug/rviz/ap.rviz):
```bash
$ rviz -d <path-to-redtail-repo-on-host-pc>/ros/packages/redtail_debug/rviz/ap.rviz
```
Point the drone toward trails and you should see something like:

![rviz output](https://github.com/NVIDIA-Jetson/redtail/wiki/images/TrailNet_RViz.png)

NOTE: if your host IP is anything other than `10.0.1.20` (in case you have more than one device connected to WiFi access point), please use the correct IP address and launch the launchfile with correct `host_ip` argument if you want gscam to stream the video directly to your host computer:
```bash
$ roslaunch redtail_debug ap_gscam_robot.launch host_ip:=<your-host-ip>
```

### Mavros and joystick 
Connect your wireless joystick's doungle to the second USB port on J120, and make sure you can see it in `/dev/input/js*`, then use the following launch file to launch the joy node and mavros node:
```bash
$ roslaunch px4_controller ap_robot_mavros.launch
``` 
If your joystick's address is different, or you have opened another port than `14655` in mavlink-router for mavros, please edit the launch file or pass them as argument to your launch file:
```bash
$ roslaunch px4_controller ap_robot_mavros.launch joy_dev=/dev/input/<your-joy-address> fcu_url="udp://:<your-mavros-port-in-mavlink-router>@
``` 
After launching this file mavros should connect to mavlink and show the FCU information in the terminal. To test your joystick, in another terminal:
```
$ rostopic echo /joy
```
You should see all the messages from your joystick, find buttons 0 and 1 on your joystick which you need to trigger and stop autonomous navigation with, also axis 0 for altitude change, 1 for manual yaw correction, and 3 for manual forward/backward movement. 