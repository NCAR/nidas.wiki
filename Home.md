**NIDAS: NCAR InSitu Data Acquisition Software**

# Introduction
See [[Introduction]].

# API Documentation

Source API documentation is available at: https://www.eol.ucar.edu/software/nidas/doxygen/html/.

Also see the **nidas-doxygen** package at [NIDAS Packages](https://github.com/ncareol/nidas/wiki/NIDAS-Packages), which places doxygen html files on /opt/nidas/doxygen/html.

# NIDAS on RedHat x86_64 Systems

## Installing pre-built RPMs
 * [[Installing NIDAS on RedHat|Installing-NIDAS-on-RedHat]]

## Building NIDAS on RedHat
 * [[Building NIDAS on RedHat|Building-NIDAS-on-RedHat]]
 * [[Cross-building NIDAS for ARM from Docker|Building-NIDAS-and-Required-Software-from-Docker]]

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
 * [[Installing NIDAS on Debian|Installing-NIDAS-on-Debian]]

## Building NIDAS on Debian

 * [[Building NIDAS on Debian|Building-NIDAS-on-Debian]]
 * [[Building NIDAS from Docker|Building-NIDAS-and-Required-Software-from-Docker]]

## Time Tags
 * Some notes on NIDAS time tagging: [[doc/timetags.md|https://github.com/ncareol/nidas/blob/master/doc/timetags.md]]