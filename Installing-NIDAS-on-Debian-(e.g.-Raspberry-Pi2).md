## Installing NIDAS on Debian

Add the eol Debian repository, download and install the signing key, and apt-get the package:
    
    echo "deb ftp://ftp.eol.ucar.edu/pub/archive/software/debian/ jessie main" > /tmp/eol.list
    sudo cp /tmp/eol.list /etc/apt/sources.list.d
    curl ftp://ftp.eol.ucar.edu/pub/archive/software/debian/conf/eol-prog.gpg.key | sudo apt-key add -

    sudo apt-get update

    sudo apt-get install nidas
