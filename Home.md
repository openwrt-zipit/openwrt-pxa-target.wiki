# openwrt-zipit Wiki Contents

* [Introduction](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Home#introduction)
* [Installation](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Installation)
    1. [SD Card](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Installation#sd-card)
    1. [Internal Flash](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Installation#internal-flash)
* Basic Usage
    1. [First Boot Setup](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/First-Boot)
    1. [Keyboard Layout](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Keyboard-Layout)
        * [ebindkeys daemon](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Keyboard-Layout#ebindkeys-daemon)
    1. [Wireless Setup](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Wireless-Setup)
    1. [GMenu2X](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/GMenu2X)
    1. [OverlayFS](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/OverlayFS)
    1. [Installing Packages (opkg)](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/opkg)
* [Boot Process](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Boot-Process)
    1. [u-boot Bootloader](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Boot-Process#u-boot)
    1. [Pre-init](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Boot-Process#pre-init)
    1. [Init](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Boot-Process#init)
    1. [Init Scripts](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Boot-Process#init-scripts)
* [Development](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Development)
    1. [Build openwrt-zipit from source](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Development#Build-openwrt-zipit-from-source)
    1. [Compiling on the Zipit](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Development#Compiling-on-the-Zipit)
* Package Specific Info
    1. Gmu music player
    1. Links browser
    1. Netsurf browser

# Introduction

The bleeding edge openwrt-zipit distribution is based on openwrt trunk as of April, 27 2016. Openwrt trunk is also known as "bleeding edge" which is why this Zipit build has the same name. It has been modified to remove much of the default openwrt configuration and use a more bare bones busybox configuration. In addition, we have our own zipit-packages repository for games and other goodies not found in the regular openwrt distro. If you would like to try building your own rootfs or extra packages, [instructions for building](https://github.com/openwrt-zipit/openwrt-pxa-target "openwrt-zipit instructions") are available in the openwrt-pxa-target repo. The binary package repository is [hosted here](https://mozzwald.com/zipit/index.php?dir=openwrt%2Fbleeding_edge%2F "bleeding edge directory") at [mozzwald.com](http://mozzwald.com "mozzwald.com").

If you have questions not covered here there are some users on irc.freenode.net in channel #zipit that may be able to help. Use your favorite irc client or the [webchat interface](http://webchat.freenode.net/?channels=zipit&uio=MTE9MTU0c2) to join. Ask your question and stay in the channel; it may take some time to get a reply.