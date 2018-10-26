### Eigenのインストール
```
$ sudo apt-get install libeigen3-dev
```

### Boostのインストール
```
$ sudo apt-get install libboost*-dev
```

### FLANNのインストール
```
$ sudo apt-get install libflann-dev
```

### VTKのインストール
```
$ sudo apt-get install libvtk5-dev python-vtk
```

### FLANN（高速最近傍点探索ライブラリ）のインストール

参考
https://myenigma.hatenablog.com/entry/2016/04/19/214813

```
$ wget http://www.cs.ubc.ca/research/flann/uploads/FLANN/flann-1.8.4-src.zip
$ unzip flann-1.8.4-src.zip
$ cd flann-1.8.4-src
$ mkdir build
$ cd build
$ cmake ..
$ make
```

### その他パッケージ
```
$ sudo apt install git build-essential linux-libc-dev cmake cmake-gui libusb-1.0-0-dev libusb-dev libudev-dev mpi-default-dev openmpi-bin openmpi-common libflann1.8 libflann-dev libeigen3-dev libboost-all-dev libqhull* libgtest-dev freeglut3-dev pkg-config libxmu-dev libxi-dev mono-complete qt-sdk openjdk-8-jdk openjdk-8-jre libproj-dev libglfw3-dev
```

