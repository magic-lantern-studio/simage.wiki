This page describes how to build simage v1.8.0 for the Ubuntu 18.04 LTS platform. These instructions use the new CMake build environment (autoconf support has been deprecated).

## Table of Contents

- [Dependencies](#dependencies)
- [Download the Source](#download-the-source)
  * [Use the Magic Lantern Branch](#use-the-magic-lantern-branch)
- [simage Build Instructions](#simage-build-instructions)
  * [run CMake](#run-cmake)
  * [Build the simage Library](#build-the-simage-library)
  * [Install the simage Library](#install-the-simage-library)

-----

# Dependencies

simage has the following dependencies:

~~~~~
sudo apt-get install libsndfile1-dev libgif-dev libjpeg-dev libtiff-dev libzstd-dev
~~~~~

# Download the Source

The Wizzer Works Coin 3D simage source code resides on Github (https://github.com/magic-lantern-studio/simage). It is in a Git repository and the following command can be used to retrieve the source:

`````
git clone --recurse-submodules https://github.com/magic-lantern-studio/simage simage
`````

The tip of the source tree will be cloned into the _simage_ directory.

## Use the Magic Lantern Branch

Note that, unlike the Coin git repository, the simage source does not supply a "magiclantern" branch (since no modifications to Magic Lantern are required).

Note that the master branch contains the source from the original simage v1.8.0 Github repository. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern.

## simage Build Instructions

These instructions focus on building the simage library using the Wizzer Works source distribution. The instructions are geared towards an Ubuntu 18.04 LTS host development platform.

### Run CMake

Use cmake to generate a build environment with UNIX Makefiles.

````
cmake -Hsimage -Bsimage_build -G "Unix Makefiles" -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_BUILD_TYPE=Release -DSIMAGE_BUILD_DOCUMENTATION=OFF
````

This will create a simage_build directory containing the build Makefile hierarchy.

## Build the simage Library

Build the simage library, **libsimage.so**:

~~~~
cd simage_build
make
~~~~

## Install the simage Library

To install the library, header files and documentation, do the following:

~~~~
make install
~~~~

The library will be installed in */usr/local/lib/libsimage.so*. The header files will be installed in the */usr/local/include* directory. HTML pages are populated in the */usr/local/share/doc/simage/html* directory. The manual pages are installed into */usr/local/man*.