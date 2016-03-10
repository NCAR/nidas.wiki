## Installing Debian on Pi2

See the instructions at [http://sjoerd.luon.net/posts/2015/02/debian-jessie-on-rpi2/](http://sjoerd.luon.net/posts/2015/02/debian-jessie-on-rpi2/).

From that site, download jessie-rpi2-20150705.img.gz

### Installing Debian on micro-SD from RedHat Linux

1. Install bmaptool. This wasn't trivial.  I need to add more instructions here.
1. Insert micro-SD. On my system it was recognized as /dev/mmcblk0, and existing partitions were automatically mounted. All partitions must be unmounted before proceeding
1. mount | fgrep mmcblk0 | awk '{print $1}'
1. umount /dev/mmcblk0p1
1. unmount ...
1. bmaptool copy --nobmap jessie-rpi2-20150705.img.gz /dev/mmcblk0

Plug SD into Pi 2. Boot with either a HDMI/USB monitor/keyboard or a serial console.

Re-create ssh keys:

    rm /etc/ssh/ssh_host_*_key*
    dpkg-reconfigure openssh-server

Login as root, add additional packages:

    apt-get update
    apt-get install chrony

However, unfortunately chrony does not run, dying with a "adjtimex" error.  So the above image needs some fixes.  I am building a new kernel in package form to fix it.  



    