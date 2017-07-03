GDAL (Geospatial Data Abstraction Library) is a library for reading and writing raster geospatial data formats.

# General information #

License: [MIT](http://opensource.org/licenses/mit-license.php)

Project url: http://www.gdal.org

Download url: http://download.osgeo.org/gdal/CURRENT/

Required version: 1.9.0 or higher

Required target: release only


# Windows #

There are a couple of ways to get the job done. If one doesn't work, please try another version.


## Prebuilt version (VS 2010 only) ##

A prebuilt version of GDAL is distributed along with MapServer. The library can thus be directly linked. The downside of this method is that you need to copy many dlls along with gdal, as it is here linked against a couple of other libraries.

1. Go to http://www.gisinternals.com/sdk/. 
2. We recommend getting the release version (*GDAL and MapServer latest release versions*), compiled with MSVC2010 (Win32 or Win64) -release. 
3. Then, download the file corresponding to *Compiled binaries in a single .zip package* (e.g. release-1600-gdal-1-10-0-mapserver-6-2-1.zip or release-1600-x64-gdal-1-10-0-mapserver-6-2-1.zip).
4. Additionally, download the file corresponding to *Compiled libraries and headers* (e.g. release-1600-gdal-1-10-0-mapserver-6-2-1-libs.zip or release-1600-x64-gdal-1-10-0-mapserver-6-2-1-libs.zip).
5. Unzip the downloaded file and put the extracted files in the desired location.



## From the source code (with JasPer library) ##

Here we build GDAL from the source code and link against a modified version of the JasPer library (see http://trac.osgeo.org/gdal/wiki/JasPer). This approach is [recommended by the WMO](http://www.gdal.org/frmt_grib.html). GDAL without JasPer seems to be able to read GRIB2 files under Windows 32-bit, but not Windows 64-bit.

**JasPer compilation**

1. Download [the Jasper source code](ftp://ftp.remotesensing.org/gdal/jasper-1.900.1.uuid.tar.gz).
1. Extract the files to a directory with no white spaces (you may need [7-zip](http://www.7-zip.org/) if you cannot open this file).
1. Go to the directory src\msvc
1. Open the VS workspace jasper.dsw
1. Choose the Release version
1. Open the properties of the libjasper project (at the end of the contextual menu).
1. Change the runtime library option (Configuration Properties > C/C++ > Code Generation) to Multi-threaded DLL (/MD)
1. If you build for Windows 64-bit (from http://msdn.microsoft.com/en-us/library/9yb4317s%28v=vs.100%29.aspx):
    * Open the Configuration Manager (use the quick search at the top right of the main frame).
    * Open the options list for the line libjasper and the column Platform (present value: Win32)
    * Choose <New...>
    * Select x64 and let the other options with the default values.
    * Close the different configuration windows.
1. Build libjasper.
1. The library is to be found in the Win32_Release directory (even for x64 the target). Let it there, as nmake uses that path when building GDAL.


**GDAL compilation**

1. Go to http://download.osgeo.org/gdal/CURRENT/ and download the zip file (ex: gdal1101.zip).
1. Extract the zip file.
1. Edit the file nmake.opt. 

    Specify the destination to install resulting files:

    > GDAL_HOME = "C:\gdal-lib" (or whatever you want)

    If you build for Windows 64-bit, uncomment the following line:

    > WIN64=YES

    Uncomment the following options for Jasper, and set the path to Jasper (JASPER_DIR - a directory with no white spaces !):
       
    > \# Uncomment for JasPer based JPEG2000 support

    > JASPER_DIR = [path to]\jasper

    > JASPER_INCLUDE = -I$(JASPER_DIR)\src\libjasper\include -DJAS_WIN_MSVC_BUILD

    > JASPER_LIB = $(JASPER_DIR)\src\msvc\Win32_Release\libjasper.lib

    > \# Uncomment the following line if you have patched UUID-enabled version

    > \# of JasPer from ftp://ftp.remotesensing.org/gdal/

    > JASPER_INCLUDE = $(JASPER_INCLUDE) -DHAVE_JASPER_UUID

    Uncomment the following options for cURL support (required for wms layers), and set the path to cURL (CURL_DIR - a directory with no white spaces !):

    > \# Uncomment to use libcurl (DLL by default)

    > \# The cURL library is used for WCS, WMS, GeoJSON, SRS call importFromUrl(), WFS, GFT, CouchDB, /vsicurl/ etc.

    > CURL_DIR=[path to]\curl

    > CURL_INC = -I$(CURL_DIR)/include

    > \# Uncoment following line to use libcurl as dynamic library

    > \#CURL_LIB = $(CURL_DIR)/libcurl_imp.lib wsock32.lib wldap32.lib winmm.lib

    > \# Uncoment following two lines to use libcurl as static library

    > CURL_LIB = $(CURL_DIR)/lib/libcurl.lib wsock32.lib wldap32.lib winmm.lib

    > CURL_CFLAGS = -DCURL_STATICLIB

1. Save and close nmake.opt.
1. In the VS Command Prompt, move into the library root directory.
1. Compile (1900 for VS 2015):

    ```
    nmake -f makefile.vc MSVC_VER=1900
    ```

1. Install:

    ```
    nmake -f makefile.vc install
    ```

1. Install the files needed for development:

    ```
    nmake -f makefile.vc devinstall
    ```

**GDAL compilation - troubleshooting**

Visual Studio 2015 - Unresolved external when linking to odbc libs: add legacy_stdio_definitions.lib to EXTERNAL_LIBS (https://connect.microsoft.com/VisualStudio/feedback/details/1039102)

# Linux #

## Ubuntu (from the repos) ##

A version of the required libraries is available from the official Ubuntu repositories:

  ```
  sudo apt-get install libgdal-dev
  ```


## Fedora ##

A version of the required libraries is available from the official Fedora repositories. However, the driver for grib files doesn't work for the GFS forecasts. Thus, you are required to build the library from the source code, as explained below.


## From the source code (with JasPer library) ##

Here we build GDAL from the source code and link against a modified version of the JasPer library (see http://trac.osgeo.org/gdal/wiki/JasPer). This approach is [recommended by the WMO](http://www.gdal.org/frmt_grib.html).

**JasPer compilation**

1. Download [ftp://ftp.remotesensing.org/gdal/jasper-1.900.1.uuid.tar.gz](ftp://ftp.remotesensing.org/gdal/jasper-1.900.1.uuid.tar.gz).
2. Extract the files.
3. In a terminal, go to the main directory
4. Configure:

    ```
    export CFLAGS="-O2 -fPIC"
    ```

    ```
    ./configure --prefix=/home/<username>/.local
    ```

5. Build:

    ```
    make
    ```

6. Install:

    ```
    make install
    ```


**GDAL compilation**

1. Go to http://download.osgeo.org/gdal/CURRENT/. 
2. Download gdal-1.10.0.tar.gz. 
3. Extract the files.
4. In a terminal, go to the main directory
5. Configure:

    ```
    ./configure --prefix=/home/<username>/.local --with-jasper=/home/<username>/.local --with-curl=/home/<username>/.local
    ```

6. Build:

    ```
    make
    ```

7. Install:

    ```
    make install
    ```
