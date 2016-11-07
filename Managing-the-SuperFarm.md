#Elastic Virtual Farm model

An Elastic Virtual Farm is a cluster of virtual machines (VMs) able to auto-scale according to the load. It runs a batch system based on [HTCondor](http://research.cs.wisc.edu/htcondor/). In its basic configuration, it's composed by a master and a (configurable) fixed number of workers. When the number of queued jobs exceeds the workers' capacity, new workers are istantiated automatically on the Cloud and undeployed whenever idle. This functionality is provided by a custom daemon, running on the master machine, called [elastiq](https://github.com/dberzano/elastiq).

Each virtual farm runs in a [sandboxed environment](http://iopscience.iop.org/article/10.1088/1742-6596/513/3/032100/meta;jsessionid=FA5DBFD49C4999A4641C5F6809B13D43.c2.iopscience.cld.iop.org) within the Cloud. This means that each cluster has its own isolated virtual network and an associated virtual router (VRouter) acting as gateway and providing DHCP and DNS functionalities. One machine of the cluster, normally the master, can be assigned a public IP. This is called the _elastic IP_ and corresponds to the VRouter public address. Once a virtual machine is assigned the elastic IP, a port forwarding rule is enabled on the VRouter for port 22. The rule redirects ssh connections from the VRouter to the cluster's head-node. More ports can be forwarded on request.

###The CernVM ecosystem

The Operating System of the SuperFarm virtual instances is [CernVM 3](http://cernvm.cern.ch/portal/release_3.6.2): it is based on Scientific Linux 6 combined with a custom, virtualization-friendly Linux kernel. It is distributed as a read-only lightweight image (~20MB) containing a Linux kernel and the [CernVM-FS](http://cernvm.cern.ch/portal/filesystem) client. The rest of the operating system is downloaded and cached on demand by CernVM-FS. The CernVM-FS filesystem also provides the LHC experiments' software and dependencies (i.e. ROOT, compilers) and many other useful packages. 
The SuperFarm virtual cluster is configured through the [CernVM-Online](https://cernvm-online.cern.ch/user/login) (registration required) web appliance. 

Start [here](https://cernvm.cern.ch/) to navigate the CernVM ecosystem.
#Accessing the Torino INFN Cloud

<p align="center"><img src="https://github.com/svallero/superfarm/blob/master/.images/Cloud_sketch.png" width="700"></p>

**Access server (one-access.to.infn.it):** it is used to deploy the virtual cluster on the Cloud. It is a virtual machine with the OpenNebula clients and the Euca2ools installed (more on this later). A script (called _cloud-enter_) is used to set-up the Cloud endpoint and the credentials for the administrator user _sfarm_. One must distinguish between two types of credentials:

* CLOUD user: it's the OpenNebula tenant. It's credentials are used to authenticate to the Cloud service and deploy virtual machines. It is associated with a pair of RSA keys (public/private) used to access its own virtual machines.
* LINUX user: used to connect (ssh) to the access server. It is not mapped to a specific Cloud user: any Linux user can contact the Cloud end-point using the _cloud-enter_ script.

For convenience both users are called _sfarm_, but one shall keep in mind the distinction between them since they can have different passwords. 

**Front-end server (one-master.to.infn.it):** this is the Cloud management server, running the OpenNebula service. The SuperFarm administrator is not allowed to login to this machine. She must use the Cloud clients instead, for remote calls. 

**SuperFarm head-node (cloud-gw-215.to.infn.it):** this is the HTCondor pool master. The SuperFarm administrator can login as _root_ user, using the RSA key-pair corresponding to the Cloud tenant _sfarm_. Other farm users must have their unprivileged Linux credentials on this machine. It is up to the SuperFarm administrator to manage the pool users. Users connect to this machine to launch their jobs on the cluster. 

##From the command line
Login to the Cloud access server:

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

Now you are able to query the INFN Torino Cloud through its [Amazon EC2](https://aws.amazon.com/it/ec2/?sc_channel=PS&sc_campaign=acquisition_IT&sc_publisher=google&sc_medium=ec2_b&sc_content=ec2_p&sc_detail=amazon%20ec%202&sc_category=ec2&sc_segment=83394288269&sc_matchtype=p&sc_country=IT&s_kwcid=AL!4422!3!83394288269!p!!g!!amazon%20ec%202&ef_id=V5HvUwAABJzbEDGt:20161107103012:s) Query API compatible interface using the [Euca2ools](http://www8.hp.com/us/en/cloud/helion-eucalyptus-downloads.html). 

More information on how to operate the Cloud through its EC2 interface can be found in [this Wiki page](http://personalpages.to.infn.it/~berzano/cloud/user_guide.html#creating-and-deleting-vms). 

Note that a [key-pair](http://personalpages.to.infn.it/~berzano/cloud/user_guide.html#key-management) has already been created for the user _sfarm_, in order to access the farm virtual machines. 

    sfarm@one-access.to.infn.it [~] > euca-describe-keypairs 
    KEYPAIR	sfarm	39:66:3f:6c:fd:5e:42:8b:77:43:2c:b9:ae:c5:df:15

The private key can be found in the `/users/sfarm/.ssh` directory on the front-end server. 

The commands that you will most often use are:

    euca-run-instances        (to instantiate the SuperFarm)
    euca-describe-instances   (to check the virtual machines allocated for the newly created cluster)
    euca-associate-volume     (to attach the home and data directories to the farm head-node)
    euca-describe-volumes     (to list the available volumes)

Also have a look at the official [OpenNebula clients](http://docs.opennebula.org/4.8/user/references/cli.html), which provide some additional functionality that can not be handled through the EC2 interface (i.e. to check the hypervisors status).

##From the web UI
The same functionalities provided by the OpenNebula clients are also implemented in the Graphical User Interface called _Sunstone_.
In particular, Sunstone provides a more user friendly way to manage the block volumes.

You can access the OpenNebula GUI with your Cloud login password at this address:

https://one-master.to.infn.it

(the new [INFN CA certificate](https://security.fi.infn.it/CA/mgt/getCA.php) should be imported in your browser).

The official OpenNebula documentation can be found [here](http://opennebula.org/documentation/archives/) (refer to release 4.8).


#Deploy a new SuperFarm
Login to the [CernVM-Online](https://cernvm-online.cern.ch/user/login) web appliance. You can either use your CERN account or register a new user.

From your Dashboard you will have to create two virtual machine templates, for the SuperFarm head-node and workers respectively. Then you should create a cluster definition using these templates and deploy it on the INFN Torino Cloud.

We provide an example on head and worker definition on the [CernVM-Online Marketplace](https://cernvm-online.cern.ch/market/list): they are called _SuperFarm Head Beta vXXX_ and _SuperFarm Node Beta vXXX_ in the repository _Experimental_. You can either import the initial templates from there (password protected) or create them from scratch as outlined in the following sections. Please copy carefully all the options illustrated in the screenshots below. All other sections are left untouched. 

To create the virtual machine templates, click the _Create context_ button on the left-side menu of your Dashboard.

[[https://github.com/svallero/superfarm/blob/master/.images/create_context.png]]

Each time you need to update a template definition, use the _Clone_ button on the right side of your context definition. The version number of the template will be automatically incremented in the _Context name_. It is a good practice to write down the new features implemented in the _Description_ section. Then, a new cluster template should be created using the updated node template. 

## Head-node context 

### General section
Please remember to specify a _secret key_ to protect your template definition, especially if you intend to publish it on the Marketplace, since it may contain sensitive data (i.e. passwords).

[[https://github.com/svallero/superfarm/blob/master/.images/general.png]]

### CernVM-FS (CVMFS) section
Enable the ALICE repository. The proxy server must be set to the INFN Torino Squid server.

[[https://github.com/svallero/superfarm/blob/master/.images/cvmfs.png]]

### Users section
The _root_ user login is allowed only via RSA key. Optionally, one can specify a _backdoor_ privileged user, for emergency login with password. 

[[https://github.com/svallero/superfarm/blob/master/.images/users.png]]

### CernVM section
This section steers the configuration of the CernVM operating system.

[[https://github.com/svallero/superfarm/blob/master/.images/cernvm.png]]

### Root SSH Key section
Specify the public key used to connect to the virtual machine as the _root_ user. The private counterpart of this key can be found on _one-access.to.infn.it_ as explained earlier. Alternatively, you can create your own key-pair. Note that this step is not necessary, since you will associate the key-pair to the head-node also in the cluster definition.

### Startup script section 
This is a crucial section since here you can specify the custom configuration for the head-node, it will be executed at boot time. An example of [the script](https://github.com/svallero/superfarm/blob/master/admin/head_startup_script_example.sh) can be found in this repository. Comments that start with _#Change_ give you a hint of things you might want to configure.

The script executes the following steps:
* set-up the NIS server to sync users between head node and workers
* set-up the NFS server to export the home directory and other volumes to all nodes
* add users
* prevent user login at startup (you should mount the persistent volumes first)
* create the _alice-login_ script
* configure user quotas in HTCondor
* fix the _boto_ version to be compatible with the Cloud EC2 server version (_boto_ is a Python interface to EC2)
* import latest INFN CA certificate (required by _boto_)
* set the memory limits for specific group of Linux users
* configure [Monit](https://mmonit.com/monit/) to monitor disk usage

### Condor Batch configuration
Turn the switch on in order to enable the automatic installation and configuration of the HTCondor batch system. The _Shared secret_ is used for secure communication between the HTCondor master and the worker-nodes. It can be set to any alphanumeric combination of characters and should be copied in the workers template.  

[[https://github.com/svallero/superfarm/blob/master/.images/condor.png]]


Finally click the _Create context_ button.


## Worker-node context 
### General section
As for the head-node template, remember to specify a _secret key_ to protect your template definition, especially if you intend to publish it on the Marketplace.

### CernVM-FS (CVMFS) section
Same as for the head-node.

### Users section
Same as for the head-node.

### CernVM section
Same as for the head-node.

### Root SSH Key section
Same as for the head-node.

### Startup script section 
The [start-up script](https://github.com/svallero/superfarm/blob/master/admin/node_startup_script_example.sh) is simpler in this case. The main steps it executes are:
* stop HTCondor so that nodes do not add themselves to the pool prior to being configured
* set-up the NIS client to import users from the head-node
* mount (using NFS) the persistent volumes
* restart the HTCondor service

### Condor Batch configuration
Remember to specify the same _Shared secret_ that you configured for the head-node. The _Master hostname_ variable should be set to _%ipv4%_ as in the snapshot below. The hostname will be automatically set to the head-node IP address during the cluster deployment.

[[https://github.com/svallero/superfarm/blob/master/.images/condor_node.png]]


Finally click the _Create context_ button.

## Configure the virtual cluster
Now it is time to associate the head and worker templates to form a cluster definition. 
To create the cluster, click the _Create cluster_ button on the left-side menu of your Dashboard.

[[https://github.com/svallero/superfarm/blob/master/.images/create_cluster.png]]

As for the virtual machine templates, choose a cluster name, description and password.

### EC2 credentials for your cloud
Set-up the Cloud endpoint and the credentials for the user _sfarm_. The _Secret key_ is the hashed version of the password, obtained with:

    echo $EC2_SECRET_KEY

(after having set the Cloud environment on _one-access.to.infn.it_).

[[https://github.com/svallero/superfarm/blob/master/.images/cluster_credentials.png]]

### Configuration of the CernVM Virtual Machines
In this section you specify the base image for all the cluster instances and their flavour: the flavour defines the number of CPUs, memory and the virtual private network. Here you should also specify the RSA key name as it is given by:

    euca-describe-keypairs

The public key will be shipped by OpenNebula to the virtual machines, you should use the private counterpart to login as _root_ user.

[[https://github.com/svallero/superfarm/blob/master/.images/cluster_vms.png]]

### Automatic elasticity configuration
This is the configuration section for the _elastiq_ daemon. 
Below a brief explanation of the entries:
* **Check queue every (seconds):** polling time with which the HTCondor queue is checked for waiting jobs
* **Min job waiting time (seconds):** minimum amount of time for jobs to be waiting in the queue before a new virtual machine is requested
* **Number of jobs per VM:** this parameter should be set to the number of cores of the virtual machine. For example a _m1.large_ VM will host 6 HTCondor workers. Each worker corresponds to a single core. Below the output of the _condor_status_ command in the case of a single _m1.large_ machine: 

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
For multi-threaded jobs (i.e. MPI) more configuration is needed. Please contact the [Cloud administrators](mailto:svallero@to.infn.it,bagnasco@to.infn.it) in this case.

* **Check VMs every (seconds):** polling time to check the actual number of running virtual machines
* **Kill inactive VMs after (seconds):** a virtual machine should be idle for this number of seconds before it is undeployed
* **VM deployment time (seconds):** usual time for a virtual machine to be fully contextualized and to join the HTCondor pool. Although just indicative, this parameter should be set to a reasonable value, in order to prevent _elastiq_ to launch additional VMs if the requested ones did not join the pool yet. 

[[https://github.com/svallero/superfarm/blob/master/.images/cluster_elastiq.png]]

### Cluster size limits
The _Minimum number of workers_ is the number of VMs that will always be running, irrespective of the number of queued jobs.

The _Maximum number of workers_ is the maximum number of VMs that the _elastiq_ daemon is allowed to deploy on the Cloud. 

[[https://github.com/svallero/superfarm/blob/master/.images/cluster_limits.png]]

These parameters and the previous ones can be modified at runtime, by editing the file: `/etc/elastiq.conf`.
After modifying the file, the daemon should be restarted:

    service elastiq restart

### Context for the Head Node and the Worker Nodes
Specify the names of the templates you created previously. Do not forget to provide the encryption password you used to crate the templates.
 
[[https://github.com/svallero/superfarm/blob/master/.images/cluster_context_head.png]]

Finally click the _Save this Cluster Definition_ button.

## Deploy the virtual cluster
Click the _Deploy_ button on the right hand side of the cluster definition. 

[[https://github.com/svallero/superfarm/blob/master/.images/cluster_deploy.png]]
 
Copy the deploy string and paste it on _one-access.to.infn.it_, after having set the Cloud environment with the _cloud-enter_ script.

[[https://github.com/svallero/superfarm/blob/master/.images/cluster_deploy_string.png]]

This will launch the head node on the Cloud. After the node bootstrap has finished and all services are started, _elastiq_ will start the minimum number of workers requested in the configuration. 
To check if the new virtual machines are created you can use the command:

    euca-describe-instances

This also shows the instance number in the EC2 format _ami-00000XXX_ that you will need to associate the public IP to the head-node.

Alternatively, as we suggest, use the Sunstone GUI. In this way you will be able to check the VM bootstrap from the VNC console. We also suggest to change the name of the head node to a meaningful name, not to confuse it with the workers. This can be done from the GUI, by clicking on the instance entry.

[[https://github.com/svallero/superfarm/blob/master/.images/cluster_sunstone.png]]

Finally, associate the elastic public IP to the head node:

    euca-associate-address 193.205.66.215 -i ami-00000XXX

and connect to it using the private key:

    ssh -i ~/.ssh/sfarm.pem root@cloud-gw-215.to.infn.it

Before enabling the user login (by removing the `/etc/nologin` file), the persistent data-volumes should be attached to the head-node instance, mounted and NFS exported. See the next section for instructions. 

#Attach the data volumes
In order to attach the persistent data-volumes, we suggest to proceed from the Sunstone GUI. Click on the head-node entry and then select the _Storage_ tab. Click the _Attach disk_ button and select the desired volume. The two volumes to be attached are:
* sfarm-Home (id. 784)
* teoQCD-data (id. 799)

Please attach them in this order, to preserve the correct device  mapping to `/dev/vdd` and `/dev/vde` respectively.

[[https://github.com/svallero/superfarm/blob/master/.images/storage.png]]

The startup procedure produces the script `/root/mount_stuff.sh`. Please have a look at its contents to check if everything is correct, then execute it. It will mount and NFS export the persistent volumes. 
In case the volumes are not properly imported by the nodes, delete the node instances. They will be recreated after some minute by the _elastiq_ daemon.

Before removing the _nologin_ file, please check:
* that the persistent volumes are mounted correctly in `/home` and `/teodata`
* that the mapping of their sub-directories to users is correct
* that the volumes are imported by the nodes (you can ssh to the nodes private address using the sfarm.pem key from the head-node)
* that the users are imported by the nodes using NIS
* that elastiq is running without errors: `service elastiq log`
* that the nodes joined the HTCondor pool: `condor_status`  
 
#Manage users
### Create a new user
To add a new user at runtime, follow the procedure of the start-up script:

    useradd -m -u <uid> -g <group> -p <default_password_encrypted> <username>

or skip the -p option and enter the default password when prompted.
This will also create the user's directory on the persistent volume. 

The change should be updated in NIS, in order to propagate it to all the workers:

    cd /var/yp
    make
    
Update the HTCondor quotas, by adding the new user to the list of REAL_USERS in the file `/etc/condor/config.d/60vafquotas`. Then reload the service: 

    service condor reload

Finally, update the head-node start-up script by adding the line to add the new user and by modifying the HTCondor configuration file. It is important to create a new user at runtime and then deploy a new farm, if necessary. In this way the user's home directory is created on the persistent disk. On the contrary, if a new user is configured on CernVM Online only when deploying a new farm, the home will non be created on the persistent volume (which is not mounted yet at boot time) and you will need to add the user's home directory with proper permissions in a second moment.  

Then ask the [Cloud administrators](mailto:svallero@to.infn.it,bagnasco@to.infn.it) to add the user to the INFN Torino Cloud users mailing-list: utenticloud@lists.to.infn.it. 
 
### Change a user's password
To change a user's password use:

    yppasswd <username>

the change is propagated automatically. 