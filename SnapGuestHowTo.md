# mccun934's snap-guest workflow

## Setup your base image 

1) Setup your system to support KVM + bridged networking

See for full details: http://www.howtoforge.com/how-to-install-kvm-and-libvirt-on-centos-6.2-with-bridged-networking
```
# sudo su
# yum -y install kvm libvirt bridge-utils libguestfs-tools python-virtinst virt-viewer
# yum -y groupinstall "Virtualization" "Virtualization Tools"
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

3) restart your network:  `#service network restart` verify you have a bridge:
```
# ifconfig |grep br0
br0       Link encap:Ethernet  HWaddr 18:03:73:4D:16:C4  
virbr0    Link encap:Ethernet  HWaddr 52:54:00:4D:59:55  
```
4) Create a base guest with virt-manager + iso, name it something like rhel64-base.  Important that it ends in **-base**

5) after base image is finished being created and booted you need to login and edit the network script file:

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
6) On your base guest **AND** host install avahi and components so you can ssh to your guests based on their name:

`yum -y install nss-mdns && service messagebus restart && service avahi-daemon start && chkconfig avahi-daemon on`

7) shutdown the base image with virt-manager or virsh.  make sure it is fully powered off.

## setup snap-guest and shell scripts

8) install snap-guest on your host: https://github.com/lzap/snap-guest Instructions found on that page.

9) add these bash functions to your ~/.bashrc on your host

`$ curl https://raw.github.com/mccun934/wiki/master/dotfiles/bashrc >> ~/.bashrc`

you will want to customize those to match your base images and local domain suffix

10) test out snap-guest:

`sudo snap-guest -b <your-base-guest> -t some-test-guest -m 2000 -c 1 -d pdx.redhat.com`

This should bring up a virt-viewer terminal window.

11) Once the guest is booted you should be able to do:

```
$ ssh root@some-test-guest.local
Last login: Thu Dec 20 10:01:35 2012 from 172.31.1.103
[root@some-test-guest ~]# 
```

