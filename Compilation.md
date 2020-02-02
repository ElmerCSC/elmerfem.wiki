# Compilation

Here you can find step by step instructions how to download and compile the
development version of Elmer.

## Linux/*NIX
1. You need the following packages installed:
    1. a compiler suite providing C,C++ and Fortran 95 compiler (e.g. GNU gcc, g++, gfortran)
    1. cmake for building the project
    1. optimally, one provides a fast installation of BLAS and Lapack (e.g., MKL, or OpenBlas)
    1. a MPI (e.g., OpenMPI) library is needed to enable parallel MPI runs
    1. optionally, solver libraries (need version with headers), such as MUMPS and Hypre can be added 

1. Retrieve the source and unpack it. Here we clone the whole repository:

   ```bash
   $ git clone https://www.github.com/ElmerCSC/elmerfem
   ```

1.    Create build directory
   ```bash
   $ mkdir elmer-build
   ```
   Elmer compilation system is built upon [CMake](https://cmake.org) which
   utilizes out of source builds strongly.

1. Create *pre-cache* file, and save it as, f.ex, `elmer-opts.cmake`
   for CMake which contains something like this:

   ```cmake
   SET(CMAKE_INSTALL_PREFIX "$ENV{PWD}/../elmer-install" CACHE PATH "")
   SET(CMAKE_C_COMPILER "gcc" CACHE STRING "")
   SET(CMAKE_CXX_COMPILER "g++" CACHE STRING "")
   SET(CMAKE_Fortran_COMPILER "gfortran" CACHE STRING "")
   ```
   In a pre-cache file the user can choose the installation directory for Elmer as well by modifying variable the `CMAKE_INSTALL_PREFIX` to change the default installation path (`/usr/local/elmer`).
   In order to enable MPI (parallel runs) in Elmer, one should include the following line
   ```cmake
   SET(WITH_MPI TRUE CACHE BOOL "")
   ```
   and to enable threading (including SIMD)
   ```cmake
   SET(WITH_OpenMP TRUE CACHE BOOL "")
   ```
   One might also include the lately introduced interface to Lua
   ```cmake
   SET(WITH_LUA  TRUE  CACHE BOOL "") 
   ```
   

1. Generate build scripts
   ```bash
   $ cd elmer-build
   $ cmake -C ../elmer-opts.cmake ../elmerfem
   ```

   The `cmake` tool will now inform if any libraries are missing.
   The build configuration can be further edited using e.g. `ccmake` tool
   or `cmake-gui` application.

1. Build and install
   ```bash
   $ make -jN install
   ```
   Where `N` is the number of threads to be used.

1. Set environment variable `ELMER_HOME` point to installation directory and
   add `$ELMER_HOME/bin` to `PATH`.
