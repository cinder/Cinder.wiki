# Requirements

### CMake
Cinder for Linux requires CMake 3.1 or later. You can use the binary package or do a build from the source. Make sure ```cmake``` is in ```$PATH``` and accessible from the command line.

You can find the [downloads for CMake here](http://www.cmake.org/download).

If you need to build CMake, see [Building CMake](Building CMake).

### Compiler

You can use either Clang or GCC to build Cinder as well as Cinder based applications. Clang compiles faster and uses less memory than GCC. 

#### Clang 3.6.2 and later
You can download the binaries for [Clang from here](http://llvm.org/releases/download.html). For the NVIDIA Jetson TK1, download **Clang for armv7a Linux**.

#### GCC 4.9
_NOTE: Cinder has not been tested using GCC 5.x_

### Library Dependencies
```
sudo apt-get install \
	libxcursor-dev \
	libxrandr-dev \
	libxinerama-dev \
	libxi-dev \
	libgl1-mesa-dev \
	libgles2-mesa-dev \
	zlib1g-dev \
	libfontconfig1-dev \
	libsndfile1 \
	libsndfile1-dev \
	libpulse-dev \
	libasound2-dev \
	libcurl4-gnutls-dev \
	libgstreamer1.0-dev \
	libgstreamer-plugins-bad1.0-dev \
	libgstreamer-plugins-base1.0-dev \
	gstreamer1.0-libav \
	gstreamer1.0-alsa \
	gstreamer1.0-pulseaudio \
	gstreamer1.0-plugins-bad

wget https://sourceforge.net/projects/mpg123/files/mpg123/1.22.4/mpg123-1.22.4.tar.bz2/download
tar xvf mpg123-1.22.4.tar.bz2
cd mpg123-1.22.4
./configure --prefix=/opt/local
make
sudo make install
```

### Building Cinder

```
git clone --recursive -b cmake https://github.com/cinder/Cinder.git
cd Cinder/linux
./cibuild
```

### Test installation

```
cd ../samples/BasicApp/linux
./cibuild
./Debug/ogl/BasicApp
```