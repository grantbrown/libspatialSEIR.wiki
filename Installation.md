1. Linux
==============================
Ubuntu 14.04.1 - Tested @ [7f80f78](https://github.com/grantbrown/libspatialSEIR/commit/7f80f785e6138f863f04fd085396b4c4e7f15171#diff-d41d8cd98f00b204e9800998ecf8427e)
-------------------------------------------------------------------------------------

The following packages are required:
* git
* cmake
* libboost-dev
* libboost-random-dev
* r-base-core
* r-base-dev

If you have administrator access, these can be installed by running:

    sudo apt-get install git cmake libboost-dev libboost-random-dev r-base-core r-base-dev

If you do not have permission to install these dependencies, your best bet is to contact your system administrator. The package can be built without boost, relying instead on the underlying C code behind R, but this option is both more difficult to set up and slower to run.

Next, you'll need to install the Rcpp R package. From the command line you can start R and install the package in the usual way:

    R
    >install.packages("Rcpp")

Then you're ready to clone a copy of the libSpatialSEIR repository and install the associated R package. Change to the directory you'd like to create the libSpatialSEIR project folder in and type:

    git clone https://github.com/grantbrown/libspatialSEIR.git --recursive
    cd libspatialSEIR/R/release_package
    ./install.sh

If everything went according to plan, you should be ready to use the library.

2. Mac OSX
==============================

Pending. 

3. Windows
==============================

I'm currently setting up a virtual machine for Windows 7 and 8, so instructions should be available in the next few days. 