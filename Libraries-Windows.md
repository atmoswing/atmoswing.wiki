# Visual studio

The instructions are provided using PowerShell. See files in ci/appveyor for more details

* $TMP_DIR: temporary directory where the libraries are build
* $LIB_DIR: destination directoy to install the libraries
* $VS_VER="Visual Studio 15 2017 Win64" for example 
* $TARGET_CPU="x64"
* $WX_TARGET_CPU="X64"

## wxWidgets
Desktop version:

```
cd "$TMP_DIR\wxwidgets\build\msw"
nmake -f makefile.vc BUILD=release MONOLITHIC=0 SHARED=0 USE_OPENGL=0 TARGET_CPU=$WX_TARGET_CPU
nmake -f makefile.vc BUILD=debug MONOLITHIC=0 SHARED=0 USE_OPENGL=0 TARGET_CPU=$WX_TARGET_CPU
move "$TMP_DIR\wxwidgets\include" "$LIB_DIR\include"
copy "$TMP_DIR\wxwidgets\lib\vc_${TARGET_CPU}_lib\mswu\wx\setup.h" "$LIB_DIR\include\wx\setup.h"
move "$LIB_DIR\include\wx\msw\rcdefs.h" "$LIB_DIR\include\wx\msw\rcdefs.h_old"
copy "$TMP_DIR\wxwidgets\lib\vc_${TARGET_CPU}_lib\mswu\wx\msw\rcdefs.h" "$LIB_DIR\include\wx\msw\rcdefs.h"
move "$TMP_DIR\wxwidgets\lib" "$LIB_DIR\lib"
```

Server version with no display:

```
cd "$TMP_DIR\wxwidgets\build\msw"
nmake -f makefile.vc BUILD=release MONOLITHIC=0 SHARED=0 USE_OPENGL=0 TARGET_CPU=$WX_TARGET_CPU USE_GUI=0
nmake -f makefile.vc BUILD=debug MONOLITHIC=0 SHARED=0 USE_OPENGL=0 TARGET_CPU=$WX_TARGET_CPU USE_GUI=0
move "$TMP_DIR\wxwidgets\include" "$LIB_DIR\include"
copy "$TMP_DIR\wxwidgets\lib\vc_${TARGET_CPU}_lib\baseu\wx\setup.h" "$LIB_DIR\include\wx\setup.h"
move "$LIB_DIR\include\wx\msw\rcdefs.h" "$LIB_DIR\include\wx\msw\rcdefs.h_old"
copy "$TMP_DIR\wxwidgets\lib\vc_${TARGET_CPU}_lib\baseu\wx\msw\rcdefs.h" "$LIB_DIR\include\wx\msw\rcdefs.h"
move "$TMP_DIR\wxwidgets\lib" "$LIB_DIR\lib"
```

## Zlib
Configure and build with CMake:

```
cd "$TMP_DIR\zlib"
mkdir bld
cd bld
cmake .. -G"$VS_VER" -DCMAKE_INSTALL_PREFIX="$LIB_DIR"
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## Jpeg
Configure and build with CMake:

```
cd "$TMP_DIR\jpeg"
mkdir bld 
cd bld
cmake .. -G"$VS_VER" -DCMAKE_INSTALL_PREFIX="$LIB_DIR" -DBUILD_STATIC=ON -DBUILD_EXECUTABLES=OFF
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## PNG
Configure and build with CMake:

```
cd "$TMP_DIR\png"
mkdir bld 
cd bld
cmake .. -G"$VS_VER" -DCMAKE_INSTALL_PREFIX="$LIB_DIR" -DBUILD_STATIC=ON -DBUILD_EXECUTABLES=OFF -DCMAKE_PREFIX_PATH="$LIB_DIR"
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## Jasper
Configure and build with CMake:

```
cd "$TMP_DIR\jasper"
mkdir bld
cd bld
cmake .. -G"$VS_VER" -DCMAKE_INSTALL_PREFIX="$LIB_DIR" -DCMAKE_BUILD_TYPE=Release -DJAS_ENABLE_SHARED=OFF -DJAS_ENABLE_LIBJPEG=ON -DJAS_ENABLE_PROGRAMS=OFF -DCMAKE_INCLUDE_PATH="$LIB_DIR\include" -DCMAKE_LIBRARY_PATH="$LIB_DIR\lib"
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## cURL
Configure and build with Nmake:

```
cd "$TMP_DIR\curl\winbuild"
nmake -f Makefile.vc mode=dll VC=14 DEBUG=NO MACHINE=${TARGET_CPU}
Copy-Item "$TMP_DIR\curl\builds\libcurl-vc14-${TARGET_CPU}-release-dll-ipv6-sspi-winssl\bin\*" "$LIB_DIR\bin" -force
Copy-Item "$TMP_DIR\curl\builds\libcurl-vc14-${TARGET_CPU}-release-dll-ipv6-sspi-winssl\include\*" "$LIB_DIR\include" -recurse -force
Copy-Item "$TMP_DIR\curl\builds\libcurl-vc14-${TARGET_CPU}-release-dll-ipv6-sspi-winssl\lib\*" "$LIB_DIR\lib" -force
```

