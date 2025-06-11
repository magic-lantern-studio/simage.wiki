This page describes how to build simage v1.8.3 for the Windows 10/11 platform. These instructions use the new CMake build environment.

# Table of Contents

- [Dependencies](#dependencies)
- [Download the Source](#download-the-source)
  * [Use the Magic Lantern Branch](#use-the-magic-lantern-branch)
- [simage Build Instructions](#simage-build-instructions)
  * [Run CMake](#run-cmake)
  * [Build the simage Library](#build-the-simage-library)
  * [Install the simage Library](#install-the-simage-library)

-----

# Dependencies

simage has the following dependencies:

* Visual Studio 2022
* CMake v3.29.9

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

These instructions focus on building the simage library using the Wizzer Works source distribution. The instructions are geared towards an Windows 10/11 host development platform.

### Run CMake

Use cmake to generate a build environment with UNIX Makefiles.

````
cmake -Hsimage -Bsimage_build -G "Visual Studio 17 2022" -A x64 -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DBOOST_ROOT=C:\local\boost_1_66_0 -DCOIN_BUILD_DOCUMENTATION=OFF -DSIMAGE_LIBSNDFILE_SUPPORT=OFF -DSIMAGE_OGGVORBIS_SUPPORT=OFF
````

This will create a simage_build directory containing the build Makefile hierarchy.

>[!Note]
> libsndfile and ogg/vorbis are not supported in this configuration.

## Build the simage Library

Build the simage library, **simage1.dll**:

~~~~
cmake --build simage_build --target ALL_BUILD --config Release -- /nologo /verbosity:minimal /maxcpucount
~~~~

>[!Note]
> Use "--config Debug" to build the debug version of the library.

## Install the simage Library

To install the library, header files and documentation, do the following:

~~~~
cmake --build simage_build --target INSTALL --config Release -- /nologo /verbosity:minimal /maxcpucount
~~~~

>[!Note]
> Use "--config Debug" to install the debug version of the library.

The library, simage1.dll and simage1.lib, will be installed in *C:\Coin3D\lib*. The header files will be installed in the *C:\Coin3D\include* directory. HTML pages are populated in the *C:\Coin3D\share\doc\simage\html* directory. The manual pages are installed into *C:\Coin3D\share\doc\simage\man*.