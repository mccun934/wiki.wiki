# Centos/RHEL6 

How to shrink /home on a Linux machine

** WARNING: THIS MAY DESTROY DATA **

(stolen from http://www.linuxquestions.org/questions/linux-enterprise-47/shrink-lvm-without-dataloss-557746/)

Unmount home:

`# umount /dev/mapper/vg_satperf02-lv_home`

Check the disk to make sure:

`# e2fsck -f /dev/mapper/vg_satperf02-lv_home`

Resize /home to some new size:

`# resize2fs /dev/mapper/vg_satperf02-lv_home 50G`

Reduce the LV by the orig - new size:

`# lvreduce -L -139G   /dev/mapper/vg_satperf02-lv_home`

Bump up the root with 1G slack just to make sure (I’m lazy):

`# lvextend -L+138G /dev/vg_satperf02/lv_root`

Resize root:

`# fsadm resize /dev/vg_satperf02/lv_root`

Remount home:

`# mount /dev/mapper/vg_satperf02-lv_home`

happy happy joy joy

# Centos/RHEL7

 
    # Repartitioning of disks to add everything to lv_root
    umount /home
    lvremove -f /dev/mapper/*home
    sed -i '/home/d' /etc/fstab
    lvresize -l +100%FREE /dev/mapper/*root
    if uname -r | grep -q el6; then resize2fs -f /dev/mapper/*root; else xfs_growfs / && mount / -o     inode64,remount; fi

