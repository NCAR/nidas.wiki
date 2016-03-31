# Building NIDAS on a Debian System

Note that [pre-built binary packages of NIDAS](https://github.com/ncareol/nidas/wiki/Raspian-on-Raspberry-Pi2#installing-nidas) are available for Pi 2s, so building NIDAS on those systems is not necessary.

This is the procedure to follow if you want to build NIDAS from source.

Create a regular, non-root user, in this case "daq", or use any account name you want. Add it to the sudo group:

    addgroup daq
    adduser --ingroup daq daq
    apt-get install sudo
    adduser daq sudo
    
    # Set user as owner of /opt/nidas
    mkdir /opt/nidas
    chown daq.daq /opt/nidas


The following instructions download software packages from the internet to the Pi, so this assumes it is "on the net", typically booted as a DHCP client behind a router.

Login as the user you created above, then:

    sudo apt-get install build-essential git curl scons libxerces-c-dev \
        libbluetooth-dev libbz2-dev libgsl0-dev libcap-dev

    # add EOL Debian repository
    cd /tmp    
    curl ftp://ftp.eol.ucar.edu/pub/archive/software/debian/eol-repo.deb -o eol-repo.deb
    dpkg -i eol-repo.deb

    # this may not be necessary
    # curl ftp://ftp.eol.ucar.edu/pub/temp/users/maclean/debian/conf/eol-prog.gpg.key | sudo apt-key add -

    # get eol-scons and xmlrpc++ from EOL repo
    sudo apt-get update
    sudo apt-get install eol-scons xmlrpc++-dev

    mkdir git
    cd git
    git clone http://github.com/ncareol/nidas
    cd nidas/src
    scons BUILDS=host LINUX_MODULES=0
    scons BUILDS=host LINUX_MODULES=0 install





 