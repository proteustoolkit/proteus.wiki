The proteus build process is much simpler now that it depends on a hashdist stack. Once you have a github account and have cloned proteus (say with ssh)

```
git clone git@github.com:erdc-cm/proteus.git proteus
```

Then 

```
cd proteus
make 
make check
```

This will install proteus and the various packages it depends on in 
proteus/{linux2,darwin}

where the {linux2,darwin} directory will depend on the platform you are on.

For extension modules like proteus-mprans, you need to set
the PROTEUS and PROTEUS_PREFIX variables to point to the installed version of proteus.
For example under csh

```tcsh
setenv PROTEUS ${HOME}/proteus #or wherever you put it
setenv PROTEUS_PREFIX ${PROTEUS}/${PROTEUS_ARCH}
```

where PROTEUS_ARCH is the architecture dependent directory where the code is installed.
