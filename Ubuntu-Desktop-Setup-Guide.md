


# Desktop Guide
This guide will let you run rtabmap with opencv CUDA enabled. It's tested on a Ryzen 5 2600 with GTX 1650.
We'll start from a fresh installation of Ubuntu 18.04.5 LTS allowing third party software download and updating packages after the first boot (Ubuntu should suggest you to do that).

That's what we're gonna do:

 1. Install **CUDA**, CudNN, and NVIDIA related stuff
 2. Install **ROS**
 3. Build **OpenCV** with CUDA enabled
 4. Install **Realsense SDK**
 5. Build **Rtabmap**
 6. Install **Realsense-ROS wrapper**

## Install CUDA 10.2


We start removing any trace of NVIDIA software by:
```
sudo rm /etc/apt/sources.list.d/cuda*  
sudo apt remove --autoremove nvidia-cuda-toolkit  
sudo apt remove --autoremove nvidia-*
```
Setup the correct CUDA PPA on your system
```
sudo apt update  
sudo add-apt-repository ppa:graphics-drivers
sudo apt-key adv --fetch-keys  http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/7fa2af80.pub
sudo bash -c 'echo "deb http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64 /" > /etc/apt/sources.list.d/cuda.list'
sudo bash -c 'echo "deb http://developer.download.nvidia.com/compute/machine-learning/repos/ubuntu1804/x86_64 /" > /etc/apt/sources.list.d/cuda_learn.list'
```

Install CUDA 10.2 packages
```
sudo apt update  
sudo apt install cuda-10-2
```
Specify PATH to CUDA in ‘**.profile**’ file. Open the file by running:
```
sudo vi ~/.profile
```
And add the following lines at the end of the file:
```
# set PATH for cuda 10.2 installation  
if [ -d "/usr/local/cuda-10.2/bin/" ]; then  
    export PATH=/usr/local/cuda-10.2/bin${PATH:+:${PATH}}  
    export LD_LIBRARY_PATH=/usr/local/cuda-10.2/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}  
fi
```
#### Verify installation
Now restart the system and check the versions.
```
nvcc --version
```



## Install NVIDIA Drivers
Go to *Software and Updates* -> *Additional Drivers* and choose the **nvidia-driver-450**


## Install cudNN 7.6.5
Be aware, those are NVIDIA specific packages for Deep Learning. Right now, we're not using them, but still i decided to build OpenCV with them, just to be future proof.

