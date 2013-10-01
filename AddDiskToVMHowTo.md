my method for adding a disk to an existing vm

I often have to add additional space to an existing KVM based guest on RHEL or Fedora.  I tried virt-resize but ran into a series of issues that made it kinda painful and not worth using.  I found just adding additional storage to the existing guest by extending the root LVM partition much easier todo.  Steps are below:

_note from beav: if you want to add space without restarting the VM, perform step #1 and then run `virsh attach-disk <domain> --source <disk image> --target <target> --persistent --cache writeback`, target is usually "vdb"._

0. Stop your guest

    `# virsh shutdown some-guest`

1. Create a empty 5G file to serve as your extra disk: 

    `# dd if=/dev/zero of=/var/lib/libvirt/images/some-guest-disk2.img bs=1 count=1 seek=5485750000`

2. Edit your guest’s XML definition to include the new disk:

    `# virsh edit some-guest`

        <disk type='file' device='disk'>
          <driver name='qemu' cache='none'/>
          <source file='/var/lib/libvirt/images/rhel6-x86_64-builder.img'/>
          <target dev='hda' bus='ide'/>
        </disk>

Add the below with a ‘hdb’ that doesn’t conflict with any existing targets:

        <disk type='file' device='disk'>
          <driver name='qemu' cache='none'/>
          <source file='/var/lib/libvirt/images/some-guest-disk2.img'/>
          <target dev='hdb' bus='ide'/>
        </disk>


3.  Start your guest back up:

    `# virsh start some-guest`

4.  Add the new disk to the system and extend the LV:

    `# pvcreate /dev/vdb`

    Now, add it to the volume group that my logical volume is on

    `# vgextend VolGroup /dev/vdb`

    Now that the volume group has more disk space, the logical volume can grow

     `# lvextend -L+5G /dev/VolGroup/lv_root`

    `# fsadm resize /dev/VolGroup/lv_root`

   `# df -h`

    Now you have more space 

Taken from a combination of stuff from here:

http://www.linuxtopia.org/online_books/rhel5/rhel5_xen_virtualization/rhel5_sect-Virtualization-Virtualized_block_devices-Adding_storage_devices_to_guests.html

http://allmybrain.com/2009/05/01/adding-more-disk-space-with-lvm2/