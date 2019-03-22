# Install from the repos

## Ubuntu ##

```
# Install the tools
sudo apt-get install git build-essential gnome-devel cmake cmake-curses-gui

# Install the libraries for the desktop version
sudo apt-get install libnetcdf-dev libproj-dev libgdal-dev libcurl3 libjasper-dev libssl-dev libwxgtk3.0 libwxgtk3.0-dev libeccodes-dev

# Install the libraries for the server version
sudo apt-get install libnetcdf-dev libproj-dev libgdal-dev libcurl3 libjasper-dev libssl-dev libwxbase3.0 libwxbase3.0-dev libeccodes-dev
```

### Ubuntu < 18.04 ###

The library libeccodes-dev is not available for Ubuntu versions prior to 18.04 and must be compiled as described below.

### Ubuntu 18.04 ###

The library libjasper-dev is not directly available for Ubuntu 18.04. It can be installed with:

```
sudo add-apt-repository “deb http://security.ubuntu.com/ubuntu xenial-security main”
sudo apt update
sudo apt install libjasper1 libjasper-dev
```

## Raspbian lite (Raspberry Pi - minimal image) ##

```
# Install the tools
sudo apt-get install git build-essential cmake cmake-curses-gui

# Install the libraries
sudo apt-get install libnetcdf-dev libproj-dev libgdal-dev libcurl3 libjasper-dev libssl-dev libwxbase3.0 libwxbase3.0-dev libeccodes-dev
```

## CentOS, Fedora ##

```
# Install the tools
sudo yum groupinstall "Development Tools"
sudo yum install git cmake
sudo yum install gcc-c++ # Fedora only
sudo yum install epel-release # CentOS only

# Install the libraries
sudo yum install netcdf-devel proj-devel gdal-devel curl-devel jasper-devel openssl-devel wxGTK3-devel eccodes-devel
```

# Build yourself 

The instructions are given here for a local installation of the libraries that we compile from the source code (in the /path/to/libs directory). Make these libraries visible, by editing your .bashrc file:

```
LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/path/to/libs
export LD_LIBRARY_PATH
```

## wxWidgets
Desktop version:

```
mkdir gtk-build
cd gtk-build
../configure --enable-unicode --disable-monolithic --disable-shared --disable-debug --prefix=/path/to/libs 
make
make install
wx-config --version
```

Server version with no display:

```
mkdir wxbase-build
cd wxbase-build
../configure --enable-unicode --disable-monolithic --disable-shared --disable-debug --disable-gui --prefix=/path/to/libs
make
make install
wx-config --version
```

## cURL
Configure and build:

```
./configure --prefix=/path/to/libs
make
make check
make install
```

## Proj
Configure and build:

```
./configure --prefix=/path/to/libs
make
make install
```

## Zlib
Configure and build:

```
./configure --prefix=/path/to/libs
make
make check
make install
```

## HDF5
Configure and build:

```
./configure --with-zlib=/path/to/libs --prefix=/path/to/libs --enable-hl
make
make check
make install
make check-install
```

## NetCDF
Configure and build (with the flags pointing to the directories where zlib and hdf5 are installed):

```
CPPFLAGS=-I/path/to/libs/include LDFLAGS=-L/path/to/libs/lib ./configure --prefix=/path/to/libs --disable-dap
make
make check
make install
```

## ecCodes
Configure and build:

```
mkdir bld
cd bld
cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/libs -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF -DENABLE_JPG=ON -DENABLE_PYTHON=OFF -DENABLE_FORTRAN=OFF -DCMAKE_PREFIX_PATH=/path/to/libs
make
make install
```

## GDAL (only for desktop version)
Configure and build:

```
./configure --prefix=/path/to/libs --with-curl=/path/to/libs
make
make install
```