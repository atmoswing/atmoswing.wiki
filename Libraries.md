AtmoSwing requires multiple libraries. We give instructions here for a quick start or a full compilation of the required libraries.


# Quick start #

We provide here some instructions to quickly deploy a development environment with the needed libraries. 


## Windows ##

### MSYS2 ###

Get and install MSYS2 64bit (http://msys2.github.io/)

Start msys2.exe

```
pacman -Sy pacman
pacman -Syu
pacman -Su
```

Start mingw64.exe (not msys2 !)

```
pacman -S mingw-w64-x86_64-toolchain
pacman -S mingw-w64-x86_64-cmake
pacman -S make
pacman -S mingw-w64-x86_64-proj
pacman -S mingw-w64-x86_64-netcdf
pacman -S mingw-w64-x86_64-gdal
pacman -S mingw-w64-x86_64-curl
pacman -S mingw-w64-x86_64-wxWidgets

```

Add to system path: C:\msys64\usr\bin


## Ubuntu ##

The following command lines will install the necessary packages:

```
# Install version control
sudo apt-get install git

# Install development libraries and tools
sudo apt-get install build-essential gnome-devel

# Install the libraries
sudo apt-get install libnetcdf-dev libgdal-dev libcurl3 libwxgtk3.0 libwxgtk3.0-dev
```


## CentOS ##

The following command lines will install the necessary packages:

```
# Install version control
sudo yum install git

# Install development libraries and tools
sudo yum groupinstall "Development Tools"
sudo yum install epel-release

# Install the libraries
sudo yum install yum install netcdf-devel gdal-devel curl-devel wxGTK3-devel openssl-devel jasper-devel
```


# Libraries compilation #

## General information for Linux ##

Instructions are provided for Linux 32-bit or 64-bit (using GCC; for Ubuntu, make sure to install build-essential).

The instructions are given here for a local installation of the libraries that we compile from the source code (in the /home/<username>/.local directory). Make these libraries visible, by editing your .bashrc file:


```
LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/<username>/.local
export LD_LIBRARY_PATH
```


## General information for Windows ##

Instructions are provided for Windows 32-bit or 64-bit (using Visual Studio 2015 (v.14)). For Windows, we use the dynamic run-time library (\MD, see [this page](http://msdn.microsoft.com/en-us/library/2kzt1wy3(v=vs.80).aspx)).


## Instructions ##

* [wxWidgets](Library-wxWidgets)
* [NetCDF](Library-NetCDF)
* [Proj.4](Library-Proj4)
* [Gdal](Library-Gdal)
* [cURL](Library-cURL)