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
Do not hesitate to contact the [SuperFarm administrators](mailto:svallero@to.infn.it,bagnasco@to.infn.it,sitta@to.infn.it) for help. 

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

A detailed documentation of the HTCondor batch system can be found [here](https://research.cs.wisc.edu/htcondor/).

We suggest to start from the [Quick Start Guide](https://research.cs.wisc.edu/htcondor/manual/quickstart.html). In addition to this example, we suggest two additional features that might be useful in your submit file:

* in order to propagate the environment on the head-node to all execute nodes, use:

```
getenv = True
````

* besides the macro $(Process), explained in the _Quick Start Guide_, you can also use:

```
$(Cluster)
````
For instance, if you submit a queue of 100 jobs, and this is the second time you submit a job in the pool, your job numbering will be:

```
2.0
...
2.99
````

where the numbers form 0 to 99 are the $(Process) and 2 is $(Cluster). This might be helpful to better organise the output files in sub-directories.

In order to check the status of the available workers, use the command `condor_status`. Below an example output:

```
[root@node-036 ~]# condor_status
Name               OpSys      Arch   State     Activity LoadAv Mem   ActvtyTime

slot1@172-16-215-3 LINUX      X86_64 Unclaimed Idle      0.000 2506  0+00:33:39
slot2@172-16-215-3 LINUX      X86_64 Unclaimed Idle      0.000 2506  1+05:54:35
slot3@172-16-215-3 LINUX      X86_64 Unclaimed Idle      0.000 2506  1+06:01:08
slot4@172-16-215-3 LINUX      X86_64 Unclaimed Idle      0.000 2506  1+06:05:48
slot5@172-16-215-3 LINUX      X86_64 Unclaimed Idle      0.000 2506  1+06:09:55
slot6@172-16-215-3 LINUX      X86_64 Unclaimed Idle      0.000 2506 28+22:28:26
                     Machines Owner Claimed Unclaimed Matched Preempting

        X86_64/LINUX        6     0       0         6       0          0

               Total        6     0       0         6       0          0
```

This is the normal configuration when no jobs are in the queue. The 6 nodes are deployed on a single virtual machine counting 6 CPUs. Each node leverages one CPU. When jobs are queued, new virtual machines are instantiated automatically, after a typical delay of some minute, and you will see new workers joining the pool in bunches of 6. When workers are idle for more than one hour, the virtual machines are undeployed automatically and the pool goes back to the configuration above, with 6 workers always available immediately. By default the maximum number of workers that can be istantiated is 90. A normal user can run up to 24 concurrent jobs. These quotas can be increased if needed for short periods of time. Contact the [SuperFarm administrators](mailto:svallero@to.infn.it,bagnasco@to.infn.it,sitta@to.infn.it) for this. 

# Contacts
[SuperFarm administrators](mailto:svallero@to.infn.it,bagnasco@to.infn.it,sitta@to.infn.it)

Also ask to be added to the list: utenticloud@lists.to.infn.it to receive notifications about the Cloud status (i.e. upgrades, downtimes etc...).