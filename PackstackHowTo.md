## Packstack + OpenStack HowTo for RHEL 6.3

Quick page on how I used [Packstack](https://github.com/fedora-openstack/packstack) to install [OpenStack](http://www.openstack.org/)

1) install a new RHEL 6.3 virtual machine on my workstation using [snap-guest](https://github.com/mccun934/wiki/wiki/SnapGuestHowTo).  You can use whatever virt technology you want, but the key is to have RHEL 6.3 with ~10G of disk and 4+G of RAM roughly.

2) make sure your system is registered to the Red Hat CDN:

`subscription-manager --register --auto`

3) make sure you can ssh from your workstation or host or machine *other* that the guest without requiring a password (I used my ssh key and added it to the guest with _ssh-copy-id root@<my-guest>_.  This makes the installation much much easier.

4) Follow the instructions here: https://github.com/fedora-openstack/packstack but do them on your host machine, not on your target OpenStack VM. Things to note:

* use Option 1 (using answer file)
* edit the hostname in the answer file to that of your virtual machine you want to install the stack on, eg:
`CONFIG_GLANCE_HOST=172.31.1.65`
* I disabled the CINDER and NOVA install since that means you have to muck with storage and networks.  will get that going eventually:
`CONFIG_CINDER_INSTALL=n`
`CONFIG_NOVA_INSTALL=n`
* for the CONFIG_SSH_KEY I specify my ssh key in: `~/.ssh/id_rsa.pub`

## Example install

Looks like:

```
$ ./bin/packstack --answer-file=ans.txt
Welcome to Installer setup utility

Installing:
Clean Up...                                              [ DONE ]
Pre Plugin Setup...                                      [ DONE ]
Setting Up ssh keys...                                   [ DONE ]
Create MySQL Manifest...                                 [ DONE ]
Creating Keystone Manifest...                            [ DONE ]
Adding Glance Keystone Manifest entries...               [ DONE ]
Creating Galnce Manifest...                              [ DONE ]
Creating OS Client Manifest...                           [ DONE ]
Creating OS Horizon Manifest...                          [ DONE ]
Adding Swift Keystone Manifest entries...                [ DONE ]
Creating OS Swift builder Manifests...                   [ DONE ]
Creating OS Swift proxy Manifests...                     [ DONE ]
Creating OS Swift storage Manifests...                   [ DONE ]
Creating OS Swift Common Manifests...                    [ DONE ]
Preparing Servers...                                     [ DONE ]
Installing Puppet...                                     [ DONE ]
Copying Puppet modules/manifests...                      [ DONE ]
Applying Puppet manifests...
Applying /var/tmp/eca31780-c164-486c-9519-adeecdc443e4/manifests/172.31.1.65_mysql.pp
Testing if puppet apply is finished : 172.31.1.65_mysql.pp.log
...
```

## Login

Once you are done with the install you can just point your browser at:

`http://<your-ostack-host>/dashboard`


