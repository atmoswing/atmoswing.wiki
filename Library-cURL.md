cURL is a computer software project providing a library and command-line tool for transferring data using various protocols.

# General information #

License: [MIT/X derivate license](http://curl.haxx.se/docs/copyright.html)

Project url: [http://curl.haxx.se/libcurl/](http://curl.haxx.se/libcurl/)

Download url: [http://curl.haxx.se/download.html](http://curl.haxx.se/download.html)

Required version: 7.23.0 or above

Required target: release only

Comments: 

* We are interested in the library, not the command-line tool. However, both are usually build together.

# Windows #

## From the source code ##

1. In the VS Command Prompt, move into the directory winbuild
2. Compile: 

    * Windows 32-bit, Visual Studio 2015

        ```
        nmake /f Makefile.vc mode=dll VC=14 MACHINE=x86 DEBUG=no
        ```

    * Windows 64-bit, Visual Studio 2015 (VC=14)

        ```
        nmake /f Makefile.vc mode=dll VC=14 MACHINE=x64 DEBUG=no
        ```

3. The project is then built in the directory builds\libcurl-vc14-x(86/64)-release-dll-ipv6-sspi-winssl.


# Linux #

## Ubuntu (from the repos) ##

A version of the required libraries is available from the official Ubuntu repositories:

  ```
  sudo apt-get install libcurl3
  ```


## Fedora (from the repos) ##

A version of the required libraries is available from the official Fedora repositories:

  ```
  sudo yum install libcurl-devel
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

6. Check:

    ```
    make check
    ```

7. Install:

    ```
    make install
    ```