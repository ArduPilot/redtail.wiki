```diff
-[Note]
```
_This page is a modified version of [Testing in Simulator · NVIDIA-Jetson/redtail Wiki](https://github.com/NVIDIA-Jetson/redtail/wiki/testing-in-simulator) that covers preparing the system to run [ArduCopter](http://ardupilot.org/copter/) on [Gazebo Simulator with SITL](http://ardupilot.org/dev/docs/using-gazebo-simulator-with-sitl.html)._
```diff
+[Note]
```
_We are planning to upgrade the Gazebo from version 8 to 9, so that we can use trail maps directly from Gazebo_

# Introduction
Testing the code in the simulator is generally a good idea that helps to avoid expensive hardware failures. In this page we will introduce how to use the provided Docker image to have [Gazebo](http://gazebosim.org/) simulation platform that enables [SITL Simulator (Software in the Loop)](http://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html) testing of the project's code on ArduCopter. 

It is recommended to use the provided Docker image that installs all the requirements on a separate isolated virtual machine, however, if you prefer installing the components on your computer we will list the required components.

* [Using Docker](#ardupilot-docker)
* [Required Components][#requred-components-list)

## Ardupilot Docker
[Docker](https://www.docker.com) is the preferred way to set up a simulation environment as it allows the user to completely isolate all software changes from the host system, as well as have multiple simulation environments on the same machine. 
The current configuration assumes all components are installed on a x86 host platform running Ubuntu 16.04. It is also possible to install some components on Jetson while others (like Gazebo etc) - on the host machine. The  system should be equipped with GPU and Cuda toolkit installed on it so that you can run Redtial DNN models. 