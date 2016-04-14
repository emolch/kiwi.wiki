# Kiwi Compilation and Installation Guide

The Kiwi codes have so far been compiled on Linux and Mac OS X, but it should be possible to compile them on any UNIX system, where HDF5 and FFTW3 are available. 

## Prerequisites

Short story: you need a Fortran 95 compiler, HDF5, FFTW and libmseed. If you are lucky, you may find all except for the libmseed through your systems package manager. E.g. on Ubuntu  you could install:

```sh
   sudo apt-get install gfortran libhdf5-serial-dev libfftw3-dev
```

### Details, if you have to install some of the packages manually

* **A Fortran 95 compiler** -- Most testing has been done with gfortran, g95, and ifort. The compiler must support allocatable derived type components, which is a Fortran 2003 feature. (Most Fortran 95 compilers support this however.)

* **[HDF5](http://www.hdfgroup.org/HDF5/)** -- The Fortran bindings to HDF5 have to be compiled with the same compiler, as is used to compile the Kiwi tools. Sorry, this is a Fortran95 problem: .mod files are compiler specific. Usually something like the following succeeds, with the more recent versions of HDF5: 
```sh
FC=g95 ./configure --enable-fortran --prefix=/somewhere/hdf5-g95
make
make install

# and if you want a second installation using a different compiler:

FC=ifort ./configure --enable-fortran --prefix=/somewhere/hdf5-ifort
make clean
make 
make install
```

* **[FFTW3](http://www.fftw.org/)** -- The packages provided through the systems package manager will usually do fine (only Fortran77 is involved), but you have to install the headers as well as the libraries, so, for example on a Debian-based Linux system, you would install the packages fftw3 and fftw3-dev. 

* **[libmseed](http://www.iris.edu/software/libraries/)** -- The simplest approach is to compile libmseed with `make gcc` and then copy all its header files (`*.h`) to `/usr/local/include` and `libmseed.a` to `/usr/local/lib`. Check, that the environment variables `$LIBRARY_PATH` and `$C_INCLUDE_PATH` contain `/usr/local/lib` and `/usr/local/include`, respectively.

* **[SAC](http://www.iris.edu/manuals/sac/SAC_Home_Main.html)** -- If you want to read and write SAC files from the Kiwi Tools, you must make the linker find the sacio library. It can be found in the lib subdirectory of where you installed SAC. For example on Linux, it is named sacio.a, but like this, -lsacio won't work. Simply rename it to libsacio.a and adjust `$LIBRARY_PATH` to make the linker happy (or edit the Makefile). Most people don't need SAC IO. If you are one of those, just link the Kiwi Tools against the dummy_sacio library which is included in the Kiwi source code.

## Getting the Kiwi Tools

The simplest way of downloading the Kiwi Tools is by using Git:

```sh
cd ~/src/   # or wherever you keep your source packages
git clone git://github.com/emolch/kiwi.git kiwi
```
## Compiling the Kiwi core codes

1. `cd` into the kiwi directory.
2. Copy `Makefile.local.example` to `Makefile.local`. This file is included by the main `Makefile`. 
3. Edit `Makefile.local` to your needs. Check compiler settings, HDF5 library paths and install prefix. 
4. Run `make`. If all goes well, everything will be built.
5. Optionally run `make check`. This will run the test programs again. Each test will report 'OK' if it passes. 
6. Run `make install` or `sudo make install`, whatever is apropriate for your setup.

## Installing the Kiwi Python modules

```sh
# in the kiwi source directory:
cd python
sudo python setup.py install
```

Depending on what modules you want to be able to use, you may need some or all of the following additional packages:

 * [Pyrocko](http://github.com/emolch/pyrocko/)
 * [NumPy](http://numpy.scipy.org/)
 * [SciPy](http://www.scipy.org/)
 * [rdseed](http://www.iris.edu/manuals/rdseed.htm)
 * [GMT](http://gmt.soest.hawaii.edu/)
 * [gmtpy](http://github.com/emolch/gmtpy/)
 * [python-progressbar](http://pypi.python.org/pypi/progressbar/)
 * [Cheetah](http://www.cheetahtemplate.org)
 * [convert](http://www.imagemagick.org)


If you want to use the source model viewer:

 * [VTK](http://www.vtk.org/VTK) with Python bindings
 * [Qt4](http://trolltech.com/products)
 * [PyQt4](http://wiki.python.org/moin/PyQt4)


## Troubleshooting and FAQ:




**Error:** After successful installation i try to run codes like kiwi tools or kiwi tools based codes and i get a error similar to:

'module not found'

**Solution:** You are using the master branch of pyrocko, for the kiwi tools to run you need the parengine branch. 

sudo git checkout origin/parengine             
sudo git pull                               
sudo python setup.py install


**Error:** Pyrocko is not compiling but i did follow the instructions. The error looks something like: 
       
  /usr/local/include/libmseed.h:628:6: error: unknown type name ‘off_t’  


**Solution:** 

in the file /usr/local/include/lmplatform.h in line 58 (in the '#if
defined(__linux__)... section), add a line

  #include <sys/types.h>



