It is often important to not only permanently record code associated with Proteus simulations, but data as well.  A number of technical challenges make this a non-trivial task.  As a result, this page outlines the current approach the Proteus team uses, and can serve as a guide to creating your own versioned scientific data repository.

Thing you will learn or need to know how to do:

* Use the command line to remotely configure a cloud server
* Install CloudFUSE to mount cloud data on a Linux server
* Configure git-fat to work with your cloud server

Things you will install on each developer's workstation:

* Git
* [git-fat](https://github.com/jedbrown/git-fat)

Things you will need one of:
* An SSH-accessible server, or if you don't have one, a [Rackspace](http://www.rackspace.com/) account, with:
  + An economical, backed-up data store

# Administrator's Installation

For the purposes of this guide, we assume the name of your server is `fatcloud` and that you will create a user on the system named `lipid`.  Our developers built a 512 MB [cloud server](http://www.rackspace.com/knowledge_center/article/learn-more-about-cloud-servers) instance using an Ubuntu 14.10 image on Rackspace, but a recent Linux image should work.  The server cost (at the time of this writing), $6.50 a month.  While you're in your control panel, you also need to set up a user account on Rackspace, fatcloud.lipid, and grant the user access to Rackspace [Cloud Files](http://www.rackspace.com/cloud/files/).

## Rackspace Cloud Server

* create a cloud user
* install cloudfuse
* configure and mount cloudfuse

Once the server is created and running, the Rackspace cloud panel will provide you with an IP address and root password to log into the machine.  SSH in using your favorite command line client, and then create a new shared user: `cloud`, that developers will SSH in as.
