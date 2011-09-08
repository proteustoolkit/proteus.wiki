#How to install a buildbot buildslave

##Add a buildslave user to your system (optional)

If you have root access you may want to create a user (e.g. buildslave) so that the builders are running in a very simple user environment with tighter security

##Install virtualenv and create a virtual environment named buildslave

This step is so that you can easily install buildslave using the SYSTEM python and insulate it from whatever you are doing with other versions of Python (including periodically wiping them out). This virtual environment will persist and be used to run the buildslave. Download the tar ball of virtualenv and install it http://pypi.python.org/pypi/virtualenv

    wget http://pypi.python.org/packages/source/v/virtualenv/virtualenv-1.6.4.tar.gz
    tar xzvf virtualenv-1.6.4.tar.gz
    /usr/bin/python virtualenv-1.6.4/virtualenv.py --distribute buildslave-env

##Install the buildbot-slave Python package

    source buildslave-env/bin/activate.csh (our just source buildslave-python/bin/activate for bash)
    pip install buildbot-slave
    cd buildslave-env

##Set up a buildslave and start it

Send cekees@gmail.com the OS, compiler, and name of the machine where the buildslave will run. I'll send you back a line like the following:

    ./bin/buildslave create-slave proteusbasedir proteus.usace.army.mil:9989 lonestar pass

then start your buildslave:

    ./bin/buildslave start proteusbasedir

##Add your buildslave as a cron job (optional)

    crontab -e (add a line something like '@reboot buildbot start proteusbasedir')