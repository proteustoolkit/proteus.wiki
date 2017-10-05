# General Usage (Serial)
After running a simulation in Proteus (see **ref**), the next step will be to post-process the solution.  An important part of this will be visualizing the results.  There are number of different scientific visualization softwares available in the open source community including Visit and Paraview.  The Proteus developers typically use Paraview so you will probably find this the easiest software to use.

The following commands will get you 

1 From Paraview, open the *.xmf file 

2 Select the option Xdmf Reader

3 Push the Green Apply button below the Properties tab


***
# For Users with Access to ERDC HPC Machines (Parallel)
In order to view large simulations, we can make use of a ParaView Server and perform the rendering on HPC machines. For ERDC HPC users specifically, there is a very useful configuration file (i.e. `default_servers.pvsc`) that sets the server up remotely from your local machine. You can obtain this configuration file from one of the core developers.

1. From your local machine and a kerberized shell, start an instance of `paraview`.
2. Go to `File->Connect`. This prompts you to load the `.pvsc` file.
3. A list of ERDC servers will be shown. Choose the machine that you were working on such as `topaz`.
4. You will now be given a window to specify a list of options (those set by default correctly will be omitted):
  *  `Local SSH Command` : specify the path to your kerberized `ossh`
  *  `Username` : your HPC account username
  *  `Project number` : your HPC account project number
  *  `Queue name` : the desired queue, e.g. `debug`, `standard`, etc.
  *  `Number of nodes` : the desired number of compute nodes for the job
  *  `Number of Processors/Node` : self-explanatory
  *  `Wall time(min) `: Desired amount of time for post-processing



 