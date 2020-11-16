

# Desktop Guide
This guide will let you run rtabmap with opencv CUDA enabled. It's tested on a Ryzen 5 2600 with GTX 1650.
We'll start from a fresh installation of Ubuntu 18.04.5 LTS allowing third party software download and updating packages after the first boot (Ubuntu should suggest you to do that).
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
nproc
make -j8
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
