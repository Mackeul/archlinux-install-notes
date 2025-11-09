# Arch Linux Install - MY Manual Way

The point of these notes is to have a methodical way to go about installing Arch Linux, ensuring that things work at every step of the way.

## Manual method steps:

Remember that this is for an OLD laptop that does NOT seem to properly support UEFI boot.

 1. Boot USB disk.
 2. Setup time sync.
    1. timedatectl
       1. this one is where if it is not sync'ing, bad things seem to happen with the keys / keyrings.
 3. Setup networking
    1. iwctl
       1. station wlan0 connect "Network name"
       2. station wlan0 show
       3. exit
    2. ping ping.archlinux.org
 4. Setup disk layout
    1. fdisk /dev/sda
       1. (d) - delete all partitions
       2. (g) - create new empty GPT partition table
       3. (n) - create 16G root partition (/dev/sda1)
       4. (t) - change partition 1 (/dev/sda1) : Linux filesystem
       5. (n) - create 2M (yes, 2 megs!) boot partion (/dev/sda2)
       6. (t) - change partition 2 (/dev/sda2) : BIOS boot
       7. (n) - create 4G swap partition (/dev/sda3)
       8. (t) - change partition 3 (/dev/sda3): Linux swap
       9. (w) - to Write and Exit.
    2. mkfs.ext4 /dev/sda1
    3. mkswap /dev/sda3
    4. swapon /dev/sda3
 5. Install Arch linux
    1. mount /dev/sda1 /mnt
    2. pacstrap -K /mnt base linux linux-firmware
 6. Install grub
    1. arch-chroot /mnt
    2. grub-install
    3. grub-mkconfig -o /boot/grub/grub.cfg
 7. Test system boot
    1. set root password
       1. passwd
    2. exit from arch-chroot
    3. umount -R /mnt
    4. reboot
    5. Ensure booting from PC/Notebook hard drive
 8. If boots up properly, setup Networking + LVM and encryption for /home
 9. Install required packages
    1. Re-boot to USB disk
    2. Setup networking
       1. iwctl
          1. station wlan0 connect "Network name"
          2. station wlan0 show
          3. exit
    3. Mount /dev/sda1 to /mnt
    4. arch-chroot /mnt
    5. pacman -S iwd lvm2 vim (we really only need iwd here, as we can install the rest later, but while here, why not install the stuff we know we'll need to make our life easier...)
    6. exit
    7. umount -R /mnt
    8. reboot
10. Ensure boot from hard drive
11. Setup networking (we do this first so that if we need to install any more packages, we don't need to reboot with USB again).
    1. vim /etc/iwd/main.conf (create if necessary) to enable dhcpclient:

       ```
       [General]
       EnableNetworkConfiguration=true
       
       [Settings]
       AutoConnect=true
       ```
    2. Enable (so it starts at boot) and start iwd

       ```
       λ systemctl enable iwd
       λ systemctl start iwd
       ```
    3. iwctl
       1. station wlan0 connect "Network name"
       2. station wlan0 show
       3. exit
12. Create LVM Partition
    1. Create the new partition, we will use the remaining space on drive
       1.

       ```
       λ fdisk /dev/sda
       ```
       1. (n) - create partition (/dev/sda4). Use defaults for start and end sectors in order to utilize all remaining space.
       2. (t) - change partition 4 (/dev/sda4): Linux LVM.
       3. (w) - to Write and Exit.
13. Encrypt the new partition.
    1. This command uses 256-bit AES encryption with SHA-256 hashing, which is considered secure for most use cases.

       ```
       λ cryptsetup -v -y -c aes-xts-plain64 -s 256 -h sha256 -i 2000 --use-urandom luksFormat /dev/sda4
       ```
    2. Open the encrypted device, this will create a mapped device at /dev/mapper/home_crypt.

       ```
       λ cryptsetup open /dev/sda4 home_crypt
       ```
14. LVM Setup
     1. Ensure lvm2 package is installed -> pacman -Q lvm2.
        1. If not installed -> pacman -S lvm2
     2. Initialize the encrypted device as a LVM Physical Volume

        ```
        λ pvcreate /dev/mapper/home_crypt
        ```
     3. Create the logical volume

        ```
        λ lvcreate -n home -l 100%FREE vg_home
        ```
     4. Format the the volume

        ```
        λ mkfs.ext4 /dev/vg_home/home
        ```
     5. Mount volume to /home

        ```
        mount /dev/vg_home/home /home
        ```
     6. Add the filesystem entry to fstab with new /home volume group setup
        1. Find the appropriate UUID for the filesystem:

           ```
           λ blkid
           --------------------------------------------------------
           ** This one **
           
           /dev/mapper/vg_home-home: UUID="9da6056d-51b3-42f4-88b3-a29defaa5f7f" BLOCK_SIZE="4096" TYPE="ext4"
           
           ** **
           ---------------------------------------------------------
           /dev/sdb2: LABEL_FATBOOT="ARCHISO_EFI" LABEL="ARCHISO_EFI" UUID="68DD-5233" BLOCK_SIZE="512" TYPE="vfat" PARTUUID="5f1a4092-02"
           /dev/sdb1: BLOCK_SIZE="2048" UUID="2025-10-01-16-09-23-00" LABEL="ARCH_202510" TYPE="iso9660" PARTUUID="5f1a4092-01"
           /dev/mapper/vg_home: UUID="40D44X-6Fif-cbHn-RAdd-AemE-CVQc-Sx5CP5" TYPE="LVM2_member"
           /dev/sda4: UUID="1501af2e-d7df-4d5e-97f5-d8dfcb6fbd91" TYPE="crypto_LUKS" PARTUUID="56ff834d-7730-43f5-b89e-8ca9bafefcf6"
           /dev/sda3: UUID="902ea819-0e78-45ba-a4a2-819a7b49cc9e" TYPE="swap" PARTUUID="f05f588d-e205-4a7d-b8b1-f28c89fd85f9"
           /dev/sda1: UUID="554b324c-8274-43a8-8115-cd05439fa8b6" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="5a301d58-d141-444f-8a59-77a3cdb3833c"
           /dev/sda2: PARTUUID="4a30fff3-b426-4a5d-889c-03bff940a5df"
           ```
     7. Put the appropriate filesystem UUID entry into fstab:

        ```
        ...
        # /dev/mapper/vg_home-home
        UUID=9da6056d-51b3-42f4-88b3-a29defaa5f7f       /home           ext4            rw,relatime     0 2
        ...
        ```
     8. Now setup grub to allow it to handle the encrypted partition
        1. Find the partition UUID:

           ```
           λ blkid
           
           /dev/mapper/vg_home-home: UUID="9da6056d-51b3-42f4-88b3-a29defaa5f7f" BLOCK_SIZE="4096" TYPE="ext4"
           /dev/sdb2: LABEL_FATBOOT="ARCHISO_EFI" LABEL="ARCHISO_EFI" UUID="68DD-5233" BLOCK_SIZE="512" TYPE="vfat" PARTUUID="5f1a4092-02"
           /dev/sdb1: BLOCK_SIZE="2048" UUID="2025-10-01-16-09-23-00" LABEL="ARCH_202510" TYPE="iso9660" PARTUUID="5f1a4092-01"
           /dev/mapper/vg_home: UUID="40D44X-6Fif-cbHn-RAdd-AemE-CVQc-Sx5CP5" TYPE="LVM2_member"
           --------------------------------------------------------
           ** This one **
           
           /dev/sda4: UUID="1501af2e-d7df-4d5e-97f5-d8dfcb6fbd91" TYPE="crypto_LUKS" PARTUUID="56ff834d-7730-43f5-b89e-8ca9bafefcf6"
           
           ** **
           ---------------------------------------------------------
           /dev/sda3: UUID="902ea819-0e78-45ba-a4a2-819a7b49cc9e" TYPE="swap" PARTUUID="f05f588d-e205-4a7d-b8b1-f28c89fd85f9"
           /dev/sda1: UUID="554b324c-8274-43a8-8115-cd05439fa8b6" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="5a301d58-d141-444f-8a59-77a3cdb3833c"
           /dev/sda2: PARTUUID="4a30fff3-b426-4a5d-889c-03bff940a5df"
           ```
     9. Add this to the grub configuration:

        ```
        λ vim /etc/default/grub
        ...
        GRUB_CMDLINE_LINUX="cryptdevice=UUID=1501af2e-d7df-4d5e-97f5-d8dfcb6fbd91:vg_home"
        ...
        ```
    10. Add lvm2 and encrypt modules to those that need to be loaded (note that these MUST be included between the block and filesystems modules):

        ```
        λ vim /etc/mkinitcpio.conf
        ...
        HOOKS=(base udev autodetect microcode modconf kms keyboard keymap consolefont block encrypt lvm2 filesystems fsck)
        ...
        ```
    11. Now compile/make the new kernel modules stuff and grub config:

        ```
        λ mkinitcpio -P
        λ grub-mkconfig -o /boot/grub/grub.cfg
        ```
    12. Reboot, ensure you are prompted for password for the encrypted volume and that all filesystems are mounted (note /dev/mapper/vg_home-home below).

        ```
        λ df -h
        Filesystem                Size  Used Avail Use% Mounted on
        dev                       1.9G     0  1.9G   0% /dev
        run                       1.9G  1.2M  1.9G   1% /run
        /dev/sda1                  16G  2.9G   12G  20% /
        tmpfs                     1.9G     0  1.9G   0% /dev/shm
        /dev/mapper/vg_home-home  232G  2.1M  220G   1% /home
        tmpfs                     1.9G     0  1.9G   0% /tmp
        tmpfs                     1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
        tmpfs                     382M  4.0K  382M   1% /run/user/0
        tmpfs                     1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
        tmpfs                     1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
        ```
15. Upgrade system packages

    ```
    λ pacman -Syu
    ```
16. Install openssh

    ```
    λ pacman -S openssh
    ```
    1. Enable and start sshd

       ```
       λ systemctl enable sshd.service
       λ systemctl start sshd.service
       ```
    2. Enable root password login

       ```
       λ vim /etc/ssh/sshd_config
       ...
       #PermitRootLogin prohibit-password
       PermitRootLogin yes
       ...
       λ systemctl restart sshd.service
       ```
    3. Later we can reset to prohibit-password after setting up an ssh key.
17. Reboot
