# Kiwi Compilation and Installation Guide

The Kiwi codes have so far been compiled on Linux and Mac OS X, but it should be possible to compile them on any UNIX system, where HDF5 and FFTW3 are available. 

## Prerequisites

* **A Fortran 95 compiler** -- Most testing has been done with gfortran and g95. From time to time I do some testing with ifort. The compiler must support allocatable derived type components, which is a Fortran 2003 feature. (Most Fortran 95 compilers support this however.) 