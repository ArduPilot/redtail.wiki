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


 