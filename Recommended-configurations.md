# Recommended configurations on various systems

Updated 13 Sep 2011

To use these, set `PROTEUS` to the root of your source tree and `PROTEUS_ARCH_OLD` to one of the environments below that most closely fits your system. Copy that file and edit it to set a new value for `PROTEUS_ARCH` (e.g. export PROTEUS_ARCH=my_new_arch` as well as to match your shell (e.g. switch export to setenv for bash to csh, etc.). Then make a new configuration. For example:

`export PROTEUS=${HOME}/proteus`
`cp ${PROTEUS}/envConfig/linux.bash ${PROTEUS}/envConfig/linux-centos.bash`
`emacs ${PROTEUS}/envConfig/linux-centos.bash #edit PROTEUS_ARCH to be linux-centos.bash`
`export PROTEUS_ARCH='linux-centos.bash'`
`source ${PROTEUS}/envConfig/linux-centos.bash`
`make newConfig`

If you want to look at each configuration do

`cd ${PROTEUS}/externalPackages; make editConfig`

Then build with

`cd ${PROTEUS}; make`

## Mac OS X 10.6

`${PROTEUS}/envConfig/darwin.csh`

Most of the other darwin configurations are old. Because Apple doesn't supply a fortran compiler you have to get one from somewhere (e.g. http://hpc.sourceforge.net/ or macports.org). If you have built a full blown gnu compiler collection and openmpi and installed it somewhere like /usr/local, I expect it will work well.

## Linux systems

`${PROTEUS}/envConfig/linux.bash`

This ought to work for most linux systems because it makes very little use of environment variables and relies on a decent gnu compiler collection and openmpi installation in your path, which most recent linux systems provide. This is also a good environment to copy for initial attempts on HPC systems.

## garnet

`${PROTEUS}/envConfig/garnet.gnu.bash`

The garnet.pgi configuration compiles fully, but it has a lot of test failures and feels unreliable at this point. An intel configuration based on lonestar.intel might be worth trying.

## diamond

`${PROTEUS}/envConfig/diamond.csh`

This is a mixed intel/gnu configuration. Seems to work OK. 

## lonestar

`${PROTEUS}/envConfig/lonestar.intel.csh`

This is a mixed intel/gnu configuration. I haven't done much with lonestar.pgi or lonestar.intel.

## ranger

`${PROTEUS}/envConfig/ranger.gnu.csh`

I've experimented with the ranger.pgi, but it fails a lot of tests throughout the external packages.

