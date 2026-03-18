==================
Expanding the Docs
==================

Building Locally
================

If you wish to compile the online docs locally you will need the following dependencies::

	sudo apt-get install python3-pip doxygen
	pip install sphinx exhale breath sphinx_rtd_theme recommonmark --user

The HTML documentation can then be compiled by::

	cd ~/ws/src/voxblox/docs
	make html

This generates ``docs/_build/html/index.html``. Sphinx may emit many warnings, but most are informational.
