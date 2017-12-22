# Building NIDAS on a Debian System

Note that [pre-built binary packages of NIDAS](https://github.com/ncareol/nidas/wiki/Raspian-on-Raspberry-Pi2#installing-nidas) are available for Pi 2s, and armel (Eurotech Viper and Titan) and armbe (Eurotech Vulcan), so building NIDAS on those systems is not necessary.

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
```sh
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
    scons BUILDS=host LINUX_MODULES=0 PREFIX=/usr/local install
```
The install step assumes you have write access to the PREFIX directory.  The LINUX_MODULES=0 setting turns off building of Linux kernel modules. These modules are currently on used on Eurotech Vipers, Titans and Vulcans.

# Cross building NIDAS for ARM from a Docker Container
1. Install docker on your system.
1. Install the _nidas-buildeol_ package from the eol repository. This package will create a _eol_ group (gid 1342) on your system, and will essure that the _eol_ group has read/write access to /opt/nidas. In this way you can install to /opt/nidas from within a docker container.
1. Login as a docker-enabled user. Note that adding docker privileges to a user can be a significant security issue.
1. cd to a nidas tree, cloned from git, then :
   ```sh
    scripts/run_docker_build.sh arch
   ```
    where arch is armel (Eurotech Viper or Titan), armhf (RPi2) or armbe (Eurotech Vulcan).  The docker image will be downloaded from the Docker Hub if necessary.
1. Within the docker container:
   ```sh
    cd nidas/srfc
    scons BUILDS=arch 
    scons BUILDS=arch PREFIX=/usr/local install
    exit
   ```
The last install step requires that you have write access to PREFIX. Add LINUX_MODULES=0 option when building for a Raspberry Pi 2.