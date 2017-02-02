# Default Installed Programs
A small selection of useful programs are pre-installed and available from the [gmenu2x](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/GMenu2X#default-installed-programs) menu.

# root Password
In openwrt-zipit you are the root user and by default there is no password set for root. You should change the password first with the `passwd` command line utility.

# Timezone
The timezone can be set in _/etc/TZ_. First, get your TZ String from the [openwrt wiki list](https://wiki.openwrt.org/doc/uci/system#time_zones). Then edit _/etc/TZ_ with your preferred text editor (nano or vi are preinstalled) and type the TZ string and save it. You can also echo it directly from the command line like this: `echo "CST6CDT,M3.2.0,M11.1.0" > /etc/TZ`. The _htpdate_ daemon should be pre-installed and will automatically set the clock after [connecting to wireless](https://github.com/openwrt-zipit/openwrt-pxa-target/wiki/Wireless-Setup).

