This page describes how to build simage v1.8.0 for the Ubuntu 18.04 LTS platform. These instructions use the new CMake build environment (autoconf support has been deprecated).

## Table of Contents

- [Download the Source](#download-the-source)
  * [Use the Magic Lantern Branch](#use-the-magic-lantern-branch)
- [simage Build Instructions](#simage-build-instructions)
  * [Dependencies](#dependencies)
  * [Configure the Build Directory](#configure-the-build-directory)
  * [Build the simage Library](#build-the-simage-library)
  * [Install the simage Library](#install-the-simage-library)

-----

## Download the Source

The Wizzer Works Coin 3D simage source code resides on Github (https://github.com/magic-lantern-studio/simage). It is in a Git repository and the following command can be used to retrieve the source:

`````
$ git clone --recurse-submodules https://github.com/magic-lantern-studio/simage simage
`````

The tip of the source tree will be cloned into the coin directory.

### Use the Magic Lantern Branch
Note that, unlike the Coin3D git repository, the simage source does not supply a "magiclantern" branch (since no modifications to Magic Lantern are required).

Note that the master branch contains the source from the original simage v1.7.0 tar package. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern.

## simage Build Instructions

These instructions focus on building the simage library using the Wizzer Works source distribution. The instructions are geared towards an Ubuntu 18.04 LTS host development platform.

### Dependencies

simage has the following dependencies:

~~~~~
TBD
~~~~~

### Configure the Build Directory
Build the libraries and distribution elements (i.e. documentation) in a separate directory. Be sure to enable the HTML and man page generation.

~~~~
mkdir simage-build
cd simage-build
../coin3d-simage-code/configure --enable-html --enable-man
~~~~

### Build the simage Library
Build the simage library, libsimage.so:

~~~~
make
~~~~

### Install the simage Library
To install the library, header files and documentation, do the following:

~~~~
make install
~~~~

The library will be installed in */usr/local/lib/libsimage.so*. The header files will be installed in the */usr/local/include* directory. HTML pages are populated in the */usr/local/share/doc/simage/html* directory. The manual pages are installed into */usr/local/man*.