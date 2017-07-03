NetCDF is a set of software libraries and self-describing, machine-independent data formats that support the creation, access, and sharing of array-oriented scientific data.

# General information #

License: Custom open source license described in the COPYRIGHT file within the source code.

Project url: http://www.unidata.ucar.edu/software/netcdf/

Download url: http://www.unidata.ucar.edu/downloads/netcdf/index.jsp

Required version: 4.0.0 or above

Required target: release only

Comments: 

* Take care to download the correct archive (with Unix or DOS line endings according to your OS).
* When building the netCDF-C libraries with netCDF4 support, using the 'debug' libraries may cause extraneous warnings. These warnings are related to cross-dll memory management, and appear to be harmless. You can safely ignore them by using the 'release' libraries (Unidata website).

# Windows #

## Prebuilt version ##

The prebuilt version is by far the easy way to go and we highly recommend it. However, it is only available for MS Visual Studio 2010 (v.10).

1. Go to http://www.unidata.ucar.edu/software/netcdf/docs/winbin.html
2. Download netCDF4 32-bit or 64-bit
3. Execute the downloaded file and install the library wherever you want


## From the source code ##

NetCDF requires the HDF5 and the zlib libraries. These have to be built first in order to be linked against netCDF.

**zlib**

For Windows 32-bit:

1. Download zlib from http://www.zlib.net/ and extract the files.
1. Configure with CMake to generate the VS solution in another directory. 
    * Change all install paths to a convenient location
1. Open the generated zlib.sln solution.
1. Select the Release target.
1. Build the whole solution.
1. Build the install project.


For Windows 64-bit (some issues with the standard way):

1. Download zlib from http://www.zlib.net/ and extract the files.
1. Configure with CMake to generate the VS solution in the same directory ! 
    * Change the following parameter: AMD64: yes
1. Generate the project
1. Open the VS x64 Command Prompt and go to the current directory.
1. Make with:
    
    ```
    nmake -f win32\Makefile.msc AS=ml64 LOC="-DASMV -DASMINF -I." OBJA="inffasx64.obj gvmat64.obj inffas8664.obj"
    ```

1. "Install" manually by copying the files to a convenient location (no install script).


**HDF5**

1. Download HDF5 from http://www.hdfgroup.org/ftp/HDF5/current/src/ and extract the files.
1. Configure with CMake to generate the VS solution. Build the library in another directory (otherwise conflicts may arise) ! Change the following parameters:
    * BUILD_SHARED_LIBS: no
    * BUILD_TESTING: yes
    * HDF5_BUILD_HL_LIB: yes
    * HDF5_ENABLE_Z_LIB_SUPPORT: yes
1. Do configure again. When prompted to specify the path to zlib, toggle the "Advanced" option and specify:
    * ZLIB_INCLUDE_DIR: <installation path>/include
    * ZLIB_LIBRARY: <installation path>/lib/zlib.lib
    * Do not specify ZLIB_DIR
1. Open the generated hdf5.sln solution.
1. Select the Release target.
1. Build the whole solution. One build may fail.
1. Test with testhdf5.exe. Some tests (34) may fail.


**netCDF**

1. Download netCDF extract the files.
1. Configure with CMake to generate the VS solution. Activate the advanced view and and change the following parameters:
    * ZLIB_INCLUDE_DIR: <path to zlib install dir>/include
    * ZLIB_LIBRARY: <path to zlib install dir>/lib/zlib.lib
    * HDF5_DIR: <path to hdf5 build dir>

1. Configure again and change:
    * ENABLE_DAP: no

1. Open the generated netCDF.sln solution.
1. Select the Release target.
1. Open the properties of the *netcdf4* project and add the following directories in the include dirs:
    * <path to hdf5 src>\hl\src
1. Build the *netcdf* project (not *netcdf4*).


# Linux #

## Ubuntu (from the repos) ##

A version of the required libraries is available from the official Ubuntu repositories:

  ```
  sudo apt-get install libnetcdf-dev
  ```


## Fedora (from the repos) ##

A version of the required libraries is available from the official Fedora repositories:

  ```
  sudo yum install netcdf-devel
  ```


## Other Linux (from the source code) ##

The netCDF library requires the HDF5 and the zlib libraries. These have to be built first in order to be linked against netCDF.

**zlib**

1. Download zlib from http://www.zlib.net and extract the files.
2. Configure:

    ```
    ./configure --prefix=/home/<username>/.local
    ```

3. Build:

    ```
    make
    ```

4. Check:

    ```
    make check
    ```

5. Install:

    ```
    make install
    ```

**HDF5**

1. Download HDF5 from http://www.hdfgroup.org/ftp/HDF5/current/src/ and extract the files.
2. Configure:

    ```
    ./configure --with-zlib=/home/<username>/.local --prefix=/home/<username>/.local --enable-hl
    ```

3. Build:

    ```
    make
    ```

4. Check:

    ```
    make check
    ```
    
    Important here: if the check fails at *Testing hard normalized long double -> signed char conversions*, this is a known issue related to the GCC version you are using. The only workaround is to disable the optimization flag: 

    * Configure again:
 
        ```
        CFLAGS=-O0 ./configure --with-zlib=/home/<username>/.local --prefix=/home/<username>/.local --enable-hl
        ```

    * Build again:

        ```
        make
        ```

    * Check again:

        ```
        make check
        ```

5. Install:

    ```
    make install
    ```

5. Check the install:

    ```
    make check-install
    ```


**netCDF**

1. Download netCDF and extract the files.
2. Configure (with the flags pointing to the directories where zlib and hdf5 are installed):

    ```
    CPPFLAGS=-I/home/<username>/.local/include LDFLAGS=-L/home/<username>/.local/lib ./configure --prefix=/home/<username>/.local --enable-netcdf-4
    ```

3. Build:

    ```
    make
    ```

4. Check:

    ```
    make check
    ```

5. Install:

    ```
    make install
    ```