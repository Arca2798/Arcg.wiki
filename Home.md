Encryption guide

**You should encrypt a partition or subvolume. if creating a seperate home partition use lvm by encrypting the original partition and creating subvolumes within it. If not, skip the lvm.**


cryptsetup luksFormat /dev/_device_

cryptsetup open /dev/_device_ "_create-name_"

**The encrypted volume is listed as "/dev/mapper/_name_"**

pvcreate /dev/_partition_

vgcreate /dev/_partition_ "_create-name_"


**to create a logical volume**

lvcreate -L 300G _vg-name_ -n _create-name_

**to create one that uses all remaining space**

lvcreate -l 100%FREE _vg-name_ -n _create-name_

**The logical volumes will be listed with the format, "/dev/mapper/_logical-volume_", and "/dev/_volgroup_/_logical-volume_", both of these represent the same device and are correct. After this, mount the logical volumes and install as normal until you need to edit /etc/mkinitcpio.conf** 
