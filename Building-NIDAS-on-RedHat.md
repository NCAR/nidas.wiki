1. Enable the EOL RPM repository as described in  [NIDAS RPMs on RedHat](https://github.com/ncareol/nidas/wiki/NIDAS-RPMs-on-RedHat-Systems)

1. Install these packages:

    ```sh
    sudo yum install nidas-build nidas-min

    ```
1.  Clone the NIDAS tree from GitHub:

    ```sh
    mkdir git
    cd git
    git clone http://github.com/ncareol/nidas
    ```
1. Build with scons:
    ```sh
    cd nidas/src
    scons BUILDS=host

    # install to PREFIX=/opt/nidas
    scons BUILDS=host install

    # or install to somewhere else
    scons BUILDS=host LINUX_MODULES=0 PREFIX=/usr/local install
    ```