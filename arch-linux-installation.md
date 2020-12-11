Welcome to the arch-linux wiki!



install arch linux with efi standard



if you want to install arch linux on efi standard maybe this note will help you.

1.partitioning your disk and make at least this partitions :
partition ------------------size------------------mount point-------------------------filesystem type-----------hex code in gdisk

a.root partition            +40G(recomended)      /                                     ext4                      8300  
b.boot partition             1G                   /boot                                 ext4                      8300
c.efi partition              500M                 /boot/efi                             fat32                     ef00
d.swap partition             4-8G                 swap                                  none                      8200

this 3 partition are necessary and you can add other partitions like /home ,/var ,swap like usually installation.




2.make file system :
when i tested to make filesystem there wasn't the fat filesystem utility and i installed it with this line :
#pcman -S dosfstools

mkfs.ext4 /dev/sda1
mkfs.ext4 /dev/sda2
mkfs.fat -F32 /dev/sda3
mkswap /dev/sda4
swapon /dev/sda4



3.mount portitions to mount points:

mount /dev/sda1 /mnt               ##root partition mount point

mkdir /mnt/boot                    ##boot partition mount point
mount /dev/sda2 /mnt/boot

mkdir /mnt/boot/efi                ##efi partition mount point
mount /dev/sda3 /mnt/boot/efi



4.install necessary packages:

pacstrap -i /mnt base base-devel linux linux-firmware 

## i installed that packages but some services wasn't there so i added net-tools ,iproute2 ,dhclient ,vim
## after installation and restart the machine ,if some of package missed you can put installation media and boot to it ,and after mounting partitions you can install missed packages.




5.make the fstab :

genfstab -U /mnt > /mnt/etc/fstab
cat /mnt/etc/fstab





6.change root to /mnt:

arch-chroot /mnt





7.set your language :

7.1  vim /etc/locale.gen      #### uncomment your locale language and save the file 
7.2  locale-gen
7.3  echo LANG=en.US.UTF-8 > /etc/locale.conf







8.set the time:

8.1  tzselect
     MAINLAND
     CAPITAL-CITY 

8.2  ln -sf /usr/share/zoneinfo/MAINLAND/CAPITAL-CITY

8.3  hwclock --systohc --utc






9.initial ramdisk #####for new version of arch its not necessary 

mkinitcpio -p linux 






10.install and configure grub bootloader :

10.1  pacman -s grub os-prober efibootmgr
10.2  grub-install --recheck /dev/sda
10.3  grub-mkconfig -o /boot/grub/grub.cfg
10.4 cat /boot/grub/grub.cfg



now the installation of the arch linux in minimal usage has been finished




11.exit chroot 
exit





12.reboot system 

'reboot'







good lock

