How to shrink /home on a Linux machine

# Script

>
SIZE=`df -h | grep home | awk -F ' ' '{print $3}' | awk -F 'G' '{print $1}'`

umount /dev/mapper/vg_*-lv_home

e2fsck -f /dev/mapper/vg_*-lv_home

/dev/mapper/vg_*-lv_home 5000M

lvresize -f -L 5G /dev/mapper/vg_*-lv_home

mount -a

lvresize -L +`echo $SIZE`GB /dev/mapper/vg_*-lv_root

resize2fs -p /dev/mapper/vg_*-lv_root
>

# Manual Steps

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