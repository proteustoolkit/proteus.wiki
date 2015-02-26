It is often important to not only permanently record code associated with Proteus simulations, but data as well.  A number of technical challenges make this a non-trivial task.  As a result, this page outlines the current approach the Proteus team uses, and can serve as a guide to creating your own versioned scientific data repository.

Thing you will learn or need to know how to do:

* Use the command line to remotely configure a remote server
* Configure git-fat to work with your remote server 

If you are using Rackspace, you will also learn or need to know how to:

* Create a Rackspace server instance
* Create a new Rackspace user
* Access your Rackspace API key
* Work with Rackspace Cloud Files

Things you will install on each developer's workstation:

* Git
* [git-fat](https://github.com/jedbrown/git-fat)

Things you will need one of:
* An SSH-accessible server with an economical, backed-up data store, or if you don't have one, a [Rackspace](http://www.rackspace.com/) account

# Administrator's Installation

## Rackspace Cloud

If you have your own server, you can skip this step.

For the purposes of this guide, we assume the name of your server is `fatcloud` and that you will create a user on the system named `cloud.lipid`.  Our developers built a 512 MB [cloud server](http://www.rackspace.com/knowledge_center/article/learn-more-about-cloud-servers) instance using an Ubuntu 14.10 image on Rackspace, but a recent Linux image should work.  The server cost (at the time of this writing), $6.50 a month.  While you're in your control panel, you also need to set up a user account on Rackspace, fatcloud_lipid, and grant the user access to Rackspace [Cloud Files](http://www.rackspace.com/cloud/files/).

## Remote Server

* create a local user
* install cloudfuse
* configure and mount cloudfuse

### local user

Once the server is created and running, the Rackspace cloud panel will provide you with an IP address and root password to log into the machine.  SSH in as root using your favorite command line client, and then create a new shared user *on the server*: `cloud_lipid`, that developers will SSH in as.  

### cloudfuse

On Ubuntu, you'll need to use apt-get to install several cloudfuse prerequisites:

```
apt-get install build-essential libcurl4-openssl-dev libxml2-dev libssl-dev libfuse-dev pkg-config
```

**Warning: You will probably need to adjust the installation based on cloudfuse needs.  If you're having trouble here or with the build, get in touch :)**

Now the following commands should work (as root@cloud):

```bash
git clone https://github.com/redbo/cloudfuse.git
cd cloudfuse
./configure
make
make install
```

### configure cloudfuse

Log in using the `lipid_cloud` 