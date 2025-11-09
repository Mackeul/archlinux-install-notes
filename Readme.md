These are notes related to my installation of Arch Linux on an old HP Probook 4510s with limited UEFI boot compatibility, while following a tutorial on Kubecraft.

## General Notes

### Encrypted volumes

If you need to reboot from the USB key, after setting up the encrypted volumes, you need to re-open the encrypted device using **cryptsetup open <device> <lvmname>**

```bash
λ cryptsetup open /dev/sda2 icarium
<enter passphrase>

# should see the following
λ lsblk
NAME               MAJ:MIN RM   SIZE RO TYPE  MOUNTPOINTS
loop0                7:0    0 942.7M  1 loop  /run/archiso/airootfs
sda                  8:0    0 256.2G  0 disk
├─sda1               8:1    0     1G  0 part
└─sda2               8:2    0 255.2G  0 part
  └─icarium        253:0    0 255.2G  0 crypt
    ├─icarium-swap 253:1    0     4G  0 lvm
    ├─icarium-root 253:2    0    32G  0 lvm
    └─icarium-home 253:3    0   150G  0 lvm
sdb                  8:16   1   1.9G  0 disk
├─sdb1               8:17   1   1.1G  0 part
└─sdb2               8:18   1   179M  0 part
sr0                 11:0    1  1024M  0 rom


# mount things in this order
λ mount /dev/icarium/root /mnt
λ mount /dev/icarium/home /mnt/home
λ mount --mkdir /dev/sda1 /mnt/boot
λ swapon /dev/icarium/swap

# now we should see
λ lsblk
NAME               MAJ:MIN RM   SIZE RO TYPE  MOUNTPOINTS
loop0                7:0    0 942.7M  1 loop  /run/archiso/airootfs
sda                  8:0    0 256.2G  0 disk
├─sda1               8:1    0     1G  0 part  /mnt/boot
└─sda2               8:2    0 255.2G  0 part
  └─icarium        253:0    0 255.2G  0 crypt
    ├─icarium-swap 253:1    0     4G  0 lvm   [SWAP]
    ├─icarium-root 253:2    0    32G  0 lvm   /mnt
    └─icarium-home 253:3    0   150G  0 lvm   /mnt/home
sdb                  8:16   1   1.9G  0 disk
├─sdb1               8:17   1   1.1G  0 part
└─sdb2               8:18   1   179M  0 part
sr0                 11:0    1  1024M  0 rom
```

### (Re)-Starting with a USB key

When restarting things and booting from USB key, do the following on the machine's terminal:

```
λ setfont ter-132b

λ passwd
>enter root password

λ iwctl
[iwd]#station wlan0 connect "Wifi Name"
>enter passphrase

[iwd]#station wlan0 show
```

With this, we should have enough (root password and ip address) to ssh into the machine via the wifi adapter from another to do the rest of the work/debugging.

## Bootloader Issues

The BIOS config on the ProBook 4510s allows for enabling UEFI boot:

<img width="1024" height="96" alt="1024-96" src="https://github.com/user-attachments/assets/a44c997d-b3fd-40df-8889-3c6b950023f0" />

Enabling it gives us this warning:

<img width="1024" height="406" alt="1024-406" src="https://github.com/user-attachments/assets/51165405-5512-4d4d-ac1b-bf4a557ecf6a" />

It has been confirmed that both Preboot Authentication and Drive Lock features are disabled.

When attempting to boot the system with the USB Stick inserted, and UEFI -> Disabled, we do not get the option to boot from the USB stick:

<img width="473" height="189" alt="473-189-max" src="https://github.com/user-attachments/assets/bffa7bed-f36e-42d5-8868-66b096a6b359" />

However, the option does show if we hit ESC at system startup screen, then F9 Boot Device Options gives us:

<img width="654" height="164" alt="654-164-max" src="https://github.com/user-attachments/assets/3df88ef4-2475-4f14-a595-514d8e98b8ea" />

Which works in getting the system booted from USB Stick, however:

```
λ cat /sys/firmware/efi/fw_platform_size
```

Results in no such file or directory (the efi dir does not exist).

Going back to the BIOS config and setting UEFI -> Enabled changes things a bit.  We now see the USB stick on the Selection screen:

<img width="634" height="272" alt="634-272-max" src="https://github.com/user-attachments/assets/fe20e385-eab4-4539-b163-61a512dd389a" />

Also, for reference, going to ESC -> F9 Boot Device Options gives the following:

<img width="1024" height="303" alt="1024-303" src="https://github.com/user-attachments/assets/ad4d2778-7dbb-407d-8e18-b764f09f8e27" />

Which is interesting in that it does give the Boot From EFI File option...

And finally, this is the Boot Screen that comes up, which seems to be GRUB?

<img width="652" height="360" alt="652-360-max" src="https://github.com/user-attachments/assets/8a7c739f-34ab-4711-a4f1-09eb74fa7b70" />

Which works in getting the system booted from USB Stick, however:

```
λ cat /sys/firmware/efi/fw_platform_size
```

Still results in no such file or directory (the efi dir does not exist).

Then, following the Arch Linux install instructions from KubeCraft, and keeing UEFI boot mode Enabled, results in not being able to boot from the hard drive (likely because it is not able to boot from the EFI partition, for some reason).

The next attempt was to change the EFI boot partition to a BIOS Boot partition and then install GRUB to it, following the Arch Wiki installation / Bootloader grub-install instructions, this resulted in the system attempting to boot from the hard drive (better!) but then failing and putting Grub into rescue mode, which apparently means it could not find the boot loader information?

