# Introduction
In this project, we intend to add support for [ArduCopter](http://ardupilot.org/copter/) in the original NVidia Redtail project. This Wiki is complementary to [the original project's Wiki](https://github.com/NVIDIA-Jetson/redtail/wiki) and only covers the changes we made for ArduPilot support. For more information on Nvidia Redtail project and all the requirements please refer to [their Wiki](https://github.com/NVIDIA-Jetson/redtail/wiki).

## Simulation
It is usually a very good idea to develop and test everything in a simulator before deploying on a real robot. In our [[Simulation]] page, we have introduced all the required components for running the Redtail project on ArduCopter in [SITL+Gazebo](http://ardupilot.org/dev/docs/using-gazebo-simulator-with-sitl.html). We have also provided a Docker image which installs all the components automatically and prepares the workstation you need to run the code on a simulator.

## Hardware setup
Progress on deploying this package on a drone running ArduCopter on a Pixhawk 2.1 (cube) is covered in [this blog post](https://discuss.ardupilot.org/t/gsoc-2018-complex-autonomous-tasks-onboard-a-uav-using-a-monocular-camera/30021?u=voidminded)

You should be able to run this project on any drone uses ArduCopter and autopilot and is equipped with a front facing camera and optical flow sensor for navigation in GPS denied environments and also an NVIDIA Jetson module for running TrailNet DNN on it. If you have such a drone ready to fly, follow [these instructions](Hardware) to prepare your drone for this project and start flying.

## References
[NVIDIA-Jetson/redtail Wiki](https://github.com/NVIDIA-Jetson/redtail/wiki)