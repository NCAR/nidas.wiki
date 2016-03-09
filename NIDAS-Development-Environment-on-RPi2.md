# Setup Development Environment for NIDAS on RPi.

Create a mortal user, in this case "daq", or use any account name you want. Add it to the sudo group:

    addgroup daq
    adduser --ingroup daq daq
    apt-get install sudo
    adduser daq sudo

Login as "daq".

    sudo apt-get install build-essential git scons libxerces-c-dev gsl
    mkdir git
    cd git
    git clone http://github.com/ncareol/nidas




 