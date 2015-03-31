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

# User's Installation

Note that this assumes the server configuration (described below) is already complete.  Again, for the purposes of the guide we assume that you are using a server named `fatcloud`, your shared user name is `cloud.lipid`, and that you have been granted access to this account via a shared password or through your SSH key.

In this section, you will install git-fat, configure it for your repository if this has not already been done, and upload a test "heavy binary" file to your repository.

## Installing git-fat

Note there are two incompatible versions of `git-fat` currently available.  The official version is at https://github.com/jedbrown/git-fat.  The easiest way to install it is through HashDist, but you can also manually install it from the command line:

```
git clone https://github.com/jedbrown/git-fat
sudo install -m 755 git-fat/git-fat /usr/local/bin/git-fat
```

Once `git-fat` is installed, head to your repository to modify (or create if they don't exist) top-level `.gitattributes` and `.gitfat` files.

Edit .gitattributes with glob-patterns for "fatty" files that you want saved in your fat store instead of your Git repository.  Here's an example `.gitattributes` file:

```
*.h5 filter=fat -crlf
*.png filter=fat -crlf
*.jpg filter=fat -crlf
*.gz  filter=fat -crlf
```

Now you need to configure `git-fat` to tell it where your fat store is.  Here's an example `.gitfat` file:

```
[rsync]
remote = fatcloud:cloud-fat/repo
```

This assumes that your SSH configuration defines the IP and username for the `fatcloud` host, the CloudFUSE partition is mounted as `cloud-fat`, and that your object store for this repository is named `repo`.

Now enter the following to initialize `git-fat`:

```
git fat init
```

If everything is configured correctly, you should now be able to add and commit "fatty" files.  They are not automatically synchronized to the remote server on `git push/pull`.  Whenever you need to upload or download fatty files, use one of:

```
git fat push
git fat pull
```

More information on `git-fat` is located in the [repository's documentation](https://github.com/jedbrown/git-fat).

# Administrator's Installation

## Rackspace Cloud

If you have your own server, you can skip this step.

For the purposes of this guide, we assume the name of your server is `fatcloud` and that you will create a user on the system named `fatcloud_lipid`.  Our developers built a 512 MB [cloud server](http://www.rackspace.com/knowledge_center/article/learn-more-about-cloud-servers) instance using an Ubuntu 14.10 image on Rackspace, but a recent Linux image should work.  The server cost (at the time of this writing), $6.50 a month.  While you're in your control panel, you also need to set up a user account on Rackspace, fatcloud_lipid, and grant the user Admin access to Rackspace [Files](http://www.rackspace.com/cloud/files/).

## Remote Server

* create a local user
* install cloudfuse
* configure and mount cloudfuse

### local user

Once the server is created and running, the Rackspace cloud panel will provide you with an IP address and root password to log into the machine.  SSH in as root using your favorite command line client, and then create a new shared user *on the server*: `fatcloud_lipid`, that developers will SSH in as.  

### cloudfuse

The next steps install cloudfuse, which allows you to treat Rackspace's high availability Cloud Files store like a local file system.  You can skip these steps if you have access to your own storage on your remote server.  

On Ubuntu, you'll need to use apt-get (as root@cloud) to install several cloudfuse prerequisites:

```
apt-get update
apt-get install build-essential libcurl4-openssl-dev \
                libxml2-dev libssl-dev libfuse-dev pkg-config git
```

**Warning: You will probably need to adjust the installation based on your exact server configuration.  If you're having trouble here or with the build, get in touch :)**

Now the following commands should work (as root@cloud):

```bash
git clone https://github.com/redbo/cloudfuse.git
cd cloudfuse
./configure
make
make install
```

### configure cloudfuse

Now as the fatcloud_lipid user on cloud, (fatcloud_lipid@fatcloud), you'll configure and mount the cloudfuse drive.  Your file should look something like this:

```
username=fatcloud_lipid
api_key=PUT_YOUR_API_KEY_HERE
use_snet=true
region=PUT_YOUR_REGION_CODE_HERE
```

The region code should just be three letters.  Our cloud server is based in Virginia, so our region code is `IAD`.  Use the `fatcloud_lipid` API key (NOT your primary account API key), which you can obtain from the Rackspace user management panel.  The `use_snet` flag is important, as it saves you from paying bandwidth costs between your Rackspace server and the Rackspace Cloud Files store.

If you've installed and configured everything correctly, the following set of commands should work

```bash
mkdir ~/cloud-fat
cloudfuse ~/cloud-fat
```

You can test your setup by creating a directory (not a file!) in `~/cloud-fat`, and then putting a file in that directory.  For example:

```bash
mkdir ~/cloud-fat/test-dir
echo "test stuff" > ~/cloud-fat/test-dir/fat.txt
```

If everything is working correctly, you should see a new container named `test-dir` appear in your Rackspace Cloud Files panel, and it should contain `fat.txt`.

You are now ready to configure `git-fat` on your developer's systems.  See the user's guide above.