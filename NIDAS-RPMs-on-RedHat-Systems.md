## Enabling EOL RPM Repository on RHEL

See [NIDAS Packages](https://github.com/ncareol/nidas/wiki/NIDAS-Packages) and [Adding access to EOL RPM repository](https://github.com/ncareol/nidas/wiki/NIDAS-Packages#adding-access-to-eol-rpm-repository)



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