============
Installation
============

Voxblox now targets ROS 2 and is developed primarily against ROS 2 Humble on Ubuntu 22.04.

First install the core system dependencies::

	sudo apt-get update
	sudo apt-get install -y python3-colcon-common-extensions python3-rosdep protobuf-compiler autoconf libprotobuf-dev protobuf-c-compiler

If you have not initialized rosdep yet::

	sudo rosdep init
	rosdep update

Create a ROS 2 workspace and clone Voxblox::

	mkdir -p ~/ws/src
	cd ~/ws/src
	git clone https://github.com/ethz-asl/voxblox.git

Install package dependencies from the workspace root::

	cd ~/ws
	rosdep install --from-paths src --ignore-src -r -y

Build with colcon::

	source /opt/ros/humble/setup.bash
	colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
