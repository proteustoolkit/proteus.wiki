These are the steps required to build Proteus using the [Spack](https://spack.io/) build tool. Spack has many similarities to HashDist. 

## 1. Install Spack

Spack works only on Linux and MacOS platforms. Windows is [not supported](https://github.com/spack/spack/issues/1515).

Ensure your system has the minimum [prerequisites](https://spack.readthedocs.io/en/latest/getting_started.html#prerequisites). Follow the instructions in the Spack [documentation](https://spack.readthedocs.io), specifically the [installation](https://spack.readthedocs.io/en/latest/getting_started.html#installation) page. 

Use Spack's shell support:
```{bash}
# For bash/zsh users
$ export SPACK_ROOT=/path/to/spack
$ . $SPACK_ROOT/share/spack/setup-env.sh

# For tcsh or csh users (note you must set SPACK_ROOT)
$ setenv SPACK_ROOT /path/to/spack
$ source $SPACK_ROOT/share/spack/setup-env.csh
```
Confirm that `which spack` finds the Spack Python script executable.

Note that the filesystem that contains your Spack repo must be [flock](https://en.wikipedia.org/wiki/file_locking) enabled, otherwise Spack will throw file-lock errors and be usable on your system. After Spack installation, test if the `spack find` command throws a flock error. Before any package installations, a successful `spack find` will return the message: `==> 0 installed packages`.

After executing certain Spack commands, Spack will eventually create and populate a `$HOME/.spack` directory in which Spack behavior can be modified by editing existing files there or adding new ones. 

Each Spack installation holds one software repo. Multiple Spack installations are required if, for whatever reasons, you wish to have multiple separate software stacks. Yet, a single Spack installation can accommodate many compiler and software option variants. See the [Variants](https://spack.readthedocs.io/en/latest/basic_usage.html#variants) subsection in the Spack [basic usage](https://spack.readthedocs.io/en/latest/basic_usage.html) page.

## 2. Find usable system compilers, or install your own compilers via Spack

Details coming soon.

## 3. Install the stack packages required by Proteus

Details coming soon.

## 4. Install Proteus via a Spack package

Details coming soon. 
