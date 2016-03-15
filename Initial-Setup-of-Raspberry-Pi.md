## Raspberry Pi2 Specs
ARMv7 Processor, BCM2709, 4 cores
DRAM:  944 MiB
## Installing Debian on Pi2

I've tried two ways of installing Debian Linux on a Pi2:

* [Debian 8 armhf distribution](https://github.com/ncareol/nidas/wiki/Installing-Debian-8-armhf-on-Pi2)
  * Advantages: built for ARMv7 (RPi2), so it can use packages supported directly by Debian
  * Disadvantages: crashes in kernel builds, /proc/cpuinfo only lists one processor, one person's hack
* [Raspian on RPi2](https://github.com/ncareol/nidas/wiki/Raspian-on-Raspberry-Pi2)
  * Built for ARMv6 (RPi1) by [raspberrypi.org](https://www.raspberrypi.org/), adapted from Debian 8
  * However, [ARMv6 vs ARMv7 on RPi2](http://www.mikronauts.com/raspberry-pi/raspberry-pi-2-raspbian-vs-linero-armv6-vs-armv7/) indicates there isn't much of a disadvantage in running ARMv6 code on ARMv7.
  * Advantages: works!

As of this writing, I'm suggesting the Raspbian approach, but keeping the info about the Debian 8 armhf image for future reference.

## [Installing NIDAS on Pi2](https://github.com/ncareol/nidas/wiki/Installing-NIDAS-on-Debian-(e.g.-Raspberry-Pi2))