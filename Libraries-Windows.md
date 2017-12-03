# Visual studio

See ci/appveyor/install.ps1 for more details

## wxWidgets
Desktop version:

```
cd "build\msw"
nmake -f makefile.vc BUILD=release MONOLITHIC=0 SHARED=0 USE_OPENGL=0 TARGET_CPU=AMD64
nmake -f makefile.vc BUILD=debug MONOLITHIC=0 SHARED=0 USE_OPENGL=0 TARGET_CPU=AMD64
move "include" "<lib-directory>\wxwidgets\include"
copy "lib\vc_x64_lib\mswu\wx\setup.h" "<lib-directory>\wxwidgets\include\wx\setup.h"
copy "lib\vc_x64_lib\mswu\wx\msw\rcdefs.h" "<lib-directory>\wxwidgets\include\wx\msw\rcdefs.h"
move "lib" "<lib-directory>\wxwidgets\lib"
```

Server version with no display:

```
cd "build\msw"
nmake -f makefile.vc BUILD=release MONOLITHIC=0 SHARED=0 USE_OPENGL=0 TARGET_CPU=AMD64 USE_GUI=0
nmake -f makefile.vc BUILD=debug MONOLITHIC=0 SHARED=0 USE_OPENGL=0 TARGET_CPU=AMD64 USE_GUI=0
move "include" "<lib-directory>\wxwidgets\include"
copy "lib\vc_x64_lib\mswu\wx\setup.h" "<lib-directory>\wxwidgets\include\wx\setup.h"
copy "lib\vc_x64_lib\mswu\wx\msw\rcdefs.h" "<lib-directory>\wxwidgets\include\wx\msw\rcdefs.h"
move "lib" "<lib-directory>\wxwidgets\lib"
```

## cURL
Configure and build with Nmake:

```
mkdir build
cd build
nmake -f Makefile.vc mode=dll VC=14 DEBUG=NO MACHINE=x64
move "$TMP_DIR\curl\builds\libcurl-vc14-x64-release-dll-ipv6-sspi-winssl\bin" "<lib-directory>\curl\bin"
move "$TMP_DIR\curl\builds\libcurl-vc14-x64-release-dll-ipv6-sspi-winssl\include" "<lib-directory>\curl\include"
move "$TMP_DIR\curl\builds\libcurl-vc14-x64-release-dll-ipv6-sspi-winssl\lib" "<lib-directory>\curl\lib"
```

## Proj
Configure and build with Nmake:

```
nmake -f makefile.vc INSTDIR="<lib-directory>\proj"
nmake -f makefile.vc INSTDIR="<lib-directory>\proj" install-all
```

## Zlib
Configure and build with CMake:

```
mkdir build
cd build
cmake .. -G"Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX="<lib-directory>\zlib"
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## HDF5
Configure and build with CMake:

```
mkdir build
cd build
cmake .. -G"Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX="<lib-directory>\hdf5" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF -DBUILD_TESTING=OFF -DHDF5_BUILD_TOOLS=OFF -DHDF5_ENABLE_Z_LIB_SUPPORT=ON -DZLIB_LIBRARIES="<lib-directory>/zlib/lib/zlib.lib" -DZLIB_INCLUDE_DIRS="<lib-directory>/zlib/include"
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## NetCDF
Configure and build with Nmake:

```
mkdir build
cd build
cmake .. -G"Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX="<lib-directory>/netcdf" -DCMAKE_BUILD_TYPE=Release -DENABLE_NETCDF_4=ON -DENABLE_DAP=OFF -DUSE_DAP=OFF -DHDF5_DIR="<lib-directory>/hdf5/cmake" -DHDF5_C_LIBRARY="<lib-directory>/hdf5/lib/libhdf5.lib" -DHDF5_HL_LIBRARY="<lib-directory>/hdf5/lib/libhdf5_hl.lib" -DHDF5_INCLUDE_DIR="<lib-directory>/hdf5/include" -DZLIB_INCLUDE_DIR="<lib-directory>/zlib/include" -DZLIB_LIBRARY="<lib-directory>/zlib/lib/zlib.lib" -DCMAKE_INCLUDE_PATH="<lib-directory>/hdf5/include"
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## GDAL
Configure and build with Nmake:

```
nmake -f makefile.vc MSVC_VER=$MSC_VER WIN64=1 GDAL_HOME="<lib-directory>\gdal" CURL_DIR="<lib-directory>\curl" CURL_INC="-I<lib-directory>/curl/include" CURL_LIB="<lib-directory>/curl/lib/libcurl.lib wsock32.lib wldap32.lib winmm.lib" CURL_CFLAGS=-DCURL_STATICLIB
nmake -f makefile.vc MSVC_VER=$MSC_VER WIN64=1 GDAL_HOME="<lib-directory>\gdal" CURL_DIR="<lib-directory>\curl" CURL_INC="-I<lib-directory>/curl/include" CURL_LIB="<lib-directory>/curl/lib/libcurl.lib wsock32.lib wldap32.lib winmm.lib" CURL_CFLAGS=-DCURL_STATICLIB install
nmake -f makefile.vc MSVC_VER=$MSC_VER WIN64=1 GDAL_HOME="<lib-directory>\gdal" CURL_DIR="<lib-directory>\curl" CURL_INC="-I<lib-directory>/curl/include" CURL_LIB="<lib-directory>/curl/lib/libcurl.lib wsock32.lib wldap32.lib winmm.lib" CURL_CFLAGS=-DCURL_STATICLIB devinstall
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
