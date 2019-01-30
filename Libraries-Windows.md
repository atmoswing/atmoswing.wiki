# Visual studio

See ci/appveyor/install.ps1 for more details

## wxWidgets
Desktop version:

```
cd "build\msw"
nmake -f makefile.vc BUILD=release MONOLITHIC=0 SHARED=0 USE_OPENGL=0 TARGET_CPU=AMD64
nmake -f makefile.vc BUILD=debug MONOLITHIC=0 SHARED=0 USE_OPENGL=0 TARGET_CPU=AMD64
move "include" "<lib-directory>\include"
copy "lib\vc_x64_lib\mswu\wx\setup.h" "<lib-directory>\include\wx\setup.h"
copy "lib\vc_x64_lib\mswu\wx\msw\rcdefs.h" "<lib-directory>\include\wx\msw\rcdefs.h"
move "lib" "<lib-directory>\lib"
```

Server version with no display:

```
cd "build\msw"
nmake -f makefile.vc BUILD=release MONOLITHIC=0 SHARED=0 USE_OPENGL=0 TARGET_CPU=AMD64 USE_GUI=0
nmake -f makefile.vc BUILD=debug MONOLITHIC=0 SHARED=0 USE_OPENGL=0 TARGET_CPU=AMD64 USE_GUI=0
move "include" "<lib-directory>\include"
copy "lib\vc_x64_lib\mswu\wx\setup.h" "<lib-directory>\include\wx\setup.h"
copy "lib\vc_x64_lib\mswu\wx\msw\rcdefs.h" "<lib-directory>\include\wx\msw\rcdefs.h"
move "lib" "<lib-directory>\lib"
```

## cURL
Configure and build with Nmake:

```
mkdir build
cd build
nmake -f Makefile.vc mode=dll VC=14 DEBUG=NO MACHINE=x64
move "$TMP_DIR\curl\builds\libcurl-vc14-x64-release-dll-ipv6-sspi-winssl\bin" "<lib-directory>\bin"
move "$TMP_DIR\curl\builds\libcurl-vc14-x64-release-dll-ipv6-sspi-winssl\include" "<lib-directory>\include"
move "$TMP_DIR\curl\builds\libcurl-vc14-x64-release-dll-ipv6-sspi-winssl\lib" "<lib-directory>\lib"
```

## Proj
Configure and build with Nmake:

```
nmake -f makefile.vc INSTDIR="<lib-directory>"
nmake -f makefile.vc INSTDIR="<lib-directory>" install-all
```

## Zlib
Configure and build with CMake:

```
mkdir build
cd build
cmake .. -G"Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX="<lib-directory>"
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## HDF5
Configure and build with CMake:

```
mkdir build
cd build
cmake .. -G"Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX="<lib-directory>" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF -DBUILD_TESTING=OFF -DHDF5_BUILD_TOOLS=OFF -DHDF5_ENABLE_Z_LIB_SUPPORT=ON -DZLIB_LIBRARIES="<lib-directory>/lib/zlib.lib" -DZLIB_INCLUDE_DIRS="<lib-directory>/include"
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## NetCDF
Configure and build with Nmake:

```
mkdir build
cd build
cmake .. -G"Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX="<lib-directory>" -DCMAKE_BUILD_TYPE=Release -DENABLE_NETCDF_4=ON -DENABLE_DAP=OFF -DUSE_DAP=OFF -DHDF5_DIR="<lib-directory>/cmake" -DHDF5_C_LIBRARY="<lib-directory>/lib/libhdf5.lib" -DHDF5_HL_LIBRARY="<lib-directory>/lib/libhdf5_hl.lib" -DHDF5_INCLUDE_DIR="<lib-directory>/include" -DZLIB_INCLUDE_DIR="<lib-directory>/include" -DZLIB_LIBRARY="<lib-directory>/lib/zlib.lib" -DCMAKE_INCLUDE_PATH="<lib-directory>/include"
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## GDAL
Configure and build with Nmake:

```
nmake -f makefile.vc MSVC_VER=$MSC_VER WIN64=1 GDAL_HOME="<lib-directory>" CURL_DIR="<lib-directory>" CURL_INC="-I<lib-directory>/include" CURL_LIB="<lib-directory>/lib/libcurl.lib wsock32.lib wldap32.lib winmm.lib" CURL_CFLAGS=-DCURL_STATICLIB
nmake -f makefile.vc MSVC_VER=$MSC_VER WIN64=1 GDAL_HOME="<lib-directory>" CURL_DIR="<lib-directory>" CURL_INC="-I<lib-directory>/include" CURL_LIB="<lib-directory>/lib/libcurl.lib wsock32.lib wldap32.lib winmm.lib" CURL_CFLAGS=-DCURL_STATICLIB install
nmake -f makefile.vc MSVC_VER=$MSC_VER WIN64=1 GDAL_HOME="<lib-directory>" CURL_DIR="<lib-directory>" CURL_INC="-I<lib-directory>/include" CURL_LIB="<lib-directory>/lib/libcurl.lib wsock32.lib wldap32.lib winmm.lib" CURL_CFLAGS=-DCURL_STATICLIB devinstall
```

## ecCodes
Configure and build with CMake:

```
mkdir bld
cd bld
copy "<patch-directory>\grib_lex.c" "<eccodes-src-directory>\src\grib_lex.c"
cmake .. -G"Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX="<lib-directory>" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF -DENABLE_JPG=ON -DENABLE_PYTHON=OFF -DENABLE_FORTRAN=OFF -DENABLE_ECCODES_THREADS=OFF -DCMAKE_PREFIX_PATH="<lib-directory>" -DDISABLE_OS_CHECK=ON
cmake --build . --config release --target libs
copy "<eccodes-src-directory>\bld\lib\Release\eccodes.lib" "<lib-directory>\lib\eccodes.lib"
copy "<eccodes-src-directory>\src\*.h" "$LIB_DIR\include\"
copy "<eccodes-src-directory>\bld\src\eccodes_version.h" "<lib-directory>\include\"
Copy-Item "<eccodes-src-directory>\definitions" -Destination "<lib-directory>\share\eccodes\definitions" -Recurse
```

# MINGW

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
