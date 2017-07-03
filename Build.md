# Configure / build #

To build the software, you'll need [CMake](http://www.cmake.org/), a cross-platform and open-source build system. It is available to download [here](http://www.cmake.org/cmake/resources/software.html), or you can get it from the Ubuntu repositories : 
    ```
    sudo apt-get install cmake
    ```
    or from the Fedora repositories : 
    ```
    sudo yum install cmake
    ```

## Running CMake for Windows ##

> TODO: Write description
>
> TODO: Update image
>
> http://www.cmake.org/cmake/help/runningcmake.html

## Running CMake for Linux ##

For Linux, we recommand using the command-line interface.

1. In a terminal, go to the build directory
2. Build using:
    * for standard makefiles

        ```
        cmake -i
        ```

    * for Code::Blocks projects

        ```
        cmake -G "CodeBlocks - Unix Makefiles" -i
        ```

3. You need to specify (you can keep most of the default values):
    * For the forecaster:
        * Would you like to see advanced options? No
        * CMAKE_BUILD_TYPE: Release
        * CMAKE_INSTALL_PREFIX: where you want it to be installed (/usr/local by default)
        * CURL_INCLUDE_DIR: path to cURL include directory 
        * CURL_LIBRARY: path to cURL library file
        * GDAL_CONFIG: path to Gdal config tool
        * GDAL_INCLUDE_DIR: path to Gdal include directory 
        * GDAL_LIBRARY: path to Gdal library file
        * NetCDF_C_LIBRARY: path to NetCDF library file
        * NetCDF_INCLUDE_DIRECTORIES: path to NetCDF include directory
        * PROJ4_INCLUDE_DIR: path to Proj.4 include directory
        * PROJ4_LIBRARY: path to PROJ.4 library file
        * USE_GUI: weather or not the forecaster must be build with a GUI
        * wxWidgets_CONFIG_EXECUTABLE: path to wxWidgets config tool
        * wxWidgets_USE_DEBUG: OFF
    * For the viewer:
        * Would you like to see advanced options? No
        * CMAKE_BUILD_TYPE: Release
        * CMAKE_INSTALL_PREFIX: where you want it to be installed (/usr/local by default)
        * CURL_INCLUDE_DIR: path to cURL include directory 
        * CURL_LIBRARY: path to cURL library file
        * GDAL_CONFIG: path to Gdal config tool
        * GDAL_INCLUDE_DIR: path to Gdal include directory 
        * GDAL_LIBRARY: path to Gdal library file
        * NetCDF_C_LIBRARY: path to NetCDF library file
        * NetCDF_INCLUDE_DIRECTORIES: path to NetCDF include directory
        * PROJ4_INCLUDE_DIR: path to Proj.4 include directory
        * PROJ4_LIBRARY: path to PROJ.4 library file
        * USE_WXHGVERSION: use component wxhgversion
        * VROOMGIS_PATH: path to the vroomgis source code
        * wxWidgets_CONFIG_EXECUTABLE: path to wxWidgets config tool
        * wxWidgets_USE_DEBUG: OFF

> TODO: Update description