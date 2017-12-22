# Building NIDAS on a Debian System

Note that [pre-built binary packages of NIDAS](https://github.com/ncareol/nidas/wiki/Installing-NIDAS-Packages-on-Debian-Systems) are available for Pi 2s, and armel (Eurotech Viper and Titan) and armbe (Eurotech Vulcan), so building NIDAS on those systems is not necessary.

This is the procedure to follow if you want to build NIDAS from source.

It's wise to use a non-root user instead of doing everything from the root account. Here are commands to add a user named "daq" (or use any account name you want), and add it to the sudo group:

```sh
    addgroup daq
    adduser --ingroup daq daq
    apt-get install sudo
    adduser daq sudo
    
    # Set user as owner of /opt/nidas
    mkdir /opt/nidas
    chown daq.daq /opt/nidas
```

The following instructions download software packages from Debian servers on the internet, so your system must be "on the net", typically as a DHCP client behind a router.

Login as the user you created above, then:
```sh
    sudo apt-get install build-essential git curl scons libxerces-c-dev \
        libbluetooth-dev libbz2-dev libgsl0-dev libcap-dev

    # add EOL Debian repository
    cd /tmp    
    curl ftp://ftp.eol.ucar.edu/pub/archive/software/debian/eol-repo.deb -o eol-repo.deb
    dpkg -i eol-repo.deb

    # get eol-scons and xmlrpc++ from EOL repo
    sudo apt-get update
    sudo apt-get install eol-scons xmlrpc++-dev

    mkdir git
    cd git
    git clone http://github.com/ncareol/nidas
    cd nidas/src
    scons BUILDS=host LINUX_MODULES=0

    # install to PREFIX=/opt/nidas
    scons BUILDS=host LINUX_MODULES=0 install

    # or install to somewhere else
    scons BUILDS=host LINUX_MODULES=0 PREFIX=/usr/local install
```
The install step assumes you have write access to the PREFIX directory.  The LINUX_MODULES=0 setting turns off building of Linux kernel modules. These modules are currently only used on Eurotech Vipers, Titans and Vulcans.

