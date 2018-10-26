## 想定される環境

|||
|:--:|:--:|
|OS|Ubuntu 16.04.5|
|kernel| linux-kernel 4.15|
|コンパイラ|gcc 5.4|
|nvidia-driver|nvidia-driver 396|
|CUDA|CUDA9.2|
|OpenCV|OpenCV3.4.2 + OpenCV_contrib|
|CMake| CMake-3.12.3|

## 依存パッケージのインストール

注：OpenCVはインストール済みと仮定

### Eigenのインストール
```
$ sudo apt-get install libeigen3-dev
```

### Boostのインストール
```
$ sudo apt-get install libboost*-dev
```

### FLANN（高速最近傍点探索ライブラリ）のインストール
```
$ sudo apt-get install libflann-dev
```

### VTKのインストール
```
$ sudo apt-get install libvtk5-dev python-vtk
```

### その他パッケージ
```
$ sudo apt install git build-essential linux-libc-dev cmake cmake-gui sudo apt-get install cmake-curses-gui libusb-1.0-0-dev libusb-dev libudev-dev mpi-default-dev openmpi-bin openmpi-common libflann1.8 libflann-dev libeigen3-dev libboost-all-dev libqhull* libgtest-dev freeglut3-dev pkg-config libxmu-dev libxi-dev mono-complete qt-sdk openjdk-8-jdk openjdk-8-jre libproj-dev libglfw3-dev
```

## PCLのインストール

### 1, pclをcloneしてくる

```
$ git clone https://github.com/PointCloudLibrary/pcl.git
$ cd pcl
$ mkdir build
$ cd build
```

### 2, CUDAの設定をONにする

```
$ ccmake ..
```

ccmakeの画面にてWITH_CUDAをONにし，configure

### 3, make

```
$ make -jn
$ sudo make install
```

## 参考

http://www.pointclouds.org/documentation/tutorials/compiling_pcl_posix.php

