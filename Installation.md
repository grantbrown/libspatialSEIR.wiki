1. Linux
==============================
Ubuntu 14.04.1 - Tested @ [7a2b7d59](https://github.com/grantbrown/libspatialSEIR/commit/7a2b7d59158dde4b6f823079dfadd68af52676fb)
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

If everything went according to plan, you should be ready to use the library. Note that if you later pull additional changes from the repository, you'll need to remove the libspatialSEIR/R/release_package/src folder before running the installation script again. 

2. Mac OSX
==============================

Pending. 

3. Windows
==============================

Pending 