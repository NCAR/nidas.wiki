
## Setup Docker

Note that running docker on your system may raise security concerns. Check with your sys admin.

### Setup on RedHat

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

### Setup on Debian
TODO

## Building libxmlrpc++
### Setup for svn checkout of xmlrpcpp
   For access via ssh from outside the firewall, setup a LocalForward in the .ssh/config for coming in through gate:

```file
host gate
    HostName gate.ucar.edu

host barolo
    ...
    ProxyJump gate
    LocalForward 30080 svn.eol.ucar.edu:80
```

Configure localhost:30080 as a proxy host for subversion, in .subversion/servers

```file
[groups]
    EOL = svn.eol.ucar.edu
[EOL]
    http-proxy-host = localhost
    http-proxy-port = 30080
```

Checkout

```
svn checkout http://svn.eol.ucar.edu/svn/eol/imports/xmlrpcpp
cd xmlrpcpp/trunk
```

1. Run docker image

    ./run_docker_build.sh vortex
1. Within container, build libxmlrpc++ package

    ./build_dpkg_std.sh /tmp i386
1. Install packages to repository

    reprepro -V -b /net/ftp/pub/archive/software/debian -A i386 includedeb xenial /tmp/*.deb

## Building NIDAS from Docker container

By default the docker containers are run as user **builder**, uid 1000, and group **eol**, gid 1342. That user must have read/write access to the NIDAS tree in order to do the build.  You could give full world read/write access to the nidas tree, or create an **eol** (1342) group and provide read/write to **eol**.  Installing the **nidas-buildeol** package on your host from the eol repository will create the **eol** group.

1. Clone the nidas tree from GitHub, make writable by **eol** group:
    ```sh
    cd my_work_space
    git clone http://github.com/ncareol/nidas
    chgrp -R eol nidas
    chmod -R g+wrs nidas
    ```
1. cd to nidas, start the Docker container:
   ```sh
    cd nidas
    scripts/run_docker_build.sh arch
   ```
    where arch is "armel" (Eurotech Viper or Titan), "armhf" (RPi2), "armbe" (Eurotech Vulcan) or "vortex" (Vortex86DX3). The appropriate docker image will be downloaded from the Docker Hub if necessary.
1. Within the docker container:
   ```sh
    cd nidas/src
    # if cross-building for armel, armhf or armbe
    scons BUILDS=arch
    # building for Vortex is a native build
    scons
    exit
   ```
In the scons step, add a LINUX_MODULES=0 option when building for a Raspberry Pi 2, since we don't yet have support for building the NIDAS kernel modules for a Pi 2.

The scons build a will create binaries in a **nidas/src/buildXXX** directory, where XXX is **_armel**, **_armhf**, **_armbe**, or just **_** for native builds.

The usual place to install NIDAS binaries is to **/opt/nidas**, which is available as a bind mount within the docker container. If you have installed the **nidas-buildeol** package, **/opt/nidas** will be writable by the **eol** group. In this way you can install the binaries to **/opt/nidas** from within the docker container:

   ```sh
   scons BUILDS=arch install
   ```