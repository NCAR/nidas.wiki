Welcome to the nidas wiki!

## NIDAS RPMs for RedHat Systems
### Enabling EOL RPM Repository on RHEL

If you have a Red Hat Enterprise system, Scientific Linux or CentOS, install the eol-repo-epel package (EPEL=Extra Packages for Enterprise Linux):

    sudo rpm -ihv \
    http://www.eol.ucar.edu/software/rpms/eol-repo-epel-1-3.noarch.rpm

This eol-repo-epel package contains a YUM repository file on your system called /etc/yum.repos.d/eol-epel.repo.

### Enabling EOL Repository on Fedora

If you have a Fedora system, install the eol-repo-fedora package, as root or using sudo:

    sudo rpm -ihv \
    http://www.eol.ucar.edu/software/rpms/eol-repo-fedora-1-3.noarch.rpm

eol-repo-fedora contains a YUM repository file on your system called /etc/yum.repos.d/eol-fedora.repo.

### Installing NIDAS on RedHat
After enabling the repository, use yum (or dnf on more recent Fedora systems):

    yum install nidas

If you plan to develop software using the NIDAS headers and libraries:

    yum install nidas-devel

The nidas package will create a directory tree at /opt/nidas, owned by root.  To do your own installs from scons, you will need, at least, group write permission on /opt/nidas. The package nidas-build, contains /etc/default/nidas-build, where you can specify the desired ownership of /opt/nidas, with the BUILD_USER and BUILD_GROUP variables.

    yum install nidas-build

The set BUILD_GROUP:

    sudoedit  /etc/default/nidas-build

After the next install of the nidas packages the permissions on /opt/nidas will be updated.

## NIDAS on Raspberry Pi

 * [Initial Setup of Raspberry Pi](https://github.com/ncareol/nidas/wiki/Initial-Setup-of-Raspberry-Pi)
 * [Building NIDAS](https://github.com/ncareol/nidas/wiki/Building-NIDAS-on-RPi2)