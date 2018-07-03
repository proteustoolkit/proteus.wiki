These are the steps required to build Proteus using the [Spack](https://spack.io/) build tool. Spack has many similarities to HashDist. 

## 1. Install Spack

Follow the instructions in the Spack [documentation](https://spack.readthedocs.io). Note that the filesystem that contains your Spack repo must be [flock](https://en.wikipedia.org/wiki/file_locking) enabled, otherwise Spack will throw file-lock errors and be usable on your system. After Spack installation, test if the `spack find` command throws a flock error.  

Spack will create the directory `$HOME/.spack` in which Spack behavior can be modified. 

## 2. Find usable system compilers or install your own compilers via Spack

Details coming soon.

## 3. Install the stack packages required by Proteus

Details coming soon.

## 4. Install Proteus via a Spack package

Details coming soon. 
