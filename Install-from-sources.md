## Requirements

Install requirements with ```root``` user.

### Debian Like:

    apt-get update
    apt-get install sudo git-core libcurl4-gnutls-dev libncurses5-dev python

### Redhat Like:

Disable some services

    ## Disable SELinux and Firewall
    setenforce 0
    chkconfig iptables off
    chkconfig ip6tables off
    chkconfig qpidd off
    service iptables stop
    service ip6tables stop
    service qpidd stop
    
Install some packages

    yum install wget make redhat-lsb gcc gcc-c++ zlib-devel ncurses-devel git libcurl-devel

Install xorg-x11-server-Xvfb

    yum install xorg-x11-server-Xvfb

If package ```xorg-x11-server-Xvfb 1.10.4-6``` not found, you can try:

    wget http://vault.centos.org/6.2/os/x86_64/Packages/xorg-x11-server-Xvfb-1.10.4-6.el6.x86_64.rpm
    yum localinstall xorg-x11-server-Xvfb-1.10.4-6.el6.x86_64.rpm

## Download sources

Clone git repository:

    git clone https://github.com/capensis/canopsis.git
    cd canopsis

Available branches are:

- ``master``: the more stable version of canopsis Sakura
- ``rc``: the future of the master version, contains new features. This branch should be almost stable
- ``develop``: nightly build with latests complete feature. This branch can carry bugs that have to be fixed for new rc release.

And then retrieve the dependencies:

    git submodule init
    git submodule update

## Build and install
    
    cd canopsis/source/folder
    sudo ./build-install.sh

If build failed, you can see logs in ```log/``` directory.

## Start Canopsis

Log in ```canopsis``` and start it:

    sudo su - canopsis
    hypcontrol start

Check everything started properly:

    hypcontrol status

Now you can login on WebUI: `http://server_adress:8082` (Login: `root`, Password: `root`)

## Check installation

You can verify installation: (in ```canopsis``` environment)

    python opt/canotools/functional-test.py