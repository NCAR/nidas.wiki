## Summary List
The following packages are available on EOL repositories for installation on RedHat and Debian (jessie) systems:

* nidas-min: Run-time linker configuration (/etc/ld.so.conf.d/nidas.conf) and nidas.pc pkg-config file for NIDAS
* nidas-libs: NIDAS shareable libraries
* nidas: The main package of NIDAS binaries, also installs nidas-libs, nidas-min

* nidas-devel: NIDAS header files, symbolic links to shareable libraries and nidas.pc pkg-config file, to support building software using NIDAS
* nidas-daq: Contains /etc/default/nidas-daq, specifying the user name for running data acquisition processes, and udev rules to provide read/write permission on devices such as /dev/ttyS* and /dev/usbtwod* which may be used for data acquisition.
* nidas-build: Contains software development prerequisites for building NIDAS from source, and maintains read/write permissions on /opt/nidas using the settings in /etc/default/nidas-build.
* nidas-buildeol: Installs nidas-build, creates eol(1342) group and sets BUILD_GROUP=eol in /etc/default/nidas-build
* nidas-autocal: NCAR/EOL/RAF autocal program, RedHat systems only.
* nidas-configedit: NCAR/EOL/RAF connfiguration editor. RedHat systems only

### Debian NIDAS packages for specific architectures

* nidas-modules-\*: Linux kernel modules for NIDAS, used on PC104 systems, and for USB TwoD acquisition. "*" is titan, viper, amd64 or rpi2
* nidas-viper: nidas, nidas-modules-viper and pxaregs  for installation on Eurotech Viper.
* nidas-titan: nidas, nidas-modules-titan and pxaregs for installation on Eurotech Titan.
* nidas-rpi2: nidas and nidas-modules-rpi2 for Raspberry Pi2

## Adding access to EOL Debian package repository
```sh
cd /tmp    
curl ftp://ftp.eol.ucar.edu/pub/archive/software/debian/eol-repo.deb -o eol-repo.deb
dpkg -i eol-repo.deb
```

## Adding access to EOL RPM repository
If you have a Red Hat Enterprise system, Scientific Linux or CentOS, install the eol-repo-epel package (EPEL=Extra Packages for Enterprise Linux):

```sh
sudo rpm -ihv \
http://www.eol.ucar.edu/software/rpms/eol-repo-epel-1-3.noarch.rpm
```

On Fedora:
```sh
sudo rpm -ihv \
http://www.eol.ucar.edu/software/rpms/eol-repo-fedora-1-3.noarch.rpm
```

The YUM repository file is called /etc/yum.repos.d/eol-fedora.repo. Generally packages will be available for the most recent two versions of 64-bit Fedora, though it may take a month or so after the release of a new version.