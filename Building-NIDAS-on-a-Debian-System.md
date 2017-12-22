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

# Cross building NIDAS for ARM from a Docker Container

NIDAS for ARM systems can be built from within a Docker container.
## Setup Docker

Note that running docker on your system may raise security concerns. Check with your sys admin.

Install docker on your system, create the docker group, start the daemon:
```sh
# On RedHat
sudo yum install docker    # if it's not installed already
sudo groupadd docker       # if no docker group on system

sudo systemctl enable docker
sudo systemctl start docker

# Add yourself to docker group
sudo usermod -a -G docker $USER
# logout and back in or do:
newgrp docker
```

## Building NIDAS from docker container
1. cd to a nidas tree, cloned from git, then :
   ```sh
    scripts/run_docker_build.sh arch
   ```
    where arch is "armel" (Eurotech Viper or Titan), "armhf" (RPi2) or "armbe" (Eurotech Vulcan). The docker image will be downloaded from the Docker Hub if necessary.
1. Within the docker container:
   ```sh
    cd nidas/src
    scons BUILDS=arch 
    exit
   ```
In the scons step, add a LINUX_MODULES=0 option when building for a Raspberry Pi 2, since we don't yet have support for building the NIDAS kernel modules for a Pi 2.

The scons build a will create binaries in a **nidas/src/buildXXX** directory, where XXX is **_armbe** or **_armhf**, or an empty string if building for the native architecture.

The docker container is run as user **builder**, uid 1000, group **eol**, gid 1342. That user must have read/write access to the NIDAS tree in order to do the build.  You could give full world read/write access to the nidas tree, or create an **eol** (1342) group and provide read/write to **eol**.  Installing the **nidas-buildeol** package on your host from the eol repository will create the **eol** group.

The usual place to install NIDAS binaries is to **/opt/nidas**, which is available as a bind mount within the docker container. If you have installed the **nidas-buildeol** package **/opt/nidas** will also be writable by the **eol** group. In this way you can install the binaries to **/opt/nidas** from within the docker container:
```sh
scons BUILDS=arch install
```