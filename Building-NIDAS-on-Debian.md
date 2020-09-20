# Building NIDAS on a Debian System

Note that [[pre-built binary packages of NIDAS|Installing-NIDAS-on-Debian]]
are available for Intel/AMD 64 bit systems (amd64), Raspberry Pi 2s (armhf), Eurotech Viper and Titan (armel) and Eurotech Vulcan (armbe), and so building from NIDAS source is often not necessary.

Building NIDAS from scratch on the small Eurotech armel and armbe systems is practically impossible, due to limited CPU power and memory and the lack of native build tools.  If you do want to build NIDAS for these systems from source, it is recommended that you cross-build from an x86_64 system. Docker images are available for cross-builds, see [[Building NIDAS and Required Software from Docker|Building-NIDAS-and-Required-Software-from-Docker]].

```sh
    sudo apt-get install build-essential git curl

    # add EOL Debian repository
    cd /tmp    
    curl ftp://ftp.eol.ucar.edu/pub/archive/software/debian/eol-repo.deb -o eol-repo.deb
    sudo dpkg -i eol-repo.deb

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

