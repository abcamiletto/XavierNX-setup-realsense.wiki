

# Realsense D4XX - Xavier NX (+rtabmap) Guide Setup

A guide to make the transition to the newest Nvidia boards as smooth as possible, as soon as possibile.
This one is tested with a D435i, but there should be no difference with other D400x cameras.

Assuming we're starting out with a brand new NVIDIA Xavier NX our steps to complete the setup will be:

0. **Install Ubuntu** 18.04 on the SD card
1. Setup the board to be able to **boot from the SSD** instead of the SD card
2. **Update Jetpack** SDK to 4.4 (from 4.3) (you can learn more about Jetpack SDK [here](https://developer.nvidia.com/embedded/jetpack))
3. **Install Realsense SDK** (more on [here](https://github.com/IntelRealSense/librealsense))
4. **Install ROS** and setup a new ROS Workspace
5. Install and **build OpenCV**
6. **Install RtabMap**  
7. Install **Realsense-Ros** Wrapper
8.  Try it out

## Install Ubuntu18.04 LTS on the SD card
The NVIDIA Xavier NX is only able (in theory) to boot from the SD card so, in order to do the initial full setup, we have to start from there.
The process is really simple and can be found on the official website [here](https://developer.nvidia.com/embedded/learn/get-started-jetson-xavier-nx-devkit#intro).

## Boot from NVME drive
That's not a required step, but a highly recommended one. SD card speed drop a lot when reaching its full capacity, and we had bad experiences with it. If an SSD is not avaible, be sure to *at least* use a 32GB SD card. Anything below will not work on this guide.

Just follow the step explained in the following [link](https://www.seeedstudio.com/blog/2020/06/22/boot-jetson-xavier-from-m-2-ssd/)

## Update JetPack SDK and others
With the First Boot, Jetpack 4.3 should already be installed. Jetpack versions go along with L4T releases, which are driver packages for the board. You can check your L4T version with:

    dpkg-query --show nvidia-l4t-core

If your version is 32.4.2 or above, you're already running jetpack 4.4.  [Here](https://developer.nvidia.com/embedded/jetpack-archive) you can see which is the newest release and what you have installed. Be sure to be up to date.
At the time of the writing, that's note the case. 

In the following part we'll update a lot of packages so it's a wise idea to keep on following this guide even if you already have the latest JetPack version.
To upgrade L4T just:

    sudo apt update
    sudo apt upgrade

Then reboot and 

    sudo apt install nvidia-jetpack

Now we should have the Jetpack SDK up to date.

## Realsense SDK
Desktop guide, **not** for XavierNX: [here](https://github.com/IntelRealSense/librealsense/blob/master/doc/installation.md)

**Intel® RealSense™ SDK 2.0** is a cross-platform library for Intel® RealSense™ depth cameras.
Since the precompiled package is not avaible on ARM devices, we have to build it from source. At the time of the writing the famous page [JetsonHack](https://github.com/jetsonhacks) has not yet update its very cool repositories, so we have to do it by ourselves. Always look if something new has been published, both for this and ROS installation, it will make things really simpler.

UPDATE: Even if it's a "old" repository, it still works with the latest realsense D435i firmware.

To install the RealsenseSDK from the JetsonHack [repo](https://github.com/jetsonhacks/installRealSenseSDK):

    git clone https://github.com/jetsonhacks/installRealSenseSDK.git
	cd installRealSenseSDK
	./installLibrealsense.sh

You can check if something is working by starting the realsense viewer with:

    realsense-viewer

From there you can upgrade the firmware. (it should ask you about it right away)

If for any reason you get a problem, build the code from source (you can find it [here](https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md)).
In our first try we had problems with single packages, but installing also also the "optional" developer packages we managed to get it working.

## Install ROS
Desktop guide, **not** for XavierNX: [here](http://wiki.ros.org/melodic/Installation/Ubuntu)


Set the Jetson Xavier NX to accept software from _packages.ros.org:

    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
    sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654

Update the Debian packages index:
```
sudo apt update
```
Install the ROS Desktop package, including support for `rqt`, `rviz`and other useful robotics packages:
```
sudo apt install ros-melodic-desktop
```

UPDATE: on the latest Melodic release rosdep is no longer automatically installed, so we have to install it by ourselves

    sudo apt install python-rosdep

Initialize rosdep. rosdep allows you to easily install system dependencies for source code you want to compile and is required to run some core components in ROS:

```
sudo rosdep init
rosdep update
```

It is recommended to load the ROS environment variables automatically when you execute a new shell session. Update your  `.bashrc` script:

```
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc 
source ~/.bashrc
```

Now the Jetson Xavier NX is ready to execute ROS packages.

### Creating a Workspace
To start running your own ROS packages or install other packages from source you must **create and configure a workspace**.
Install the following dependencies:

```
sudo apt-get install cmake python-catkin-pkg python-empy python-nose python-setuptools libgtest-dev python-rosinstall python-rosinstall-generator python-wstool build-essential git
```

Create the root and source folders:

```
mkdir -p ~/slam_ws/src 
cd ~/slam_ws/
```

Configure the slam workspace by issuing a first “empty” build command:

```
catkin_make
```

Finally, update your  `.bashrc` script with the information about the new workspace:

```
echo "source ~/slam_ws/devel/setup.bash" >> ~/.bashrc 
source ~/.bashrc
```

Your workspace is now ready to compile your ROS packages from source directly onto the Jetson Xavier NX.

## Install OpenCV

The idea is that we want to install a CUDA accelerated OpenCV version, in order to maximize what we can get from the board. To do so, we can't use any precompiled version, at least at the day of the writing.
We will download a script that handles most of the part by itself, written for the Jetson Nano but still working on our board. It may take up to one hour to build it fully.

	wget https://raw.githubusercontent.com/mdegans/nano_build_opencv/master/build_opencv.sh
	chmod +x build_opencv.sh
	sudo ./build_opencv.sh

By default it installs it in /urs/local.

## Install RtabMap
If you only need to use a *single camera*, it's as easy as it seems, just type

	sudo apt install ros-melodic-rtabmap-ros

Remeber to tell rtabmap to use Rviz instead of rtabmap viewer (at this day it's not working) by modifing rtabmap.launch. More detailed guide on this coming soon.

### Multiple Cameras Setup
To use multiple cameras we need to build it from source. And it's a pain in the ass.
To get some dependencies just:

```
sudo apt install ros-melodic-rtabmap ros-melodic-rtabmap-ros
sudo apt remove ros-melodic-rtabmap ros-melodic-rtabmap-ros
```

Install non-opencv dependent ros packages:

    `sudo apt-get install ros-melodic-ros-base ros-melodic-image-transport ros-melodic-tf ros-melodic-tf-conversions ros-melodic-eigen-conversions ros-melodic-laser-geometry ros-melodic-pcl-conversions ros-melodic-pcl-ros ros-melodic-move-base-msgs ros-melodic-rviz ros-melodic-octomap-ros ros-melodic-move-base libhdf5-openmpi-dev libsuitesparse-dev`
    

To avoid [libGL undefined errors](https://devtalk.nvidia.com/default/topic/1007290/jetson-tx2/building-opencv-with-opengl-support-/post/5141945/#5141945):

     ```
     cd /usr/lib/aarch64-linux-gnu/
     sudo ln -sf libGL.so.1.0.0 libGL.so
     ```
     
To avoid [libvtkproj4 errors](https://github.com/PointCloudLibrary/pcl/issues/1594#issuecomment-283873617):

    ```
    sudo ln -s /usr/lib/aarch64-linux-gnu/libvtkCommonCore-6.2.so /usr/lib/libvtkproj4.so
    sudo ln -s /usr/lib/aarch64-linux-gnu/libvtkCommonCore-6.2.so /usr/lib/aarch64-linux-gnu/libvtkproj4-6.2.so.6.2.0
    ```

Install RTAB-Map standalone libraries. Add `-DCMAKE_INSTALL_PREFIX=~/catkin_ws/devel` to `cmake` command below if you want to install in your Catkin's devel folder without `sudo`. **Do not clone in your Catkin workspace**.
 
    ```bash
    cd ~
    git clone https://github.com/introlab/rtabmap.git rtabmap
    cd rtabmap/build
    cmake .. -DWITH_QT=OFF
    make
    sudo make install
    ```
Clone [vision_opencv](https://github.com/ros-perception/vision_opencv), [image_transport_plugins](https://github.com/ros-perception/image_transport_plugins) and `rtabmap_ros` packages in your catkin_ws:

   ```bash
    sudo apt remove ros-melodic-cv-bridge
    cd ~/slam_ws
    git clone https://github.com/BrutusTT/vision_opencv.git src/vision_opencv
    git clone https://github.com/ros-perception/image_transport_plugins.git src/image_transport_plugins
    git clone https://github.com/introlab/rtabmap_ros.git src/rtabmap_ros
    catkin_make -j6 -DRTABMAP_SYNC_MULTI_RGBD=ON -DRTABMAP_SYNC_USER_DATA=ON
   ```
   
 It might make sense to remove cv-bridge before starting the installation, or maybe it's not even to be removed. If something goes wrong that's what you have to try. Might as well try to install the realsense-ros wrapper before rtabamap, since it will probably try to reinstall cv-bridge, but maybe it won't be a problem. You better try.

## Install the Realsense-Ros Wrapper

These are packages for using Intel RealSense cameras (D400 series SR300 camera and T265 Tracking Module) with ROS. We are going to install the realsense2_camera package

	sudo apt-get install ros-melodic-realsense2-camera`

This will install both realsense2_camera and its dependents, including librealsense2 library.

## Try to see if it works

Depending on what camera you are using you can find the instructions here http://wiki.ros.org/rtabmap_ros/Tutorials/HandHeldMapping

If you'd like to try the usual setup with two different D435i, we'll clone this repo that contains what you'll need:

`
cd ~/slam_ws/src
mkdir mastermind
git clone https://github.com/abcamiletto/XavierNX-setup-realsense.git .
cd ..
catkin_make
`

So you'll have all the main launch file needed!

## Useful links to check

* [When odometry is lost (IMU ideas shared) ](https://answers.ros.org/question/213834/automatic-multi-session-mapping-for-rtabmap/)
* [When odometry is lost (classic approach)](https://github.com/introlab/rtabmap/wiki/Kinect-mapping#lostodometry)
* [Launch file example with 2 kinect](http://official-rtab-map-forum.67519.x6.nabble.com/two-kinect2-one-map-td5036.html)
* [Tutorial on parameters tuning](http://wiki.ros.org/rtabmap_ros/Tutorials/Advanced%20Parameter%20Tuning)
* [Rviz problems and "Not enough inliners" error](https://answers.ros.org/question/267741/problem-with-stereo-outdoor-mapping-using-rtabmap_ros/)
* [Parameters for multi-camera setup](http://official-rtab-map-forum.67519.x6.nabble.com/Mapping-with-multiple-stereocameras-localization-with-multiple-monochrome-monocular-cameras-td6647.html)ù
* [Useful papers](https://www.ieee-ras.org/publications/ram/tutorials)

Navigation related:

* [Navigation and obstacle detection with navigation stack](http://official-rtab-map-forum.67519.x6.nabble.com/Autonomous-Navigation-td801.html)

In order to do the navigation/exploration we're gonna use frontier_exploration to explore and move_base to create/follow a path a meanwhile do obstacle detection.