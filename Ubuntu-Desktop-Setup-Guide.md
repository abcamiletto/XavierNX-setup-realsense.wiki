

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

## Build Opencv with CUDA 10.2
Just follow [this guide](https://gist.github.com/raulqf/f42c718a658cddc16f9df07ecc627be7)

## Install Realsense SDK

Just follow [this guide](https://github.com/IntelRealSense/librealsense/blob/master/doc/installation.md)

## Install ROS


Just follow [this guide](http://wiki.ros.org/melodic/Installation/Ubuntu)


