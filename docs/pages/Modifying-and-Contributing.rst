=======================
Contributing to Voxblox
=======================

These steps are only necessary if you plan on contributing to Voxblox.

Code style
==========

We follow the style and best practices listed in the `Google C++ Style Guide <https://google.github.io/styleguide/cppguide.html/>`_.

Setting up the linter
---------------------

Install the dependencies listed in the `ethz-asl/linter <https://github.com/ethz-asl/linter/>`_ project, then initialize the hooks from your workspace::

	cd ~/ws/src
	git clone git@github.com:ethz-asl/linter.git
	cd linter
	echo ". $(realpath setup_linter.sh)" >> ~/.bashrc
	bash

	cd ~/ws/src/voxblox
	init_linter_git_hooks

Modifying Voxblox
=================

Serialization is currently implemented for:

* TSDF layers
* ESDF layers
* Occupancy layers

The following serialization tools are implemented:

* Store a layer to file
* Load layer from file
* Store a subset of the blocks of a layer to file
* Load blocks from file and add to a layer
