## Video Card Drivers with Vulkan Support
* [NVIDIA Beta Driver w/ Vulkan Support](https://developer.nvidia.com/vulkan-driver)
* [AMD Beta Driver w/ Vulkan Support](http://support.amd.com/en-us/kb-articles/Pages/Radeon-Vulkan-Beta.aspx)
* [PowerVR Early Access Drivers w/ Vulkan Support](https://imgtec.com/tools/powervr-early-access-program/)
* [Intel Open Source Graphics Driver w/ Vulkan Support (linux)](https://01.org/linuxgraphics)

## Cinder and Dependencies
Clone or check out the [Cinder Vulkan branch](https://github.com/cinder/Cinder/tree/vulkan). Be sure to clone _"recursively"_ or update submodules. Command Line: 
```
git clone https://github.com/cinder/Cinder.git -b vulkan --recursive
```
or
```
git clone https://github.com/cinder/Cinder.git
cd Cinder
git checkout vulkan
git submodule init
git submodule update
```

_(Optional)_ Install the [Vulkan SDK](http://lunarg.com/vulkan-sdk/) if you'd like to look at more Vulkan samples.


