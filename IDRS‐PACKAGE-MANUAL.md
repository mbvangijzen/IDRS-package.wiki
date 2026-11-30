# Using the package
## Installation
First make a clone of the package on your local machine. The directories with examples contain makefiles. Modify the makefiles to have them call the correct compiler. The package requires a Fortran compiler that supports the 2018 standard. It has been tested with gfortran and with the intel-compilers ifort and ifx. The latter two compilers have built-in support for co-arrays. The gfortran compiler with the option coarray=single allows you to correctly compile the package but does not enable parallelization. Parallelization can be enabled using an opencoarrays library, which can be downloaded from http://www.opencoarrays.org. The package has been tested with the opencoarrays libraries for Linux and for macOS. Graphical output can be obtained using gnuplot, which can be downloaded from https://gnuplot.sourceforge.net. 
Note that the opencoarrays library and gnuplot extend the functionality of the package, but they are not required. In fact, no external packages, programs, or libraries are required other than a Fortran compiler that supports the 2018 standard.

# Directory structure
Downloading the package on your computer will create the following directory structure: 

> IDRS root directory

> > MODULES The source code that forms the algorithmic heart of the package. 

> > > IDRS Contains the source code of the IDR(s) algorithms.

> > > INTERFACE Contains a general interface module to pass command line parameters

> > > PP_IDRS Contains a module with wrapper routines that combine preconditioners and solvers

> > > PP_MATRIX Contains modules for the preconditioners and matrix-vector products

> > EXAMPLES The set of examples to test the algorithms.

> > > MATRIX_MARKET test problems in matrix-market format

> > > DATA needed by some test problems

> > > OCEAN_DATA for ocean problems Sag and Stommel in matrix-market format

> > > WEDGE_DATA for Helmholtz problem Wedge

> > > RANDOM dense random test problems

> > > STENCIL test problems that use stencil-based matrix-vector multiplication 

> > > TOEPLITZ test problems with Toeplitz matrices

> > > TOP finite elements topology optimization test problems


## Modules
# Interface
# Examples

## Overview of the examples> 