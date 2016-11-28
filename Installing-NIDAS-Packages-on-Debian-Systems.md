# Getting Nida on Debian (For the truly impatient)
First download and install the eol-repo package. This package adds the EOL Debian repository to the list of those searched with the **apt-get** command.  It also adds a command **eol-apt-get** which only searches the EOL repository, which is useful on slow systems, where accessing the entire Debian repository can be time consuming.

    cd /tmp    
    curl ftp://ftp.eol.ucar.edu/pub/archive/software/debian/eol-repo.deb -o eol-repo.deb
    dpkg -i eol-repo.deb

    sudo apt-get update

    # install nidas for system type xxx, where xxx is rpi2, titan or viper
    sudo apt-get install nidas-xxxx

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