## Proj
Configure and build with Nmake:

```
cd "$TMP_DIR\proj"
nmake -f makefile.vc INSTDIR="$LIB_DIR"
nmake -f makefile.vc INSTDIR="$LIB_DIR" install-all
```

## HDF5
Configure and build with CMake:

```
cd "hdf5"
mkdir bld
cd bld
cmake .. -G"$VS_VER" -DCMAKE_INSTALL_PREFIX="$LIB_DIR" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF -DBUILD_TESTING=OFF -DHDF5_BUILD_TOOLS=OFF -DHDF5_ENABLE_Z_LIB_SUPPORT=ON -DCMAKE_PREFIX_PATH="$LIB_DIR"
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## NetCDF
Configure and build with CMake:

```
cd "$TMP_DIR\netcdf"
mkdir bld
cd bld
$LIB_DIR_REV=$LIB_DIR -replace '\\','/'
cmake .. -G"$VS_VER" -DCMAKE_INSTALL_PREFIX="$LIB_DIR_REV" -DCMAKE_BUILD_TYPE=Release -DENABLE_NETCDF_4=ON -DENABLE_DAP=OFF -DUSE_DAP=OFF -DBUILD_UTILITIES=OFF -DENABLE_TESTS=OFF -DHDF5_DIR="$LIB_DIR_REV/cmake" -DHDF5_C_LIBRARY="$LIB_DIR_REV/lib/libhdf5.lib" -DHDF5_HL_LIBRARY="$LIB_DIR_REV/lib/libhdf5_hl.lib" -DHDF5_INCLUDE_DIR="$LIB_DIR_REV/include" -DZLIB_INCLUDE_DIR="$LIB_DIR_REV/include" -DZLIB_LIBRARY="$LIB_DIR_REV/lib/zlib.lib" -DCMAKE_INCLUDE_PATH="$LIB_DIR_REV/include"
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## ecCodes
Configure and build with CMake:

```
cd "$TMP_DIR\eccodes"
mkdir bld
cd bld
copy "$PATCH_DIR\grib_lex.c" "$TMP_DIR\eccodes\src\grib_lex.c"
cmake .. -G"$VS_VER" -DCMAKE_INSTALL_PREFIX="$LIB_DIR" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF -DENABLE_JPG=ON -DENABLE_PYTHON=OFF -DENABLE_FORTRAN=OFF -DENABLE_ECCODES_THREADS=OFF -DCMAKE_PREFIX_PATH="$LIB_DIR" -DDISABLE_OS_CHECK=ON
cmake --build . --config release --target libs
copy "$TMP_DIR\eccodes\bld\lib\Release\eccodes.lib" "$LIB_DIR\lib\eccodes.lib"
copy "$TMP_DIR\eccodes\src\*.h" "$LIB_DIR\include\"
copy "$TMP_DIR\eccodes\bld\src\eccodes_version.h" "$LIB_DIR\include\"
Copy-Item "$TMP_DIR\eccodes\definitions" -Destination "$LIB_DIR\share\eccodes\definitions" -Recurse
```

## GDAL (only for desktop version)
Configure and build with Nmake:

```
cd "$TMP_DIR\gdal"
$LIB_DIR_REV=$LIB_DIR -replace '\\','/'
nmake -f makefile.vc MSVC_VER=$MSC_VER WIN64=$GDAL_WIN64 GDAL_HOME="$LIB_DIR" CURL_DIR="$LIB_DIR" CURL_INC="-I$LIB_DIR_REV/include" CURL_LIB="$LIB_DIR_REV/lib/libcurl.lib wsock32.lib wldap32.lib winmm.lib" CURL_CFLAGS=-DCURL_STATICLIB
nmake -f makefile.vc MSVC_VER=$MSC_VER WIN64=$GDAL_WIN64 GDAL_HOME="$LIB_DIR" CURL_DIR="$LIB_DIR" CURL_INC="-I$LIB_DIR_REV/include" CURL_LIB="$LIB_DIR_REV/lib/libcurl.lib wsock32.lib wldap32.lib winmm.lib" CURL_CFLAGS=-DCURL_STATICLIB install
nmake -f makefile.vc MSVC_VER=$MSC_VER WIN64=$GDAL_WIN64 GDAL_HOME="$LIB_DIR" CURL_DIR="$LIB_DIR" CURL_INC="-I$LIB_DIR_REV/include" CURL_LIB="$LIB_DIR_REV/lib/libcurl.lib wsock32.lib wldap32.lib winmm.lib" CURL_CFLAGS=-DCURL_STATICLIB devinstall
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
