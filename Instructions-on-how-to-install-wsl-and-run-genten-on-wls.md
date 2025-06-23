## Installing windows subsystem for linux
Step 1: Installing wsl https://learn.microsoft.com/en-us/windows/wsl/install
  * Open the terminal as an Administrator
  * Enter the following comand : wsl --install
  
 Step 2: Checking if wsl is installed and installing distribution
  * Run wsl -l -v to check which wsl version you are running
  * Run the following command : wsl --list --online to see available distribution
  * Run wsl.exe --install <DistributionName> to install the distribution
  
 Step 3: Launch wsl
  * Before launching wsl, go to windows features on or off
  * Select "Virtual Machine Platform" check box
  * Select "Windows Subsystem for Linux" check box
  * Then launch wsl
  
 Step 4: Installing libraries
  * Once wsl launched, package installation can be done using the following command: sudo apt install <package name>
  * Install cmake https://cmake.org/download/
  * Install gnu compiler https://gcc.gnu.org/git.html
  * Install Open-blas   http://www.openmathlib.org/OpenBLAS/docs/install/
  * Install gfortran compiler (I came across this while executing genten, the execution stopped because gfortran wasn't installed.)
  * Command to install all the packages listed above: `apt install cmake gcc gfortran libopenblas-dev`
  
  
 Step 5: Building GenTen
  * Clone the github repo git clone https://github.com/sandialabs/GenTen.git
  * Set your directory structure in the following manner:
  '''
	top-level
	| -- genten
	     | -- genten
		  | -- tpls
		       | -- kokkos
	     | -- build
		  | -- opt_gnu_openmp
'''
  * with top-level being your home directory
  * Use the follwing script (in top-level/genten/genten/build/opt_gnu_openmp) to build the code with CMake:
  '''
  	#!/bin/bash

	rm -f CMakeCache.txt;
	rm -rf CMakeFiles

	EXTRA_ARGS=$@

	cmake \
	 -D CMAKE_CXX_COMPILER=g++ \
	 -D CMAKE_C_COMPILER=gcc \
	 -D Kokkos_ENABLE_OPENMP=ON \
	 -D Kokkos_ARCH_SKX=ON \
	 ${EXTRA_ARGS} \
	 ../../GenTen
'''
  * Run the command above inside the `opt_gnu_openmp` folder  
 Step 6: Running GenTen
  * Follow the instructions as indicated in the github's repository. Here the link to the github's repo:[GenTen repository](https://github.com/sandialabs/GenTen#using-genten)
  