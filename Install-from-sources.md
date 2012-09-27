Install some prerequisites: (execute as root user)

    # yum install redhat-lsb make gcc gcc-c++ zlib-devel libevent-devel libevent ncurses-devel\
    libcurl-devel wget libtool openssl-devel bzip2-devel xorg-x11-server-Xvfb


Grab the sources: 

    # cd /usr/local/src/
    # git clone https://github.com/capensis/canopsis.git
    # cd canopsis
    # git submodule init
    # git submodule update

Switch to development branch:

    # git checkout develop

Build and install 

    # cd /usr/local/src/canopsis/sources
    # ./build-install.sh

Verify installation: (execute as canopsis user)

    $ /opt/canopsis/opt/canotools/functional-test.py

Launch canopsis 

    $ hypcontrol start

Load canopsis webUI: (root:root)

    http://127.0.0.1:8082/  

AMQP management UI: (guest:guest)

    http://127.0.0.1:55672/mgmt

Uninstall canopsis: (execute as root)

    # pkill -9 -u canopsis	
    # userdel canopsis	
    # rm -Rf /opt/canopsis	
    # rm /etc/init.d/canopsis
