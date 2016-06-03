# CPL library overview

Below is a very brief overview of CPL library, please see the [official website](http://www.cpl-library.org/) for documentation, tutorial and further information.

The CPL library software is the result of years of research into coupled simulation of fluids.
The software aims to remove the barrier to entry for new researchers in coupled simulation by providing a minimal set of functions which setup and exchange data between two codes.
The software is open-source and compiled as a shared library (unix based systems only at the moment). 
This can then be linked to any code (open or closed source) by writing custom sockets to package and utilise the exchanged data. 
In the future, CPL library will be provided with a number of pre-packaged computational fluid dynamics (CFD) and molecular dynamics (MD) codes.


The core code of CPL library is complete and available to download.
This is written in Fortran with a C/C++ wrapper and is not expected to change much from its current form.
The CFD and MD code are assumed to be massively parallel, running on a number of processors communicating through the message passing interface (MPI).
The supported setup is a domain decomposition, with MD near the wall and CFD further away.

![](http://www.cpl-library.org/images/CPL_setup.png)

Currently this is the only case which is officially supported.
In addition, the topological mapping assumes there is always at least one CFD processor to each MD and that processor boundaries align between the two codes (i.e. 2 CFD and 3 MD would not be supported).
This setup is general enough to support, as a special case, complete overlap between the two codes.

![](http://www.cpl-library.org/images/CPL_setup_overlap.png)

Despite this limitation, the design of the coupling software means that more complex cases, (e.g. non-uniform grids, multiple MD or CFD domains) can be accommodated by simply changing the mapping module of the coupler.

The project is currently under active development with a new team member ([Edu](https://www.researchgate.net/profile/Eduardo_Ramos_Fernandez)).
The current project plan is as follows:

* Generalise the build system (a complex problem as this requires support for MPI, fortran and C/C++ mixed build on a range of systems).
* Develop an object oriented python wrapper.
* Develop a unit testing framework for all functions as well as a complete set of coupled tests.
* Setup a continuous integration testing system.
* Provide a minimal example in the form of a trivial MD and CFD code.
* Supply sockets for an open source MD and CFD code with complete instructions on how to run a coupled case.

If you would like to discuss development of coupled simulation for a particular code or application, please get in touch.