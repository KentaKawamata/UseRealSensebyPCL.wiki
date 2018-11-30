# librealsense2インストール方法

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


## VTK+-3.0のインストール

```
$ sudo apt-get install libgtk-3-dev
```

## librealsense2をクローン

下記リポジトリをクローン  
https://github.com/IntelRealSense/librealsense

```
$ git clone <repository>
$ cd ./librealsense
$ mkdir build
$ cd build
```

## makeする

```
$ cmake -D BUILD_CV_EXAMPLES=ON -D BUILD_EXAMPLES=ON -D BUILD_PCL_EXAMPLES=ON ..
```

#### GPGPU環境の場合

```
$ cmake -D BUILD_CV_EXAMPLES=ON -D BUILD_EXAMPLES=ON -D BUILD_PCL_EXAMPLES=ON -D BUILD_WITH_CUDA=ON ..
```

```
$ make -jn
$ sudo make install
```