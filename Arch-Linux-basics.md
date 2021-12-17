# Dual-booting alongside <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Windows.svg" width="25" title="Windows">

I will use <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Windows.svg" width="15" title="Windows"> for some tasks, and it's likely you will do so as well. What's important is: it's kind of common knowledge that a multi-boot PC in which one of the systems is <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Windows.svg" width="15" title="Windows">, **you should install if first and foremost**, since it's installation process wipes out the boot partition, which would make you lose the Linux boot data.

* ⚠️ Let me stop here for a **very important remark**: the EFI partition size can be a problem. If it's possible to select it's size, something around the 500 MB should suffice.

## Preparing a USB flash drive

I use [Ventoy](https://www.ventoy.net/en/index.html) **to boot directly from the `.iso` file**, it's really easy! I installed it into a [Sandisk Dual Type C](https://www.westerndigital.com/en-au/products/usb-flash-drives/sandisk-ultra-dual-drive-m30-usb-3-1-type-c#SDDDC2-016G-G46), because it has both USB C and B plugs and delivers USB 3.0 speed. Then I downloaded [Arch Linux `.iso`](https://archlinux.org/download/) into the correct partition Ventoy created, and the flash drive is ready.

***

# Installation steps

⚠️ Make sure you're connected to the web using an Ethernet cable. As far as I know, there's one download needed to get connected wirelessly, and one is all it takes! 😅 

## Starting the flash drive

This installation begins by running commands as the `root` user on the flash drive, and at some point you will change this by **becoming root user of your hard disk Linux partition**.
Use your UEFI options to boot from the flash drive you created and Arch Linux should start up leaving you with a prompt like:

```console
root@archiso ~ #
```

From this prompt you can issue commands to install or repair the Arch install, like solving booting issues.

The steps can be summarized as

1. [Keyboard layout setup](#Keyboard-layout-setup);
2. [Disk partitioning](#disk-partitioning);
3. [Base packages](#base-packages);
4. [Changing root](#changing-root) from the flash drive to Arch;
5. [Define locales](#define-locales)
6. [Define hostname](#define-hostname)

## Keyboard layout setup
```console
root@archiso ~ # loadkeys br-abnt
```

- `br` is the layout for *Brazilian Portuguese*;
- `abnt` is the layout variation.

## Disk partitioning

There's a lot of subtleties in disk partitioning, and many tools that can do the job, some with a very friendly GUI like [GParted](https://gparted.org/), which I recommend. The builtin solution for Arch is `fdisk` and `cfdisk`, which is `fdisk` with a `curses` interface to make if more friendly.

Start by **listing the partition blocks with `lsblk`**:

```console
root@archiso ~ # lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda           8:0    0 931.5G  0 disk 
|-sda3        8:3    0 146.5G  0 part 
`-sda5        8:5    0 784.4G  0 part 
nvme0n1     259:0    0 447.1G  0 disk 
|-nvme0n1p1 259:1    0   100M  0 part 
|-nvme0n1p2 259:2    0    16M  0 part 
|-nvme0n1p3 259:3    0 251.2G  0 part 
|-nvme0n1p4 259:4    0   509M  0 part 
|-nvme0n1p5 259:5    0 194.8G  0 part 
`-nvme0n1p6 259:6    0 538.8M  0 part
```

This table shows *two* hard disk drives, `sda` (the classic magnetic disk) and `nvme0n1` (an SSD), and their **non-empty partitions**. The `sda` device contains 2 partitions, and the other, 6. 

### The Arch partition

Select the partition you want to install Arch, for example `/dev/nvme0n1p5`.
- 📌 If you need to use `cfdisk` to manage your disk partitions, I can recommend reading [this](http://manual.aptosid.com/en/part-cfdisk-en.htm).

- ⚰️ Be very sure of the next step, or you can lose important files!
Now run the command to *make a file system type ext4* on `/dev/nvme0n1p5`. **It will wipe the partition data!**

```console
root@archiso ~ # mkfs.ext4 /dev/nvme0n1p5
```

A partition has to be **mounted** in order to have it's contents accessed - only having a HDD (or SSD) powered on is not enough! After a partition is mounted, it's files and folders can be read and written. To put Arch inside it, **you must mount it**:

```console
root@archiso ~ # mount /dev/nvme0n1p5 /mnt
```

In practice, you told Linux you want to access the partition via the `/mnt` "folder" ("path" is actually a better word). You can inspect it's contents with `ls /mnt`, create files with `touch`, move them with `mv`, like any other folder.

### The boot partition

**Create a folder `/boot`** in your freshly mounted partition and **mount your EFI boot partition** in it. Typically this partition usually has 100 MB, like `nvme0n1p1` shown above.

```console
root@archiso ~ # mkdir /mnt/boot
root@archiso ~ # mount /dev/nvme0n1p1 /mnt/boot
```

<!--
### <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Windows.svg" width="15" title="Windows"> partition
Create a path where you will **mount the <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Windows.svg" width="15" title="Windows"> partition**, something like:
```console
root@archiso ~ # mkdir /mnt/windows
```
And **mount it**. Imagine it is /dev/nvme0n1p3
```console
root@archiso ~ # mount /dev/nvme0n1p3 /mnt/windows
```
-->

Check the results of your commands by using `lsblk` again and you should see the MOUNTPOINTS:

```console
root@archiso ~ # lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda           8:0    0 931.5G  0 disk 
|-sda3        8:3    0 146.5G  0 part 
`-sda5        8:5    0 784.4G  0 part 
nvme0n1     259:0    0 447.1G  0 disk 
|-nvme0n1p1 259:1    0   100M  0 part /mnt/boot
|-nvme0n1p2 259:2    0    16M  0 part 
|-nvme0n1p3 259:3    0 251.2G  0 part 
|-nvme0n1p4 259:4    0   509M  0 part 
|-nvme0n1p5 259:5    0 194.8G  0 part /mnt
`-nvme0n1p6 259:6    0 538.8M  0 part
```

### Base packages

`pacstrap` will handle **installing Linux base packages**:

```console
root@archiso ~ # pacstrap /mnt base linux linux-firmware
```

- 📌 You can add `nano` to the list above, if you're not comfortable with [vim](https://www.vim.org/).

With `genfstab` **create the file system tab**, a file that defines how to mount partitions every time Linux boots. It should be located at `/etc/fstab`.

```console
root@archiso ~ # genfstab -U /mnt >> /mnt/etc/fstab
```

This accomplishes the bare minimum for running a Linux system, but **booting won't be possible until you update the boot manager**.

# Dual-booting alongside <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Windows.svg" width="25" title="Windows">
