The Proteus build process is now integrated with HashDist for simpler isolated installations.

You will need the following software installed:

* a complete compiler set, with access to C, C++, and Fortran compilers
* Git
* Python
* Make

These should all be available from your system package manager if you are on Linux, or from the [XCode Command-line Tools](http://railsapps.github.io/xcode-command-line-tools.html) on OS X.

By default, the Proteus installation process will use profile files that download and build isolated versions of MPI, Python, PETSc.  It is highly recommended that you keep this default configuration!  If for some reason you need to customize your build further (for example, you are building on a shared-resource cluster or supercomputer), please email the Proteus developers or consult the Proteus Makefile and HashStack2 profile files.

Issue the following command to obtain a copy of the Proteus development repository:

```{bash}
git clone git@github.com:erdc-cm/proteus.git
# or git clone https://github.com/erdc-cm/proteus.git for HTTPS or unauthenticated access
```

Then, unless you are building on an supercomputer, do

```{bash}
cd proteus
make 
make check
```

If you are building on a supercomputer, then before you run the above, also set the PROTEUS_ARCH environment variable. For example, on garnet.erdc.hpc.mil, do:

```{bash}
export PROTEUS_ARCH='garnet.gnu'
This will install proteus and the various packages it depends on in 
`proteus/{linux2,darwin}`

where the `{linux2,darwin}` directory will depend on the platform you are on.

For extension modules like `proteus-mprans`, you need to set
the `PROTEUS` and `PROTEUS_PREFIX` variables to point to the installed version of proteus.
For example under csh

```tcsh
setenv PROTEUS ${HOME}/proteus #or wherever you put it
setenv PROTEUS_PREFIX ${PROTEUS}/${PROTEUS_ARCH}
```

where `PROTEUS_ARCH` is the architecture-dependent directory where the code is installed.
