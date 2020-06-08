# Introduction
This page describes how JSim source code is structured, and how to build a JSim binary distribution from that source code. There are minor differences in the build procedure depending upon which method of source code access you use, which are noted in this document. Use of JSim source code must be in accordance with the file license.html found in the distribution root directory.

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

# Building JSim on linux
1.  Perform the following in a Bash shell.
2.  Create a new directory and unpack the source distribution .zip file, or NSR CVS checkout into it. Set environment variable JSIMSRC to this directory.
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

# Building JSim on MS Windows
