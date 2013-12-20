Here are some short tutorials on buildbot: 

* http://docs.buildbot.net/current/tutorial/firstrun.html
* http://docs.buildbot.net/current/tutorial/fiveminutes.html

## Add a buildslave user to your system (optional)

If you have root access you may want to create a user (e.g. buildslave) so that the builders are running in a very simple user environment with tighter security.  

## Install virtualenv and create a virtual environment named buildslave (options)

If you don't have root access, you will want to isolate your buildslave from your working proteus. The virtualenv package allows you to clone the system python and install packages into that cloned environmnet. This virtual environment will persist and be used to run the buildslave. Download the tar ball of virtualenv and install it http://pypi.python.org/pypi/virtualenv

    wget http://pypi.python.org/packages/source/v/virtualenv/virtualenv-X.X.tar.gz
    tar xzvf virtualenv-X.X.tar.gz
    /usr/bin/python virtualenv-X.X/virtualenv.py --distribute buildslave-env

##Install the buildbot-slave Python package

Activate your virtual environment and install buildbot-slave

    source buildslave-env/bin/activate # or activate.csh for csh/tcsh
    pip install buildbot-slave
    cd buildslave-env

##Set up a buildslave and start it

Send cekees@gmail.com the OS, compiler, PROTEUS_ARCH, and NAME of the machine where the buildslave will run. I'll send you back a line like the following:

    buildslave create-slave proteusbasedir proteus.usace.army.mil:9989 NAME PASSWORD

then start start your buildslave:

    buildslave start proteusbasedir

Note that the running buildslave inherits the current environment.

##Add your buildslave as a cron job (optional)


On linux something like the following will work.

    crontab -e 

Add a line something like 

    @reboot ${HOME}/buildslave-env/bin/buildbot start ${HOME}/buildslave-env/proteusbasedir

On Mac OS X create a file /Library/LaunchAgents/buildslave.plist like this one

[buildslave.plist](https://gist.github.com/cekees/8057750)

and add the following line (create file if necessary) to /etc/launchd.conf

    load /Library/LaunchAgents/buildslave.plist