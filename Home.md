# Welcome to the image-recognition-detection wiki!

## Installing Dependencies !
`pip install -r requirements.txt`

## Install OpenCV3

### Update Packages

`sudo apt-get update`

`sudo apt-get upgrade`

### Install Dependencies

`sudo apt-get install build-essential checkinstall cmake pkg-config yasm`

`sudo apt-get install git gfortran`

`sudo apt-get install libjpeg8-dev libjasper-dev libpng12-dev`

`sudo apt-get install libtiff5-dev - for Ubuntu 16.04`

`sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libdc1394-22-dev`

`sudo apt-get install libxine2-dev libv4l-dev`

`sudo apt-get install libgstreamer0.10-dev libgstreamer-plugins-base0.10-dev`

`sudo apt-get install qt5-default libgtk2.0-dev libtbb-dev`

`sudo apt-get install libatlas-base-dev`

`sudo apt-get install libfaac-dev libmp3lame-dev libtheora-dev`

`sudo apt-get install libvorbis-dev libxvidcore-dev`

`sudo apt-get install libopencore-amrnb-dev libopencore-amrwb-dev`

`sudo apt-get install x264 v4l-utils`

### Install optional dependencies

`sudo apt-get install libprotobuf-dev protobuf-compiler`

`sudo apt-get install libgoogle-glog-dev libgflags-dev`

`sudo apt-get install libgphoto2-dev libeigen3-dev libhdf5-dev doxygen`

### Install Python Libraries

`sudo apt-get install python-dev python-pip python3-dev python3-pip`

`sudo -H pip2 install -U pip numpy`

`sudo -H pip3 install -U pip numpy`

## Download OpenCV and OpenCV_contrib

### 5.a) Download OpenCV from Github

`git clone https://github.com/opencv/opencv.git`

`cd opencv`

`git checkout 3.3.1 <- you can change to latest version`

`cd ..`

### 5.b) Download OpenCV_contrib from Github

`git clone https://github.com/opencv/opencv_contrib.git`

`cd opencv_contrib`

`git checkout 3.3.1 <- you can change to latest version`

`cd ..`

### 6.a) Make directory

`cd opencv`

`mkdir build`

`cd build`

### 6.b) Run cmake

`cmake -D CMAKE_BUILD_TYPE=RELEASE \`

  `-D CMAKE_INSTALL_PREFIX=/usr/local \`
  
  `-D INSTALL_C_EXAMPLES=ON \`
  
  `-D INSTALL_PYTHON_EXAMPLES=ON \`
  
  `-D WITH_TBB=ON \`
  
  `-D WITH_V4L=ON \`
  
  `-D WITH_QT=ON \`
  
  `-D WITH_OPENGL=ON \`
  
  `-D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules \`
  
  `-D BUILD_EXAMPLES=ON ..`

### 6.c) Compile & Install

find out number of CPU cores in your machine

`nproc`

substitute 4 by output of nproc

`make -j4`

`sudo make install`

`sudo sh -c 'echo "/usr/local/lib" >> /etc/ld.so.conf.d/opencv.conf'`

`sudo ldconfig`

andd you're done !

### REFERENCES

https://www.learnopencv.com/install-opencv3-on-ubuntu/