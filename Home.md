**NIDAS: NCAR In-situ Data Acquisition Software**

# NIDAS on RedHat x86 64 bit Systems

 * [Installing NIDAS on RedHat x86_64 Systems](https://github.com/ncareol/nidas/wiki/NIDAS-RPMs-on-RedHat-Systems)
 * [Building NIDAS on RedHat](https://github.com/ncareol/nidas/wiki/Building-NIDAS-on-RedHat)
 * [Cross-building NIDAS from Docker](https://github.com/ncareol/nidas/wiki/Cross-building-NIDAS-for-ARM-from-a-Docker-Container)

# NIDAS on Debian Systems

## Raspberry Pi, ARMv7

Debian 8 has very good support for the _armhf_ architecture. The Pi 2 is an ARMv7 _armhf_.  The Pi 1 is an ARMv6, and requires Raspbian packages, since ARMv6 is not compatible with Debian _armhf_ binaries.

Based on a hunch that the wider Debian _armhf_ distribution will have a longer lifetime than Raspbian, we have chosen to standardize on _armhf_ and so are using Pi 2's for NIDAS rather than Pi 1s. 

 * [Initial Setup of Raspberry Pi 2](https://github.com/ncareol/embedded-linux/wiki/Setting-up-a-Raspberry-Pi-2-B)

## ARMv5 Systems
Our older systems are ARMv5, with PC104 expansion buses.

 * [ARMv5 systems at EOL](https://github.com/ncareol/embedded-linux/wiki/ARMv5-Systems-at-NCAR-EOL)

## Installing pre-built NIDAS packages on Debian

This following procedure applies to Debian x86_64, ARMv7 and ARMv5 systems.
 * [Installing NIDAS on Debian](https://github.com/ncareol/nidas/wiki/Installing-NIDAS-Packages-on-Debian-Systems)

### Building NIDAS from source

 * [Building NIDAS on Debian](https://github.com/ncareol/nidas/wiki/Building-NIDAS-on-a-Debian-System)
 * [Cross-building NIDAS from Docker](https://github.com/ncareol/nidas/wiki/Cross-building-NIDAS-for-ARM-from-a-Docker-Container)

# Summary of NIDAS Packages

The following packages are available for installation on RedHat and Debian (jessie) systems:

* nidas-min: Run-time linker configuration (/etc/ld.so.conf.d/nidas.conf) and pkgconfig file for NIDAS
* nidas-build: Contains software development prerequisites for building NIDAS, and maintains permissions on /opt/nidas using the settings in /etc/default/nidas-build.
* nidas-buildeol: Create eol(1342) group and sets BUILD_GROUP=eol in /etc/default/nidas-build
* nidas-libs: NIDAS shareable libraries
* nidas: The main package of NIDAS binaries, installing will also install nidas-libs, nidas-min
* nidas-modules: Linux kernel modules for NIDAS, used on PC104 systems, and for USB TwoD acquisition.
* nidas-devel: NIDAS header files, and shareable libraries with symbolic links for building software using NIDAS
* nidas-daq: Contains /etc/default/nidas-daq, specifying the user name for running data acquisition processes, and udev rules to provide read/write permission on devices such as /dev/ttyS* and /dev/usbtwod* which may be used for data acquisition.
* nidas-autocal: NCAR/EOL/RAF autocal program
* nidas-configedit: NCAR/EOL/RAF connfiguration editor.
