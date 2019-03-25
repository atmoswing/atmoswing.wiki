# Configure / build #

To configure AtmoSwing, you'll need [CMake](http://www.cmake.org/), a cross-platform and open-source build system. It is available to download [here](http://www.cmake.org/cmake/resources/software.html), or from the Ubuntu repositories : 

```
sudo apt-get install cmake
```

or from the Fedora repositories : 

```
sudo yum install cmake
```

## Windows (example with Visual Studio) ##

You can use CMake with the GUI or from the command line interface.

### CMake - interactive mode ###

You'll need to specify:

* the targets to be built (Downscaler, Forecaster, Optimizer, or Viewer)
* the build type (CMAKE_BUILD_TYPE): Release
* the paths to the libraries (you might need to toggle into advanced mode)

### CMake - single command ###

You can also call cmake with the required options, for example (providing you installed the libraries under C:\projects\libs):

For the desktop version:

```
cmake -G "Visual Studio 15 2017 Win64" -DBUILD_FORECASTER=ON -DBUILD_OPTIMIZER=ON -DBUILD_DOWNSCALER=ON -DBUILD_VIEWER=ON -DCREATE_INSTALLER=ON -DUSE_GUI=ON -DGDAL_ROOT="C:\projects\libs" -DCMAKE_PREFIX_PATH="C:\projects\libs" -DwxWidgets_CONFIGURATION=mswu
```

For the server version:

```
cmake -G "Visual Studio 15 2017 Win64" -DBUILD_FORECASTER=ON -DBUILD_OPTIMIZER=ON -DBUILD_DOWNSCALER=ON -DBUILD_VIEWER=OFF -DCREATE_INSTALLER=ON -DUSE_GUI=OFF -DCMAKE_PREFIX_PATH="C:\projects\libs" -DwxWidgets_CONFIGURATION=baseu
```

### Build ###

You can build from the command line:

```
cmake --build . --config release
```

or by opening the generated Visual Studio solution (AtmoSwing.sln).

### Test ###

Start the tests with:

```
tests/atmoswing-tests
```


## Linux ##

In a terminal, go to the base directory of AtmoSwing. 

### CMake - interactive mode ###

You can use the interactive ccmake tool:

```
ccmake CMakeLists.txt
```

You'll need to specify:

* the targets to be built (Downscaler, Forecaster, Optimizer, or Viewer)
* the build type (CMAKE_BUILD_TYPE): Release
* the paths to the libraries (you might need to toggle [t] into advanced mode)

### CMake - single command ###

You can also call cmake with the required options, for example (providing you installed the libraries under $HOME/libs):

For the desktop version:

```
cmake CMakeLists.txt -DBUILD_OPTIMIZER=1 -DBUILD_FORECASTER=1 -DBUILD_DOWNSCALER=1 -DBUILD_VIEWER=1 -DCREATE_INSTALLER=OFF -DUSE_GUI=1 -DCMAKE_BUILD_TYPE=Release -DGDAL_ROOT=$HOME/libs -DCMAKE_PREFIX_PATH=$HOME/libs
```

For the server version:

```
cmake CMakeLists.txt -DBUILD_OPTIMIZER=1 -DBUILD_FORECASTER=1 -DBUILD_DOWNSCALER=1 -DBUILD_VIEWER=0 -DCREATE_INSTALLER=OFF -DUSE_GUI=0 -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=$HOME/libs
```

### Build ###

Run ```make``` (eventually with the option -j to specify the number of threads to use in parallel):

```
make -j4
```

If you chose with CMake to generate a Code::Blocks project, open the project in the Code::Blocks IDE and compile from the GUI.

### Test ###

Start the tests with:

```
tests/atmoswing-tests
```

### Install ###

Install with:

```
make install
```