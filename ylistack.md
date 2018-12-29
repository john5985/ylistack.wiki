Welcome to the ylistack wiki!

[OpenWRT/LEDE: System Boot Sequence](https://clockworkbird9.wordpress.com/2016/09/29/openwrtlede-system-boot-sequence/)

Open Platform: OpenWRT
UBUS Framework
uBus https://openwrt.org/docs/guide-developer/ubus

Procd Framework
Procd https://openwrt.org/docs/guide-developer/procd
Init Scripts https://openwrt.org/docs/guide-developer/procd-init-scripts
NETIFD Framework
UCI https://openwrt.org/docs/guide-developer/config-scripting
Netifd 
https://openwrt.org/docs/guide-developer/netifid
  https://openwrt.org/docs/guide-developer/network-scripting

Troubleshooting
Changed Files
To list all changed files run "opkg list-changed-conffiles"

/etc/group
/etc/passwd
/etc/profile
/etc/rc.local
/etc/shadow
/etc/config/dhcp
/etc/dropbear/dropbear_rsa_host_key
/etc/config/firewall
/etc/config/luci
/etc/ssh/sshd_config
/etc/config/sshtunnel
/etc/sudoers
/etc/config/uhttpd


Failsafe Mode, Factory Reset, and Recovery Mode

Emergency Access Daemon (developer only)

Debugging
https://openwrt.org/docs/guide-developer/debugging
 https://openwrt.org/docs/guide-developer/gdb
Quick Start Guide
Accessing the OpenWrt web admin GUI
Enabling a Wi-Fi access point on your LEDE device
Factory install: First-time installation on a device
OpenWrt Starter FAQ
Quick Start Guide for OpenWrt/LEDE installation
Secure and Turn On Wifi
SSH Access for Newcomers
Sysupgrading an existing OpenWrt/LEDE device from the web admin GUI
Web GUI Sysupgrade: The "Keep settings" checkbox
User Guide
https://openwrt.org/docs/guide-user/start

Developer Overview
https://openwrt.org/docs/start

Build System
https://openwrt.org/docs/guide-developer/overview

Using the toolchain
Using the SDK to compile packages

The Build system

Install the build system on the host

Use the build system to compile a firmware image

Work with patches in the build system

Cross compiling with the build system

Development Articles
UCI defaults

Adding a new device

Creating Packages

Multicast DNS Daemon

The Procd System Manager

RPC daemon

uBus IPC/RPC System

netifd (Network Interface Daemon) – Technical Reference

Vagrant-based automatic setup for a LEDE build environment in a VM

Including custom files/configurations in a firmware image

Build for multiple targets from the same build tree (build environments aka config swapping)

"Hello, world!" for LEDE - Developing your first application

Building image for UEFI based system

Technical Reference
https://openwrt.org/docs/techref/start

