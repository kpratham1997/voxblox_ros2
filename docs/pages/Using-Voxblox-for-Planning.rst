==========================
Using Voxblox for Planning
==========================

The general ROS 2 integration pattern is unchanged from the ROS 1 version: run a mapping node that produces TSDF and ESDF outputs, then connect your planner to the published ESDF map topics.

At a high level:

* launch ``voxblox_ros`` with ESDF publication enabled,
* remap the ESDF topics into your planner node, and
* use the ``voxblox::EsdfServer`` API for distance queries and traversability visualization.

The exact ROS 2 launch and planner-node examples are still being refreshed as part of the ROS 2 documentation migration. In the meantime, refer to the ROS 2 launch files under ``voxblox_ros/launch`` and the ROS 2 node implementation in ``voxblox_ros`` for the current integration pattern.
