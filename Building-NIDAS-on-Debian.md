# Building NIDAS on a Debian System

Note that [pre-built binary packages of NIDAS](https://github.com/ncareol/nidas/wiki/Installing-NIDAS-on-Debian) are available for Pi 2s, and armel (Eurotech Viper and Titan) and armbe (Eurotech Vulcan), so building NIDAS on those systems is not necessary (and practically impossible on armel and armbe, due to limited CPU power and memory).  If you do want to build NIDAS for these systems from source, it is recommended that you use a virtual machine or docker container on an x86_64 system.  See [Building NIDAS for ARM from Docker](https://github.com/ncareol/nidas/wiki/Cross-building-NIDAS-for-ARM-from-Docker).

```sh
    sudo apt-get install build-essential git curl

    # add EOL Debian repository
    cd /tmp    
    curl ftp://ftp.eol.ucar.edu/pub/archive/software/debian/eol-repo.deb -o eol-repo.deb
    dpkg -i eol-repo.deb

    # installing nidas-build will pull in necessary development packages
    sudo apt-get update
    sudo apt-get install nidas-build nidas-min

    cd my_work_space
    git clone http://github.com/ncareol/nidas
    cd nidas/src
    scons BUILDS=host LINUX_MODULES=0

    # install to PREFIX=/opt/nidas
    scons BUILDS=host LINUX_MODULES=0 install

    # or install to somewhere else
    scons BUILDS=host LINUX_MODULES=0 PREFIX=/usr/local install
```
The install step assumes you have write access to the PREFIX directory.  The LINUX_MODULES=0 setting turns off building of Linux kernel modules. These modules are currently only used on Eurotech Vipers, Titans and Vulcans.

