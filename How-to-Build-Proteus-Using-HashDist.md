While Proteus is a python package, it has an extensive set of dependencies (the software "stack"), which we manage with a tool called [Hashdist](https://github.com/hashdist/hashdist). You will need the following software installed to build the stack.

* A complete compiler set: C, C++, and Fortran
* Git
* Python
* Make

These should all be available from your system package manager if you are on Linux, or from the [XCode Command-line Tools](http://railsapps.github.io/xcode-command-line-tools.html) on OS X.

By default, the Proteus installation process will use profile files that download and build isolated versions of MPI, Python, PETSc.  It is highly recommended that you keep this default configuration!  If for some reason you need to customize your build further (for example, you are building on a shared-resource cluster or supercomputer), please email the Proteus developers or consult the Proteus Makefile and HashStack profile files.

## Obtaining Proteus

Issue the following command to obtain a copy of the Proteus development repository:

```{bash}
git clone git@github.com:erdc-cm/proteus.git
# or git clone https://github.com/erdc-cm/proteus.git for HTTPS or unauthenticated access
```

### Installing on OS X and Linux

The Proteus developers regularly test master against OS X and Linux before issuing commits, so it is safe to just use the latest commit to the master branch.  

```{bash}
cd proteus
make develop
make test
```

### Installing the Jupyter notebook environment

For convenience, there is a makefile target that installs the jupyter notebook and many additional tools, such as ipython widgets and parallel support:

```
make jupyter
```

### Updating to the stack and HashDist commits

Occasionally it is necessary to update your stack. Each commit of Proteus references a specific commit of the stack, which is stored in .hashstack_default as well as a commit of the HashDist tool in .hashdist_default. You only need to sync your build with these versions if you are getting errors building or running proteus resulting from API changes in the stack. To update to these default commits do

```
make default_stack
```

### Installing on Cygwin

We don't test as regularly on Cygwin.  It is usually safe to just use master, but we also maintain a more stable branch updated only after being tested on Cygwin:

```{bash}
cd proteus
git checkout stable/cygwin
make develop
make test
```

#### Updating Cygwin

We've introduced experimental support in Cygwin for automatically updating your Proteus install to the latest stable branch.

```{bash}
make update
```

You may have problems in updating hashdist due to a stale `stable` branch.  You can fix this with the following command:

```{bash}
cd hashdist
git remote prune origin
```

### Installing on the Garnet supercomputer

It is also difficult to test our builds regularly on Garnet, so we recommend using the branch specifically designed for tracking stable builds on Garnet:

```{bash}
cd proteus
git checkout stable/garnet
export PROTEUS_ARCH='garnet.gnu'
make develop
```

In an interactive batch job (i.e. a compute node) you can do

```
make test
```

Note that on Garnet you will need to manually update your branches.

### Installing on the Stampede supercomputer

```{bash}
cd proteus
export PROTEUS_ARCH='stampede.gnu'
make develop 
make test
```

To run Proteus after installation, you must load some modules and set up your environment properly:
```{bash}
module purge
module load TACC
module swap intel gcc
export PATH=${PATH_TO_PROTEUS}/stampede.gnu/bin:${PATH}
export LD_LIBRARY_PATH=${PATH_TO_PROTEUS}/stampede.gnu/lib:${LD_LIBRARY_PATH}
```

## Proteus extensions

We are in the process of transitioning proteus extensions away from requiring environment variables.  However, the below advice should still work in the meantime.

For extensions such as `proteus-mprans`, you need to set
the `PROTEUS` and `PROTEUS_PREFIX` variables to point to the installed version of proteus.
For example under csh

```tcsh
setenv PROTEUS ${HOME}/proteus #or wherever you put it
setenv PROTEUS_PREFIX ${PROTEUS}/${PROTEUS_ARCH}
```

where `PROTEUS_ARCH` is the architecture-dependent directory where the code is installed.
