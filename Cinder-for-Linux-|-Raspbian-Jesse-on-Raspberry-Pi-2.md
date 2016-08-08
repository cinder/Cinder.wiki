# Requirements

### Raspberry Pi 2 Only
Cinder has not been tested on the original Raspberry Pi. Proceed at your own risk. :)

### CMake
Cinder for Linux on the Raspberry Pi 2 requires CMake 3.0 or later. You can use the binary package or do a build from the source. Make sure ```cmake``` is in ```$PATH``` and accessible from the command line.

If you want to use the version of CMake that ships with Raspbian Jesse:
```
sudo apt-get install cmake
```

If you want to use a later version, you can find the [downloads for CMake here](http://www.cmake.org/download).

If you need to build CMake, see [Building CMake](Building CMake).

### Compiler
You can use either Clang or GCC to build Cinder as well as Cinder based applications. Clang compiles faster and uses less memory than GCC. 

#### Clang 3.5.0 and later
On the Raspberry Pi 2, Cinder can use the version of Clang (v3.5.0) that ships with Raspbian Jesse. Install it using ``apt-get``:
```
apt-get install clang
```

You can also download the binaries for [Clang from here](http://llvm.org/releases/download.html). For the Raspberry Pi 2, download **Clang for armv7a Linux**. Any version from 3.5.0 on should work.

#### GCC 4.9
If you want to use GCC, the memory split will need to be adjusted. The default settings for the memory split causes a crash or a hang when building Cinder. Please see the Raspberry Pi 2 documentation for instructions.

_NOTE: Cinder has not been tested using GCC 5.x on Raspberry Pi 2._

### Library Dependencies
```
sudo apt-get install libxcursor-dev \
libgles2-mesa-dev \
zlib1g-dev \
libfontconfig1-dev \
libmpg123-dev \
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
```

# Building Cinder

### Pre-build checklist: 
* Library dependencies are installed.
* CMake 3.0 (or later) is installed and ``cmake`` is accessible from the command line.

### Fetching and Building Cinder
```
git clone --recursive -b android_linux https://github.com/cinder/Cinder.git
cd Cinder && mkdir build && cd build && cmake .. -DCINDER_TARGET_GL=es2-rpi && make -j3
```

# Building and Running BasicApp

### Building
```
cd Cinder/samples/BasicApp/proj/cmake && mkdir build && cd build && cmake .. -DCINDER_TARGET_GL=es2-rpi && make 

```

### Running
Starting from ``samples/BasicApp/proj/cmake/build``:
```
./Debug/BasicApp
```
For building in Release mode you just have to add `-DCMAKE_BUILD_TYPE=Release` in the above cmake commands.  
i.e `cmake .. -DCINDER_TARGET_GL=es2-rpi -DCMAKE_BUILD_TYPE=Release`

### Exiting
Hit the ``Esc`` key to exit the BasicApp. Cinder for Linux on the Raspberry Pi 2 currently has the ``Esc`` hardcoded to exit an application. Otherwise it's non-trivial to return to the OS. We're working on a more graceful way to handle this. 

# Troubleshooting
### Audio
#### No Output Using 3.5 Jack:
Try the following, it will force output to the 3.5 jack:
```
sudo amixer cset numid=3 1
```