Go to [this link](https://developer.nvidia.com/rdp/cudnn-archive), create an account and download *both* the Runtime and Developer package for CudNN7.6.5 for CUDA 10.2.

Then, in the Download folder just:
```
sudo dpkg -i libcudnn7_7.6.5.32-1+cuda10.2_amd64.deb
sudo dpkg -i libcudnn7-dev_7.6.5.32-1+cuda10.2_amd64.deb
```
#### Verify installation

The file you need to look at is in `/usr/include/cudnn.h`.

```
cat /usr/include/x86_64-linux-gnu/cudnn_v*.h | grep CUDNN_MAJOR -A 2                                                     
```


## Install ROS
Just follow [this guide](http://wiki.ros.org/melodic/Installation/Ubuntu)

### Create a Workspace
To start running your own ROS packages or install other packages from source you must **create and configure a workspace**. Install the following dependencies:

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

Finally, update your `.bashrc` script with the information about the new workspace:

```
echo "source ~/slam_ws/devel/setup.bash" >> ~/.bashrc 
source ~/.bashrc
```

Your workspace is now ready to compile your ROS packages
## Build Opencv with CUDA 10.2
Update and upgrade the system:
```
sudo apt update
sudo apt upgrade
```
Then, install required libraries:

-   Generic tools:
    
    ```
	sudo apt install build-essential cmake pkg-config unzip yasm git checkinstall
    ```
    
-   Image I/O libs
    
    ```
    sudo apt install libjpeg-dev libpng-dev libtiff-dev
    ```
    
-   Video/Audio Libs - FFMPEG, GSTREAMER, x264 and so on.
    
    ```
    sudo apt install libavcodec-dev libavformat-dev libswscale-dev libavresample-dev
    sudo apt install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev
    sudo apt install libxvidcore-dev x264 libx264-dev libfaac-dev libmp3lame-dev libtheora-dev 
    sudo apt install libfaac-dev libmp3lame-dev libvorbis-dev
    ```
    
-   OpenCore - Adaptive Multi Rate Narrow Band (AMRNB) and Wide Band (AMRWB) speech codec
    
    ```
    sudo apt install libopencore-amrnb-dev libopencore-amrwb-dev
    ```
    
-   Cameras programming interface libs
    
    ```
    sudo apt-get install libdc1394-22 libdc1394-22-dev libxine2-dev libv4l-dev v4l-utils
    cd /usr/include/linux
    sudo ln -s -f ../libv4l1-videodev.h videodev.h
    cd ~
    ```
    
-   GTK lib for the graphical user functionalites coming from OpenCV highghui module
    
    ```
    sudo apt-get install libgtk-3-dev    
    ```
    
-   Python libraries for python3:
    
    ```
    sudo apt-get install python3-dev python3-pip
    sudo -H pip3 install -U pip numpy
    sudo apt install python3-testresources    
    ```
    
-   Parallelism library C++ for CPU
    
    ```
    sudo apt-get install libtbb-dev    
    ```
    
-   Optimization libraries for OpenCV
    
    ```
    sudo apt-get install libatlas-base-dev gfortran    
    ```
    
-   Optional libraries:
    
    ```
    sudo apt-get install libprotobuf-dev protobuf-compiler
    sudo apt-get install libgoogle-glog-dev libgflags-dev
    sudo apt-get install libgphoto2-dev libeigen3-dev libhdf5-dev doxygen    
    ```

We will now proceed with the installation (see the Qt flag that is disabled to do not have conflicts with Qt5.0).

```
cd ~
wget -O opencv.zip https://github.com/opencv/opencv/archive/4.2.0.zip
wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/4.2.0.zip
unzip opencv.zip
unzip opencv_contrib.zip


cd opencv-4.2.0
mkdir build
cd build

cmake -D CMAKE_BUILD_TYPE=RELEASE \
-D BUILD_opencv_python2=ON \
-D BUILD_opencv_python3=ON \
-D CMAKE_C_COMPILER=/usr/bin/gcc-7 \
-D CMAKE_INSTALL_PREFIX=/usr/local \
-D INSTALL_PYTHON_EXAMPLES=ON \
-D INSTALL_C_EXAMPLES=OFF \
-D BUILD_opencv_cudacodec=OFF \
-D ENABLE_FAST_MATH=1 \
-D CUDA_FAST_MATH=1 \
-D OPENCV_GENERATE_PKGCONFIG=ON \
-D OPENCV_PC_FILE_NAME=opencv.pc \
-D OPENCV_ENABLE_NONFREE=ON \
-D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib-4.2.0/modules \
-D OPENCV_DNN_CUDA=ON \
-D CUDA_ARCH_BIN=7.5 \
-D WITH_QT=OFF \
-D WITH_CUBLAS=ON \
-D WITH_CUDA=ON \
-D WITH_CUDNN=ON \
-D WITH_GSTREAMER=ON \
-D WITH_LIBV4L=ON \
-D WITH_OPENGL=ON \
-D BUILD_EXAMPLES=OFF ..

```
Be aware that the above code is optimized for 1650 and may not work for every other NVIDIA Graphics card.

If it is fine proceed with the compilation (Use nproc to know the number of cpu cores):

```
make -j12
sudo make install
```

Include the libs in your environment

```
sudo /bin/bash -c 'echo "/usr/local/lib" >> /etc/ld.so.conf.d/opencv.conf'
sudo ldconfig
```


For debugging you may want to look at the original [source](https://gist.github.com/raulqf/f42c718a658cddc16f9df07ecc627be7), be aware that different things changed in this version.

## Install Realsense SDK
Just follow [this guide](https://github.com/IntelRealSense/librealsense/blob/master/doc/installation.md)

## Build Rtabmap
### Multiple Cameras Setup

To use multiple cameras we need to build it from source. And it's a pain in the ass. To get some dependencies just:

```
sudo apt install ros-melodic-rtabmap ros-melodic-rtabmap-ros
sudo apt remove ros-melodic-rtabmap ros-melodic-rtabmap-ros
```

Install non-opencv dependent ros packages:

```
sudo apt-get install ros-melodic-ros-base ros-melodic-image-transport ros-melodic-tf ros-melodic-tf-conversions ros-melodic-eigen-conversions ros-melodic-laser-geometry ros-melodic-pcl-conversions ros-melodic-pcl-ros ros-melodic-move-base-msgs ros-melodic-rviz ros-melodic-octomap-ros ros-melodic-move-base libhdf5-openmpi-dev libsuitesparse-dev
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



Install [vision_opencv](https://github.com/ros-perception/vision_opencv) (contains cv_bridge), [image_transport_plugins](https://github.com/ros-perception/image_transport_plugins) and clone`rtabmap_ros` package in your catkin_ws:
```
sudo apt remove ros-melodic-cv-bridge
cd ~/slam_ws
git clone https://github.com/BrutusTT/vision_opencv.git src/vision_opencv
git clone https://github.com/ros-perception/image_transport_plugins.git src/image_transport_plugins
git clone https://github.com/introlab/rtabmap_ros.git src/rtabmap_ros
catkin_make -j10 -DRTABMAP_SYNC_MULTI_RGBD=ON -DRTABMAP_SYNC_USER_DATA=ON
 ```
Why have we done that?
Couldn't we just sudo apt install them?
No.

If we install the packages using the binaries we would end up using the ROS version of python, in which we don't have OpenCV with CUDA enabled. Instead, we wanna use a Python version we already installed where we compiled OpenCV with CUDA (we did it both for 2.7 and 3.6).
To do that, we need to build it from source and let him pick the default Python version linked in the environment variable
## Install the Realsense-Ros Wrapper

These are packages for using Intel RealSense cameras (D400 series SR300 camera and T265 Tracking Module) with ROS. We are going to install the realsense2_camera package

```
sudo apt-get install ros-melodic-realsense2-camera
```

This will install both realsense2_camera and its dependents, including librealsense2 library.

## Install other dependencies used in this repo

```
sudo apt-get install ros-melodic-imu-filter-madgwick ros-melodic-octomap-rviz-plugins ros-melodic-pointcloud-to-laserscan ros-melodic-joy ros-melodic-dwa-local-planner
```