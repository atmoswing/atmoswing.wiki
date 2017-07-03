wxWidgets is a cross-platform GUI and tools library for GTK, MS Windows, and MacOS that uses native controls.

# General information #

License: [wxWindows License](http://opensource.org/licenses/wxwindows.php)

Project url: [http://www.wxwidgets.org](http://www.wxwidgets.org)

Download url: [http://www.wxwidgets.org/downloads/](http://www.wxwidgets.org/downloads/)

Required version: 2.9.3 or above

Required target: release & debug (if you intend to do debugging)

Comments: 

* Take care to download the correct archive (with Unix or DOS line endings according to your OS)
* If you want to compile for a desktop application (with GUI), you need to compile the whole wxWidget library; but if you aim a usage on a server, wxBase provide a lighter library without the GUI libraries.

# Windows #

## Desktop version ##

1. In the VS Command Prompt, move into the directory build/msw
2. Compile release 

    * for Windows 32:

        ```
        nmake -f makefile.vc MONOLITHIC=0 SHARED=0 USE_OPENGL=0 BUILD=release
        ```

    * for Windows 64:

        ```
        nmake -f makefile.vc MONOLITHIC=0 SHARED=0 USE_OPENGL=0 BUILD=release TARGET_CPU=AMD64
        ```

3. Compile debug

    * for Windows 32:

        ```
        nmake -f makefile.vc MONOLITHIC=0 SHARED=0 USE_OPENGL=0 BUILD=debug
        ```

    * for Windows 64:

        ```
        nmake -f makefile.vc MONOLITHIC=0 SHARED=0 USE_OPENGL=0 BUILD=debug TARGET_CPU=AMD64
        ```


## Server version with no display ##

It is important, when building AtmoSwing for a non-gui usage, to also build wxWidgets without GUI support (USE_GUI=0). When using the provided precompiled libraries, we took care that the CMake script picks up the correct version. 

1. In the VS Command Prompt, move into the directory build/msw
2. Compile release 

    * for Windows 32:

        ```
        nmake -f makefile.vc MONOLITHIC=0 SHARED=0 USE_OPENGL=0 BUILD=release USE_GUI=0
        ```

    * for Windows 64:

        ```
        nmake -f makefile.vc MONOLITHIC=0 SHARED=0 USE_OPENGL=0 BUILD=release TARGET_CPU=AMD64 USE_GUI=0
        ```

2. Compile debug

    * for Windows 32:

        ```
        nmake -f makefile.vc MONOLITHIC=0 SHARED=0 USE_OPENGL=0 BUILD=debug USE_GUI=0
        ```

    * for Windows 64:

        ```
        nmake -f makefile.vc MONOLITHIC=0 SHARED=0 USE_OPENGL=0 BUILD=debug TARGET_CPU=AMD64 USE_GUI=0
        ```

# Linux #

## Ubuntu (desktop version) ##

1. Before compiling wxWidgets, you need to have build-essential and gnome-devel installed:

    ```
    sudo apt-get install build-essential gnome-devel
    ```

2. In a terminal, move into the library main directory

3. Create a directory named for example gtk-build:

    ```
    mkdir gtk-build
    ```

4. Move into this new directory:

    ```
    cd gtk-build
    ```

5. Configure (set --enable-debug if you want to debug): 

    ```
    ../configure --enable-unicode --disable-monolithic --disable-shared --disable-debug --prefix=/home/<username>/.local 
    ```

6. Build:

    ```
    make
    ```

7. Install:

    ```
    make install
    ```

8. Test install (should display the wxWidgets version number):

    ```
    wx-config --version
    ```


## Fedora (desktop version) ##

1. Before compiling wxWidgets, you need to have the development tools installed:

    ```
    sudo yum groupinstall 'Development Tools'
    ```

    ```
    sudo yum install gcc-c++ gtk2-devel gtk2-engines
    ```

2. In a terminal, move into the library main directory

3. Create a directory named for example gtk-build:

    ```
    mkdir gtk-build
    ```

4. Move into this new directory:

    ```
    cd gtk-build
    ```

5. Configure (set --enable-debug if you want to debug): 

    ```
    ../configure --enable-unicode --disable-monolithic --disable-shared --disable-debug --prefix=/home/<username>/.local 
    ```

6. Build:

    ```
    make
    ```

7. Install:

    ```
    make install
    ```


## Other Linux (server version with no display) ##

1. In a terminal, move into the library main directory

2. Create a directory named for example wxbase-build:

    ```
    mkdir wxbase-build
    ```

3. Move into this new directory:

    ```
    cd wxbase-build
    ```

4. Configure (set --enable-debug if you want to debug): 

    ```
    ../configure --enable-unicode --disable-monolithic --disable-shared --disable-debug --disable-gui --prefix=/home/<username>/.local 
    ```

5. Build:

    ```
    make
    ```

6. Install:

    ```
    make install
    ```