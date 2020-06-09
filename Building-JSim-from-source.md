# Introduction
An overview of the structure of the JSim source code base, and how to build JSim from that source code. This page describes how JSim source code is structured, and how to build a JSim binary distribution from that source code. There are minor differences in the build procedure depending upon which method of source code access you use, which are noted in this document. Use of JSim source code must be in accordance with the file license.html found in the distribution root directory.

# Source distribution overview:
*   README - read this first
*   license.html - JSim licensing agreement, read before use
*   JSim/ - JSim's java and non-java source code
*   home/ - $JSIMHOME for source builds
*   build/ - build, test and distribution scripts
*   linux/ - linux OS specific directory
*   macos/ - Macintosh OS X specific directory
*   win64/ - Windows OS specific directory
*   unix/ - Common material for Unix-based OS'es (Linux & MacOS)
*   third/ - misc 3rd party contributions to JSim
*   fpack/ - JSim Fortran package of XSIM-compatible models
*   verify/ - verification suite

Building on the following platforms:
* [Building JSim on linux](https://github.com/NSR-Physiome/JSim/wiki/Building-JSim-from-source#building-jsim-on-linux)
* [Building JSim on MacOS](https://github.com/NSR-Physiome/JSim/wiki/Building-JSim-from-source#building-jsim-on-apple-macos)
* [Building JSim on MS Windows](https://github.com/NSR-Physiome/JSim/wiki/Building-JSim-from-source#building-jsim-on-ms-windows)

[Creating JSim binaries.](https://github.com/NSR-Physiome/JSim/wiki/Building-JSim-from-source#creating-jsim-binary-distribution)

Testing your JSim build: [The JSim verification suite.](https://github.com/NSR-Physiome/JSim/wiki/Building-JSim-from-source#running-the-jsim-verify-suite)

# Building JSim on linux
1.  Perform the following in a Bash shell.
2.  Create a new directory and unpack/download the source distribution .zip file or this git project. Set environment variable JSIMSRC to this directory.
3.  Set your PATH to include $JSIMSRC/build.
4.  Install the Oracle Java SDK (or OpenJava JDK) version 1.8 on your system. Set environment variable JSIMSDK its location. For example: /usr/local/jdk.
5.  Install gcc and gfortran version 4 on your system and edit $JSIMSRC/home/lib/Makefile.global.linux to match the appropriate locations. The distributed version of this file currently targets currently 64-bit EL5. Comments in the file allow modification for other linux versions, including a mix of 32 and 64 bit EL6. Uncommment and comment this file to match your particular machine.
6.  Download a copy of the extra libraries (third party libraries and dependencies):
      *  wget -r -np http://www.physiome.org/jsim/download/jsimauxlib/ver#/linux
      *  mv www.physiome.org/jsim/download/jsimauxlib/ver# $JSIMSRC/jsimauxlib
      *  rm -r -f www.physiome.org/
      *  Set the environment variable JSIMAUXLIB=$JSIMSRC/jsimauxlib
    JSIMAUXLIB contains libsbml native libraries and redistributable JREs for each architecture. The libsbml library is specific to the jar file used in the source distribution, and other versions will not work.
7.  Build JSim entirely with the command jsbuild.all. If you are modifying JSim, examine this script to find short ways of building limited parts of JSim. This will save you a lot of time because the entire build takes a long time.
8.  You should now be able to launch your new built JSim GUI with jsim.db, or the JSim batch interface with jsbatch.db.



# Building JSim on Apple MacOS
Building JSim on MacOS is largely similar to building on Linux. These instructions pertain to MacOS High Sierra (10.13.x)

1.  Install Xcode from the App store. Specifically, install the Xcode Command line tools. JSim needs the gcc/c++ compiler to build native code.
2.  JSim also requires gfortran for some of the fortran based native code. A gfortran installer can be found on this site ([MacOS gfortran binaries](https://github.com/fxcoudert/gfortran-for-macOS/releases)). Version 6.3 for MacOS 10.12 was compatible with MacOS 10.13.6. More information on gfortran can be found here [gnu gfortran](http://gcc.gnu.org/fortran/).
3.  Open the MacOS Terminal application and perform the following in a Bash shell.
4.  Use ‘cd’ and ‘ls’ commands to navigate to a chosen location. Then ‘mkdir’ to create a directory. Unpack the source distribution .zip file, or cloned Github JSim repo into it.
5.  Set environment variable $JSIMSRC to JSim's SRC2.0 folder within the JSim installation.
    * This link provides a helpful explanation about setting environment variables ([MacOS enviro variables](https://medium.com/@himanshuagarwal1395/setting-up-environment-variables-in-macos-sierra-f5978369b255)). Use terminal command ‘cd ‘ to ensure you are in the top folder before following these steps:
    * Briefly, the terminal commands outlined in the link above are:
        (1) nano .bash_profile: this will open a text editing document
        (2) in the text editor add the line: 'export JSIMSRC= folder path'. Where 'folder path' ends in the SRC2.0 file.
        Ensure that there are no spaces between the variable name and folder path. Example: 'export JSIMSRC=/Users/Name/JSim/SRC2.0'
        Use cmd + x to exit .bash_profile (if using nano). Make sure to save the file by following prompts
6.  Set your $PATH to include $JSIMSRC/build (location of JSim build scripts).

    This can also be done in the .bash_profile file using command: 'export PATH=$PATH:$JSIMSRC/build'
    Make sure to include the '$PATH:' . Otherwise other files in the $PATH will be overridden.

7.  Confirm Oracle Java SDK 1.8 is already installed on MacIntosh. To check if installed use terminal command: 'echo $JAVA_HOME'. Set JSIMSDK to java home ( 'export JSIMSDK=$JAVA_HOME' ).

8.  Confirm gcc and gfortran are on your system and edit $JSIMSRC/home/lib/Makefile.global.macos to match the appropriate location for the compilers and fortran libraries.
    * For gcc 6.3.0, this involved changing the FLIB extension: x86_64-apple-darwin14 was modified to x86_64-apple-darwin16.
    * libgfortranbegin.a is no longer a file in gcc 6.3.0, so the 'FBEGLIB = ' line can be commented out without linker errors.

9. Download a copy of the extra libraries:
   * wget -r -np http://www.physiome.org/jsim/download/jsimauxlib/ver#/macos
   * Where ver# is current JSim version number (example: 2.07)
   * mv www.physiome.org/jsim/download/jsimauxlib/ver# $JSIMSRC/jsimauxlib
   * rm -r -f www.physiome.org/
   * Set the environment variable JSIMAUXLIB=$JSIMSRC/jsimauxlib

JSIMAUXLIB contains libsbml native libraries for each architecture. The libsbml library is specific to the jar file used in the source distribution, and other versions will not work.

10.  Build JSim entirely with the command jsbuild.all. If you are modifying JSim, examine this script to find short ways of building limited parts of JSim. This will save you a lot of time because the entire build takes a long time.

11.  JSim versions 2.03 and above support or Intel-based MacIntoshes. The script jsbuild.fat, used in 2.02 and below, is no longer in use.

12.  You should now be able to launch your new built JSim GUI with jsim.db, or the JSim batch interface with jsbatch.db.

# Building JSim on MS Windows

JSim's Windows build requires assistance from a helper Linux or MacIntosh workstation to build JSim Java code. Only Windows native code is built on Windows itself.

1.  Build JSim from source on your helper workstation, following the above instructions, with one change: the auxilliary libraries to be downloaded need to be the native windows versions, not ones for linux. If you are building on an NSR system, the above instructions need not be changed at all, as versions for all systems exist in /NSRware/jsimauxlib/. If you are not on an NSR system, download the win32 versions with the following commands:
       * wget -r -np http://www.physiome.org/jsim/download/jsimauxlib/ver#/win32
       * Where ver# is current JSim version number (example: 2.07)
       * mkdir -p $JSIMSRC/jsimauxlib
       * mv www.physiome.org/jsim/download/jsimauxlib/ver#/win64 $JSIMSRC/jsimauxlib/
       * rm -r -f www.physiome.org/
       * Set the environment variable JSIMAUXLIB=$JSIMSRC/jsimauxlib
    JSIMAUXLIB contains libsbml native libraries and redistributable JREs for each architecture. The libsbml library is specific to the jar file used in the source distribution, and other versions will not work.

2.  On your helper workstation, run jsdist.srcaux. This will create $JSIMSRC/dist/JSim_srcaux_2_??.zip.

3.  On your Windows workstation, install Cygwin (a Unix-like environment for Windows). Make sure sh, make and ldd are a part of the installation.

4.  Install Mingw versions of gcc 4.x and gfortran 4.x (http://www.mingw.org/). Do not use the Cygwin compilers since we need to generate libraries that depend only on MS Windows libraries.

5.  Perform the following operations in a Cygwin bash shell:
   * Create a new directory and unzip the srcaux .zip file from above in it. Set the environment variable JSIMSRC to this directory.
   * Edit $JSIMSRC/home/lib/Makefile.global.win64 to match the appropriate locations of gcc and gfortran (installed above) on your system.

6. Set your PATH variable to include $JSIMSRC/build.

7. Set the environment variables:
``  JSIMAUXLIB=$JSIMSRC/auxlib
``  JSIMJARDIR=$JSIMAUXLIB
``  JSIMSDK=$JSIMAUXLIB/jre

8. Build JSim native libraries with jsbuild.native. Do not run jsbuild.all like on other systems above. jsbuild.all does not work properly on Windows.

9. You should now be able to launch your new built JSim GUI from Cygwin with jsim.db, or the JSim batch interface with jsbatch.db. (jsim.bat and jsbatch.bat will also work from a Windows command-line, or by double-clicking.)

# Creating JSim Binary distribution
Binary distribution may be created for all 3 supported platforms (Windows, MacIntosh, Linux) from either a Linux or MacIntosh workstation.

1.  Build JSim from source on your Linux or MacIntosh workstation.
2.  If you wish to build binary distributions for other platforms as well, build on those platforms and copy the architecture-specific files to $JSIMSRC/native.
3.  Run jsdist.bin ARCH, where ARCH is one of linux, macos, or win32. The resulting .zip archive will be created in $JSIMSRC/dist.
4.  Install your newly created .zip archive using the standard installation instructions for the target machine.



# Running the JSim verify suite
$JSIMSRC/verify contains various regression tests of JSim computational functionality. These regressions tests are fairly exact for Linux builds, and somewhat less exact for other architectures. The fpack, xsim and xfunc tests are not currently supported under Windows. Run the suite as follows:

Perform the following in a Bash shell.
1.  run ". jsverify.env DIST" where DIST is either "src" for the JSim source build or a home directory for a JSim binary distribution.
2.  cd $JSIMSRC/verify
3.  Execute "runall [SWITCHES] [DIRS]" where DIRS is a list of subdirectories to verify. If DIRS is empty, all subdirectories are verified. If DIRS is the special value "win64" (which is not a subdirectory), all subdirectories except fpack, xfunc and xsim are verified.
4.  The results of runall are saved in "log" and echoed to the screen. Examine the runall script for further details.
