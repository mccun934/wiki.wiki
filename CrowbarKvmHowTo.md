## Crowbar install notes:
* Roughly using : https://github.com/crowbar/crowbar/wiki/Getting-Started-%28Newbie-Guide%29 as a guide
* Also use: https://github.com/crowbar/crowbar/wiki/Running-Crowbar-in-VMWare-VMs
 * but adapting for KVM
* download crowbar ISO: 
 * http://crowbar.zehicle.com/crowbar-folsom-beta1.iso
* setup virtual networks (*DHCP DISABLED*)
 * In virt-manager, Edit -> Connection Details -> Virtual Networks
 * crowbar0: 192.168.122.0/24
 * crowbar1: 192.168.124.0/24
 * crowbar2: 192.168.126.0/24
* create management node with above ISO:
 * 12GB+ disk
 * 4GB RAM
 * 2VCPU
 * assign crowbar0 and crowbar2 networks to guest
* boot and install from ISO
 * login as crowbar/crowbar
 * sudo su (password crowbar)
 * cd /tftpboot/ubuntu_dvd/extra
 * ./install your.host.name
 * run screen so you can view the progress.  Takes ~15 minutes or so to finish
  You can access the Crowbar server:
  * Crowbar UI on http://192.168.124.10:3000.  (crowbar/crowbar)
  * Chef UI on http://192.168.124.10:4040.  (admin/password)
  * Nagios on http://192.168.124.10/nagios3.  (nagiosadmin/password)
  * Ganglia on http://192.168.124.10/ganglia.  (nagiosadmin/password)

* Setup a 2nd node but this time we PXE from the first node.  
 * 12GB+ disk
 * 2GB RAM
 * 2VCPU
 * assign crowbar0 and crowbar1 networks to guest (ensure you select 'customize before install' and add the 2nd network adapter)
 * don't boot from ISO, choose: PXE/Network from virt-manager if things go well it should start installing Ubuntu over the local network.
 * Login to the Crowbar UI and watch the status icon go from grey, to yellow to green. Once green you are ready to deploy barclamps
