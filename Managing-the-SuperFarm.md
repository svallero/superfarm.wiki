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


#Elastic Virtual Farm model

#Workflow explained

#Toolbox explained
