===============
Running Voxblox
===============

The easiest way to test Voxblox is with one of the provided dataset launch files in ``voxblox_ros/launch``.

Before running anything, source your ROS 2 environment and built workspace::

	source /opt/ros/humble/setup.bash
	source ~/ws/install/setup.bash

For the ``cow-and-lady`` RGB-D dataset, update the bag path in the launch configuration if needed and run::

	ros2 launch voxblox_ros cow_and_lady_dataset.launch.py

For the ``basement`` Velodyne dataset, run::

	ros2 launch voxblox_ros basement_dataset.launch.py

Open ``rviz2`` to visualize the incremental mesh on the ``/voxblox_node/mesh`` topic of type ``voxblox_msgs/msg/Mesh`` in the ``world`` frame.

The mesh only updates once per second by default; this can be adjusted through launch parameters.

.. image:: http://i.imgur.com/nSX5Qsh.jpg
    :align: center
