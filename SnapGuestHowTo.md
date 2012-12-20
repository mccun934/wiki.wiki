= mccun934's snap-guest workflow =

== Setup your base image ==

1) Setup your system to support KVM + bridged networking

See for full details: http://www.howtoforge.com/how-to-install-kvm-and-libvirt-on-centos-6.2-with-bridged-networking
```
# sudo su
# yum -y install kvm libvirt
# service libvirtd restart
# chkconfig libvirtd on
```

2) setup your network bridge:

Edit /etc/sysconfig/network-scripts/ifcfg-bridge0 (or br0) and update for your IP addresses, gateway and subnet mask:

```
DEVICE=br0
TYPE=Bridge
BOOTPROTO=none
IPADDR=172.31.1.100
ONBOOT=yes
DELAY=0
NM_CONTROLLED=no
NETMASK=255.255.255.0
DNS2=172.31.1.1
GATEWAY=172.31.1.1
DNS1=172.31.1.1
```

and your main interface, add the BRIDGE=br0 line, my full file is found below as an example:

```
DEVICE="eth0"
BOOTPROTO="none"
HWADDR="18:03:73:4D:16:C4"
NM_CONTROLLED="no"
ONBOOT="yes"
TYPE="Ethernet"
IPV6INIT=no
USERCTL=no
PREFIX=24
DEFROUTE=yes
IPV4_FAILURE_FATAL=yes
NAME="System eth0"
BRIDGE=br0
IPADDR=172.31.1.100
NETMASK=255.255.255.0
DNS1=8.8.8.8
DNS2=8.8.4.4
GATEWAY=172.31.1.1
```

4) restart your network:  `#service network restart` verify you have a bridge:
```
# ifconfig |grep br0
br0       Link encap:Ethernet  HWaddr 18:03:73:4D:16:C4  
virbr0    Link encap:Ethernet  HWaddr 52:54:00:4D:59:55  
```
5) Create a base guest with virt-manager + iso, name it something like rhel64-base.  Important that it ends in **-base**
6) after base image is finished being created and booted you need to login and edit the network script file:

/etc/sysconfig/network-scripts/ifcfg-eth0

```
DEVICE=eth1
# HWADDR=52:54:00:2d:f4:5d
# important that you either comment out or remove the HWADDR entirely or your guest's 
# network wont start because it will conflict with the guest.  Let the guest figure out the hwaddr
# based on what libvirt assigns to it
NM_CONTROLLED="no"
ONBOOT="yes"
BOOTPROTO="dhcp"
```
5) shutdown the base image with virt-manager or virsh.  make sure it is fully powered off.
6) install snap-guest: https://github.com/lzap/snap-guest Instructions found on that page.
7) add these bash functions

```




