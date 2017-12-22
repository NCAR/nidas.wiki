# Getting NIDAS on Debian (For the truly impatient)
First download and install the eol-repo package. This package adds the EOL Debian repository to the list of those searched with the **apt-get** command.  It also adds a command **eol-apt-get** which only searches the EOL repository, which is useful on slow systems, where accessing the entire Debian repository can be time consuming.

    cd /tmp    
    curl ftp://ftp.eol.ucar.edu/pub/archive/software/debian/eol-repo.deb -o eol-repo.deb
    dpkg -i eol-repo.deb

    sudo apt-get update

    # install nidas for system type xxx, where xxx is rpi2, titan or viper
    sudo apt-get install nidas-xxxx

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
    scons BUILDS=arch install
    exit
   ```
The last install step requires that you have write access

# Building Nidas (Manually) on Debian
Standard building preqs are required:
```sh
    sudo apt get install build-essentials scons libxerces-c-dev devscripts debhelper flex subversion git
```

- NIDAS uses a custom version of [xmlrpcpp](http://svn.eol.ucar.edu/svn/eol/imports/xmlrpcpp).  Heaven forbid you are using this lib in another project as it is rather old and sorta stale. We picked the loser in the XML-RPC wars  :-(.

```sh
    git clone https://github.com/ncareol/xmlrpcpp.git
    pushd xmlrpcpp/xmlrpcpp
    sudo make prefix=/usr/local install
    sudo ldconfig
    popd
```
- After the pre-reqs are built, all that is needed is to run scons to get a working copy
```sh
    git clone https://github.com/ncareol/nidas.git
    pushd nidas/src
    scons
    scons install PREFIX=/usr/local
```
