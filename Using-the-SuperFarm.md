# What is the SuperFarm?
The INFN Torino SuperFarm is a cluster of virtual machines (VMs) able to auto-scale according to the load. It runs a batch system based on [HTCondor](http://research.cs.wisc.edu/htcondor/). In its basic configuration, it's composed by a master and a fixed number of workers. When the number of queued jobs exceeds the workers' capacity, new workers are instantiated automatically on the Cloud and undeployed whenever idle. 

The operating system of the SuperFarm is [CernVM 3](http://cernvm.cern.ch/portal/release_3.6.2), based on Scientific Linux 6. The [CernVM-FS](http://cernvm.cern.ch/portal/filesystem) filesystem provides the LHC experiments' software and dependencies (i.e. ROOT, compilers) and many other useful packages. 

# Accessing the SuperFarm
Connect to the SuperFarm head-node:

    ssh <username>@cloud-gw-215.to.infn.it

using the default password. Immediately change the default password using the command:

    yppasswd 

this will propagate the change to all the cluster nodes. 
Note that each time the cluster is re-deployed, the password is reset to its default value.

# A note on the filesystem 
The SuperFarm relies on the [CernVM-FS](http://cernvm.cern.ch/portal/filesystem) filesystem (CVMFS): it is implemented as a POSIX read-only file system in user space. Files and directories are hosted on standard web servers and mounted in the universal namespace /cvmfs. Data access is handled efficiently through an _aggressive_ caching mechanism and latency optimizations. If you need a specific package or a more recent version of a system library, you will most likely find it on CVMFS. You just need to set-up your PATH and possibly the LIBRARY_PATH to point to the right CVMFS directory. 
A quite complete runtime environment can be set-up for the ALICE experiment, see instructions on the next paragaraph, and can be useful also for other use-cases. The top-level directory is `/cvmfs/alice.cern.ch`.
More general packages can be found under `/cvmfs/sft.cern.ch`. [Here](http://lcgsoft.web.cern.ch/lcgsoft/) you can find some documentation. 
Note that if _it looks like_ a top-level CVMFS directory does not exists, simply access it and it will be auto-mounted.  
Do not hesitate to contact the Superfarm administrators for help. 

The _home_ directory is shared among all the cluster virtual machines using NFS. It counts only 100GB to be partitioned among all users (no quotas are enforced for the time being). Therefore, do not use it to massively store output data or install custom libraries. If you have particular storage requirements, please contact the [SuperFarm administrators](mailto:svallero@to.infn.it,bagnasco@to.infn.it,sitta@to.infn.it) to arrange for a dedicated persistent storage volume. 

We remind you here that the Cloud environment is _ephemeral_ by definition. The _home_ directories and the dedicated storages are persistent, but no back-up is performed. Therefore, it's up to you to take care to back-up your data to some other location if necessary.  

# Set-up the ALICE environment
In order to set-up the proper runtime environment to run the ALICE software, use the `alice-login` script:

    [user@node-036 ~]$ alice-login --help
    Usage:
            -l | --listversions     to list all available AliRoot versions
            -h | --help             print this manual and exit

    Set the desired AliRoot version in the file /home/user/.sfarm.conf

The file `.sfarm.conf` is created the first time you login to the SuperFarm and sets the environment to a default version of AliRoot:

    export SFarmAliPhysicsVersion="vAN-20161005-1"

To change the software version, after modifying this file, you should type `exit` and run the `alice-login` script again.

On the SuperFarm you have the possibility to select exactly the same packages available on the GRID nodes (thanks to CVMFS).

# Submitting HTCondor jobs

A detailed documentation of the HTCondor batch system can be found [here](https://research.cs.wisc.edu/htcondor/). We suggest to start from the [Quick Start Guide](https://research.cs.wisc.edu/htcondor/manual/quickstart.html).

TODO: Condor_status, virtual machines e quote. 

TODO: Esempio con env, $cluster e argomenti (seed). 

# Contacts

TODO: anche mailing list x status cloud.