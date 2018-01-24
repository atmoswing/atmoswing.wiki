# Install from the repos

## Ubuntu ##

```
# Install the tools
sudo apt-get install git build-essential gnome-devel cmake

# Install the libraries
sudo apt-get install libnetcdf-dev libproj-dev libgdal-dev libcurl3 libjasper-dev libssl-dev libwxgtk3.0 libwxgtk3.0-dev
```

## Raspbian lite (Raspberry Pi - Minimal image based on Debian Stretch) ##

```
# Install the tools
sudo apt-get install git build-essential cmake cmake-curses-gui

# Install the libraries
sudo apt-get install libnetcdf-dev libproj-dev libgdal-dev libcurl3 libjasper-dev libssl-dev libwxbase3.0 libwxbase3.0-dev
```

## CentOS, Fedora ##

```
# Install the tools
sudo yum groupinstall "Development Tools"
sudo yum install git cmake
sudo yum install gcc-c++ # Fedora only
sudo yum install epel-release # CentOS only

# Install the libraries
sudo yum install netcdf-devel proj-devel gdal-devel curl-devel jasper-devel openssl-devel wxGTK3-devel
```

# Build yourself 

The instructions are given here for a local installation of the libraries that we compile from the source code (in the /home/<username>/.local directory). Make these libraries visible, by editing your .bashrc file:

```
LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/<username>/.local
export LD_LIBRARY_PATH
```

## wxWidgets
Desktop version:

```
mkdir gtk-build
cd gtk-build
../configure --enable-unicode --disable-monolithic --disable-shared --disable-debug --prefix=/home/<username>/.local 
make
make install
wx-config --version
```

Server version with no display:

```
mkdir wxbase-build
cd wxbase-build
../configure --enable-unicode --disable-monolithic --disable-shared --disable-debug --disable-gui --prefix=/home/<username>/.local
make
make install
wx-config --version
```

## cURL
Configure and build:

```
./configure --prefix=/home/<username>/.local
make
make check
make install
```

## Proj
Configure and build:

```
./configure --prefix=/home/<username>/.local
make
make install
```

## Zlib
Configure and build:

```
./configure --prefix=/home/<username>/.local
make
make check
make install
```

## HDF5
Configure and build:

```
./configure --with-zlib=/home/<username>/.local --prefix=/home/<username>/.local --enable-hl
make
make check
make install
make check-install
```

## NetCDF
Configure and build (with the flags pointing to the directories where zlib and hdf5 are installed):

```
CPPFLAGS=-I/home/<username>/.local/include LDFLAGS=-L/home/<username>/.local/lib ./configure --prefix=/home/<username>/.local --enable-netcdf-4
make
make check
make install
```

## GDAL
Configure and build:

```
./configure --prefix=/home/<username>/.local --with-curl=/home/<username>/.local
make
make install
```
