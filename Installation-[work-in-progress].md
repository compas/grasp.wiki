To install GRASP you will need at least a Fortran and MPI compiler, and either Make or CMake. For this tutorial, we shall stick to the open-source and freely available `gfortran` and `open-mpi` compilers.

## Mac
Before you do anything, make sure everything is up to date with `brew update`.  

1. Install gfortran with e.g. the [Homebrew](https://brew.sh/) package manager.  
`brew install gfortran`  
Check version with gfortran --version and optionally define an alias as you see fit e.g. with `alias gfortran=gfortran-11` in ~/bashrc.  

2. Install lapack and blas [optional, Mac OS typically comes with its own implementation].  
   `brew install lapack, openblas`  

3. Before installing OpenMPI, set the following environment variables in e.g. ~/.bashrc to match your gfortran version above  
   ```bash
   export HOMEBREW_CC=gcc-11
   export HOMEBREW_CXX=g++-11
   export HOMEBREW_FC=gfortran-11
   ```  
   Then run `source ~/.bashrc` or restart your terminal.  

4. Install open-mpi (-build-from-source is optional, takes up to an hour to compile).  
`brew install openmpi --build-from-source`  

   If you have a previous installation of open-mpi with brew, then rebuild and reinstall openmpi and its dependencies from source,  
   `brew reinstall openmpi --build-from-source`  

5. Define which Fortran compiler/version mpifort should link to in `/usr/local/Cellar/open-mpi/X.X.X/share/openmpi/mpifort-wrapper-data.txt`. Edit the compiler line to `compiler=gfortran-11`.