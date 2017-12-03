# Visual studio

## Zlib
Configure and compile with CMake:

```
cmake .. -G"Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX="<lib-directory>\zlib"
cmake --build . --config release
cmake --build . --config release --target INSTALL
```

## HDF5
Configure and compile with CMake:

```
cmake .. -G"Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX="<lib-directory>\hdf5" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF -DBUILD_TESTING=OFF -DHDF5_BUILD_TOOLS=OFF -DHDF5_ENABLE_Z_LIB_SUPPORT=ON -DZLIB_LIBRARIES="<lib-directory>/zlib/lib/zlib.lib" -DZLIB_INCLUDE_DIRS="<lib-directory>/zlib/include"
  cmake --build . --config release
  cmake --build . --config release --target INSTALL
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
