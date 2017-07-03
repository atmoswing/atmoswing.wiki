Proj.4 is a library for performing conversions between cartographic projections.

# General information #

License: [MIT](http://opensource.org/licenses/MIT)

Project url: [http://trac.osgeo.org/proj/](http://trac.osgeo.org/proj/)

Download url: [http://trac.osgeo.org/proj/](http://trac.osgeo.org/proj/)

Required version: 4.8.0 or above

Required target: release only

# Windows #

## From the source code ##

1. Edit nmake.opt and modify:
    * INSTDIR (Directory tree where PROJ will be installed)
2. In the VS Command Prompt, move into the library directory
3. Compile:

    ```
    nmake /f makefile.vc
    ```

3. Install:

    ```
    nmake /f makefile.vc install-all
    ```



# Linux #

## Ubuntu (from the repos) ##


A version of the required libraries is available from the official Ubuntu repositories:

  ```
  sudo apt-get install libproj-dev
  ```


## Fedora (from the repos) ##


A version of the required libraries is available from the official Fedora repositories:

  ```
  sudo yum install proj-devel
  ```


## Other Linux (from the source code) ##

1. Download the source code.
2. Extract the files.
3. In a terminal, go to the main directory
4. Configure:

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
