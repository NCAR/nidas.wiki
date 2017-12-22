# Getting NIDAS on Debian (For the truly impatient)
First download and install the eol-repo package. This package adds the EOL Debian repository to the list of those searched with the **apt-get** command.  It also adds a command **eol-apt-get** which only searches the EOL repository, which is useful on slow systems, where accessing the entire Debian repository can be time consuming.

    cd /tmp    
    curl ftp://ftp.eol.ucar.edu/pub/archive/software/debian/eol-repo.deb -o eol-repo.deb
    dpkg -i eol-repo.deb

    sudo apt-get update

    # install nidas for system type xxx, where xxx is rpi2, titan or viper
    sudo apt-get install nidas-xxxx

