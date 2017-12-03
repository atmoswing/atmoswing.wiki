AtmoSwing requires the following libraries:

* wxWidgets (>=3.0): http://www.wxwidgets.org
* cURL (>=7.23.0): http://curl.haxx.se/libcurl/
* Proj4 (>=4.8.0): http://trac.osgeo.org/proj/
* zlib (for NetCDF): http://www.zlib.net/
* HDF5 (for NetCDF): https://support.hdfgroup.org/HDF5/
* NetCDF (>=4.0.0): http://www.unidata.ucar.edu/software/netcdf/
* GDAL (>=2.0): http://www.gdal.org


The instructions are provided for:

* [Windows](Libraries-Windows)
* Linux



# Quick start #

We provide here some instructions to quickly deploy a development environment with the needed libraries. 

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