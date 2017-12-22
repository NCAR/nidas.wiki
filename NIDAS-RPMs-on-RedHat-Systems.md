## Enabling EOL RPM Repository on RHEL

If you have a Red Hat Enterprise system, Scientific Linux or CentOS, install the eol-repo-epel package (EPEL=Extra Packages for Enterprise Linux):

    sudo rpm -ihv \
    http://www.eol.ucar.edu/software/rpms/eol-repo-epel-1-3.noarch.rpm

This will install a YUM repository file on your system called /etc/yum.repos.d/eol-epel.repo.  Currently, packages for 64 bit, RHEL6 and 7 are available.

## Enabling EOL Repository on Fedora

If you have a Fedora system, install the eol-repo-fedora package, as root or using sudo:

    sudo rpm -ihv \
    http://www.eol.ucar.edu/software/rpms/eol-repo-fedora-1-3.noarch.rpm

The YUM repository file is called /etc/yum.repos.d/eol-fedora.repo. Generally packages will be available for the most recent two versions of 64-bit Fedora, though it may take a month or so after the release of a new version.

## Installing NIDAS on RedHat
After enabling the repository, use yum (or dnf on more recent Fedora systems):

    sudo yum install nidas

If you plan to develop software using the NIDAS headers and libraries:

    sudo yum install nidas-devel

The nidas package will create a directory tree at /opt/nidas, owned by root.  To do your own installs from scons, you will need, at least, group write permission on /opt/nidas. The package nidas-build, contains /etc/default/nidas-build, where you can specify the desired ownership of /opt/nidas, with the BUILD_USER and BUILD_GROUP variables.

    sudo yum install nidas-build

Then set BUILD_GROUP:

    sudoedit  /etc/default/nidas-build

Or, you can install the package **nidas-buildeol**, which will create an **eol** group, gid 1342, and sets BUILD_GROUP to **eol** in /etc/default/nidas-build

After the next install of the nidas packages the permissions on /opt/nidas will be updated.