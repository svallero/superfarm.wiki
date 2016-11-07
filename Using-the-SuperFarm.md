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

# The CernVM filesystem (CVMFS)
# Set-up the ALICE environment (optional)
# Submitting HTCondor jobs
# Contacts