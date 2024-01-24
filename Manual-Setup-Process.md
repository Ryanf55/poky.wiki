# Manual Setup Process

The following instructions are what was followed to generate the template repository.

## Poky build process with meta-ros


1. Follow the [yocto project quick build](https://docs.yoctoproject.org/brief-yoctoprojectqs/index.html#welcome)
   * Leave the machine as `core-image-sato`
1. Clone meta-ros in the `poky` dir using the `kirkstone` branch
1. In [building for specific hardware](https://docs.yoctoproject.org/brief-yoctoprojectqs/index.html#customizing-your-build-for-specific-hardware), you might think to do the following:
   ```bash
   ryan@B650-970:~/Dev/yocto_ws/poky/build$ bitbake-layers add-layer ../meta-ros 
   NOTE: Starting bitbake server...
   Specified layer directory /home/ryan/Dev/yocto_ws/poky/meta-ros doesn't contain a conf/layer.conf file
   ```
   * Because meta-ros has subfolders, you need to instead use the following
   ```bash
   ryan@B650-970:~/Dev/yocto_ws/poky/build$ bitbake-layers add-layer ../meta-ros/meta-ros2
   NOTE: Starting bitbake server...
   ERROR: Layer ros2-layer is not compatible with the core layer which only supports these series: kirkstone (layer is compatible with ${ROS_OE_RELEASE_SERIES})
   ERROR: Parse failure with the specified layer added, exiting.
   ```

1. TODO switch to using MCF: https://gist.github.com/robwoolley/e16f60e6e8483e7ea36f7616197bab11#file-build-ros-image-world-txt-L17

## Running the ROS image locally

Before flashing your RP4 with your ROS image, let's run it locally to make sure it works and test a few things out.
1. First, if it's a new terminal, make sure to source the workspace, and then run the image.
   ```bash
   cd yocto_ws/poky
   source oe-init-build-env
   runqemu qemux86-64 ros-image-core-humble
1. When first running the image, it [prompts for sudo](https://stackoverflow.com/questions/70802030/sudo-password-asked-when-running-yocto-image-for-the-first-time-only). This is expected and only needed once.
   ```bash
   >>> runqemu - INFO - Setting up tap interface under sudo
   ```
3. Next, you are prompted to log into the qemu account. The username is `TBD` and password is `TBD` [TODO add reference to docs]