
# Welcome

Welcome to the poky wiki!

Well, sort of poky.

The purpose of this repository is to provide a template for ROS 2 users to get started using yocto.
It was forked from poky to be kept up-to-date easier.

# Purpose

* Create a minimum template repository to demonstrate using the following together:
  * [Yocto](https://docs.yoctoproject.org/4.0.15/)
  * [ROS 2](https://docs.ros.org/en/humble/index.html)
  * [meta-ros](https://github.com/ros/meta-ros)
  * [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi) or [meta-tegra](https://github.com/OE4T/meta-tegra)

# Versions Selected

Because this is a community supported project, keeping up to date with the latest nightly builds of every repository is not possible. Therefore, a single LTS will be supported. Release timelines are linked as needed.

| Tool | Version Selected | Release Date | EOL Date |
| - | - | - | - |
| [Yocto](https://wiki.yoctoproject.org/wiki/Releases) | Kirkstone |  May 2022 | April 2026 |
| [ROS 2](https://www.ros.org/reps/rep-2000.html) | humble | May 2022 | May 2027 |
| [meta-ros](https://github.com/ros/meta-ros?tab=readme-ov-file#supported-combinations) | kirkstone | N/A | N/A |
| [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi) | kirkstone | N/A | N/A |
| [meta-tegra](https://github.com/OE4T/meta-tegra) | TBD `kirkstone` or `kirkstone-l4t-r32.7.x` | N/A | N/A |

More versions could be added later. For now, check out the `kirkstone-humble` branch here.

# Why use a template repository when you could use kas?

[kas](https://kas.readthedocs.io/en/latest/intro.html) is a setup tool for bitbake based projects. Perhaps this could be used instead of a template repostory?

# Why Yocto and ROS?

* Cross Compilation is hard
  * [ros-tooling/cross-compile](https://github.com/ros-tooling/cross_compile) is now archived
  * [Conan support](https://discourse.ros.org/t/ros-2-conan-integration/20846) for ROS 2 doesn't appear to support conan2
  * There aren't good tutorials for PI4 as seen [here](https://forums.raspberrypi.com/viewtopic.php?t=309493)
* Yocto supports reproducible builds
  * On Linux, the only Tier 1 support is for Ubuntu 22, which does not guarantee reproducibility
* Bazel is viewed as [too much effort for the ROS community](https://discourse.ros.org/t/adding-bazel-as-an-official-alternative-build-system-for-ros2-iron/28476)

# Goals

* Enable ROS 2 users, who aren't that familiar with Yocto, to get started easily creating their own images.
* Demonstrate how to add ROS 2, a BSP, and a simple ROS 2 application (node+launch) into a single image
* Demonstrate how to cross compile for either Raspberry Pi 4 or Jetson Nano
* Provide an alternative for cross-compilation of ROS 2 that does not rely on docker qemu (SLOW), cross-compile (archived), or conan (not supported by ROS build system)
* Provide a process to enable CI to build images
  * Example [here](https://www.youtube.com/watch?v=CvLm5Ftv6XI&ab_channel=YoctoProject)

# Audience

The following audience is intended:

* Developers who use ROS 2, but who are brand new to Yocto
* Developers in companies who deploy ROS 2 at a small scale and want:
  * Reproducible builds when deploying to customers
  * Faster cross-compilation and flash to target hardware than docker+qemu provides
* Smaller teams that do not have the resources like iRobot or time to try multiple cross-compile packages
* Devops engineers who currently use Yocto and need to add ROS 2 to their project
* Open source ROS 2 package maintainers who want to supply users with images to deploy their packages on PI4 or Jetson Nano

The following knowledge is a prerequisite to getting started here - most professional ROS developers will have this experience


Assumptions:

* You have an Ubuntu 22.04 OS to develop on
* You understand the ROS 2 CLI (ros2 launch, ros2 run)
* You have a basic understanding of colcon (ament_cmake, colcon CLI)
* You have used the rosdep tool (Writing a package.xml, using rosdep CLI)
* You develop ROS software (Using rclcpp or rclpy)
   
# Timeline

TBD

# Where will this be used?

The ArduPilot developer team members want an easy way to deploy [terrain-navigation](https://github.com/ethz-asl/terrain-navigation/tree/ros2) on a Raspberry Pi. 

# Contributing

* If you can't figure out how to use something or want to discuss something, use the "Discussions" tab.
* If you find an issue or have a feature request, file it in the "Issues" section.
* If you would like to contribute, PR's are welcome. DCO sign off is required for all commits

# License

Everything added under this repository will follow the MIT license. Certain components in poky or dependencies have alternative licenses. You can always examine what's included per [this tutorial](https://docs.yoctoproject.org/dev-manual/licenses.html#maintaining-open-source-license-compliance-during-your-product-s-lifecycle).