Trying again, going back to basics, tried to remove all partitions and create:

```
/dev/sda1 -> EFI - 1GB (FAT32)
/dev/sda2 -> Linux - 20GB (EXT4)
/dev/sda3 -> SWAP - 4GB (SWAP)
```

Eventhough the system did not boot EFI, I wanted to try this again to see if it could work.  Also, the thought being that I could install Arch into a normal Linux Ext4 FS without the overhead of LVM and encryption, which I could do on an additional partition added later to the disk.

Mounted them to

```
/dev/sda2 -> /mnt
/dev/sda1 -> /mnt/boot
/dev/sda3 -> SWAP
```

Disk layout:

```
root@archiso ~ # lsblk
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
loop0    7:0    0 957.1M  1 loop /run/archiso/airootfs
sda      8:0    0 256.2G  0 disk
├─sda1   8:1    0     1G  0 part /mnt/boot
├─sda2   8:2    0    20G  0 part /mnt
└─sda3   8:3    0     4G  0 part [SWAP]
sdb      8:16   1   3.8G  0 disk
├─sdb1   8:17   1   1.2G  0 part
└─sdb2   8:18   1   249M  0 part
sr0     11:0    1  1024M  0 rom
```

However, this time the error I am getting is a problem with package signature verifications.

```
[ ... ]
Total (120/120)                                                     138.7 MiB  8.36 MiB/s 00:17 [########################################################] 100%
(120/120) checking keys in keyring                                                               [########################################################] 100%
warning: Public keyring not found; have you run 'pacman-key --init'?
downloading required keys...
error: keyring is not writable
...(x20)...
error: required key missing from keyring
error: failed to commit transaction (unexpected error)
Errors occurred, no packages were upgraded.
==> ERROR: Failed to install packages to new root
```

Even after doing:

```
λ pacman-key --init
```

errors kept happening.

Gotta be the most frustrating installation process I've ever seen...

---

Tried to install using **archinstall** instead in order to just get the damned thing working.  Ran into this issue:  
https://archinstall.archlinux.page/help/known_issues.html#waiting-for-time-sync-2144

Created a new install from file archlinux-2025.10.01-x86_64.iso.    Same issue again.  Ran

```
λ archinstall --skip-ntp 
```

got further to:

```
! Formatting /dev/sda in
5...4...3...2...1
Wiping partitions and metadata: /dev/sda
Creating partitions: /dev/sda
Starting installation...
Skipping waiting for automatic time sync (this can cause issues if time is out of sync during installation)
Waiting for automatic mirror selection (reflector) to complete.
Waiting for Arch Linux keyring sync (archlinux-keyring-wkd-sync) to complete.
```

Now just hangs on that.  Now trying to follow :  
https://archinstall.archlinux.page/help/known_issues.html#waiting-for-arch-linux-keyring-sync-archlinux-keyring-wkd-sync-to-complete-2679

Trying:

```
# archinstall --skip-ntp --skip-wkd
```

This got me further, where it actually downloads packages... then...

```
(163/163) checking keys in keyring                 [######################] 100%
warning: Public keyring not found; have you run 'pacman-key --init'?
downloading required keys...
error: keyring is not writable
...(x20)...
error: required key missing from keyring
error: failed to commit transaction (unexpected error)
Errors occurred, no packages were upgraded.
==> ERROR: Failed to install packages to new root

Could not strap in packages: ['/usr/bin/pacstrap', '-C', '/etc/pacman.conf', '-K', '/mnt', 'base', 'base-devel', 'linux-firmware', 'linux', 'intel-ucode', '--noconfirm'] exited with abnormal exit code [1]: t writable
error: keyring is not writable
...(x8)...
error: required key missing from keyring
error: failed to commit transaction (unexpected error)
Errors occurred, no packages were upgraded.
==> ERROR: Failed to install packages to new root

Would you like to re-try this download? (Y/n):
```

Just.... $%$% wow.

Trying again with this (cuz I saved the configs last time):

```
λ pacman-key --init
λ pacman-key --populate
λ archinstall --skip-ntp --skip-wkd --config /tmp/user_configuration.json --creds /tmp/user_credentials.json
```

Well, hell, it's working?!?!?

Reboot seems to be working, yay!

Disk partitioning info after archinstall:

```

[root@icarium ~]# fdisk -l /dev/sda
Disk /dev/sda: 256.17 GiB, 275064201216 bytes, 537234768 sectors
Disk model: Crucial_CT275MX3
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x3f5772a7

Device     Boot    Start       End   Sectors   Size Id Type
/dev/sda1  *        2048   2099199   2097152     1G  b W95 FAT32
/dev/sda2        2099200  69208063  67108864    32G 83 Linux
/dev/sda3       69208064 537233407 468025344 223.2G 83 Linux
[root@icarium ~]# lsblk
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda      8:0    0 256.2G  0 disk
├─sda1   8:1    0     1G  0 part /boot
├─sda2   8:2    0    32G  0 part /
└─sda3   8:3    0 223.2G  0 part /home
sdb      8:16   1   3.8G  0 disk
├─sdb1   8:17   1   1.2G  0 part
└─sdb2   8:18   1   249M  0 part
sr0     11:0    1  1024M  0 rom
zram0  253:0    0   1.9G  0 disk [SWAP]
```

Now, we can try it again the manual way.

Manual method steps:  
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
    11. Now compile/make the new kernel modules stuff:

        ```
        λ mkinitcpio -P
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
