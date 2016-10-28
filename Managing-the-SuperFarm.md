#Elastic Virtual Farm model

An Elastic Virtual Farm is a cluster of virtual machines able to auto-scale according to the load. It runs a batch system based on [HTCondor](http://research.cs.wisc.edu/htcondor/). In its basic configuration, it's composed by a master and a (configurable) fixed number of workers. When the number of queued jobs exceeds the workers' capacity, new workers are istantiated automatically on the Cloud and undeployed whenever idle. This functionality is provided by a custom daemon, running on the master machine, called [elastiq](https://github.com/dberzano/elastiq).

Each virtual farm runs in a [sandboxed environment](http://iopscience.iop.org/article/10.1088/1742-6596/513/3/032100/meta;jsessionid=FA5DBFD49C4999A4641C5F6809B13D43.c2.iopscience.cld.iop.org) within the Cloud. This means that each cluster has its own isolated virtual network and an associated VRouter acting as gateway and providing DHCP and DNS functionalities. One machine of the cluster, normally the master, can be assigned a public IP. This is called the elastic IP and corresponds to the VRouter public address. Once a virtual machine is assigned the elastic IP, a port forwarding rule is enabled on the VRouter for port 22. More ports can be forwarded on request.

###The CernVM ecosystem

The Operating System of the SuperFarm virtual instances is [CernVM 3](http://cernvm.cern.ch/portal/release_3.6.2): it is based on Scientific Linux 6 combined with a custom, virtualization-friendly Linux kernel. It is distributed as a read-only lightweight image (~20MB) containing a Linux kernel and the [CernVM-FS](http://cernvm.cern.ch/portal/filesystem) client. The rest of the operating system is downloaded and cached on demand by CernVM-FS. The CernVM-FS filesystem also provides the LHC experiments' software and dependencies (i.e. ROOT, compilers) and many other useful packages. 
The SuperFarm virtual cluster is configured through the CernVM-Online web appliance. 

Start [here](https://cernvm.cern.ch/) to navigate the CernVM ecosystem.
#Accessing the Torino INFN Cloud

##From the command line
Login to the Cloud front-end server:

    ssh sfarm@one-access.to.infn.it (Linux login password)

(contact the [Cloud administrators](mailto:svallero@to.infn.it,bagnasco@to.infn.it) for your Linux login password, also ask for the Cloud login password). 

In order to set-up the proper environment, use the `cloud-enter` command (requires the Cloud login password):

    [sfarm@one-access ~]$ cloud-enter 
    cloud user: sfarm
    password for cloud user "sfarm": ***********
    authenticating...ok

    EC2 commands start with euca-*, OpenNebula commands start with one*
    Use [Tab] to complete.
    Type exit to return to your normal shell.

    cloud@infnto user: sfarm
    sfarm@one-access.to.infn.it [~] > 

Now you are able to query the INFN Torino Cloud through its Amazon EC2 Query API compatible interface using the [Euca2ools](http://www8.hp.com/us/en/cloud/helion-eucalyptus-downloads.html). 

More information on how to operate the Cloud through its EC2 interface can be found in [this Wiki page](http://personalpages.to.infn.it/~berzano/cloud/user_guide.html#creating-and-deleting-vms). 

Note that a [key-pair](http://personalpages.to.infn.it/~berzano/cloud/user_guide.html#key-management) has already been created for the user _sfarm_, in order to access the farm virtual machines. 

    sfarm@one-access.to.infn.it [~] > euca-describe-keypairs 
    KEYPAIR	sfarm	39:66:3f:6c:fd:5e:42:8b:77:43:2c:b9:ae:c5:df:15

The private key can be found in the `/users/sfarm/.ssh` directory on the front-end server. 

The commands that you will most often use are:

    euca-run-instances        (to instantiate the SuperFarm)
    euca-describe-instances   (to check the virtual machines allocated the newly created cluster)
    euca-associate-volume     (to attach the home and data directories to the farm head-node)
    euca-describe-volumes     (to list the available volumes)

Also have a look at the official [OpenNebula clients](http://docs.opennebula.org/4.8/user/references/cli.html), which provide some additional functionality that can not be handled through the EC2 interface (i.e. to check the hypervisors status).

##From the web UI
The same functionalities provided by the Cloud clients are also implemented in the OpenNebula Graphical User Interface called _Sunstone_.
In particular Sunstone provides a more user friendly way to manage the block volumes.

You can access the OpenNebula GUI with your Cloud login password at this address:

https://one-master.to.infn.it

(the new [INFN CA certificate](https://security.fi.infn.it/CA/mgt/getCA.php) should be imported in your browser).

The official OpenNebula documentation can be found [here](http://opennebula.org/documentation/archives/) (refer to release 4.8).


#Deploy a new SuperFarm
Login to the [CernVM-Online](https://cernvm-online.cern.ch/user/login) web appliance. You can either use your CERN account or register a new user.
From your Dashboard you will have to create two virtual machine templates, for the SFarm head-node and workers respectively.
Click the _Create context_ button on the left-side menu.


 
#More on data volumes

#Managing users
