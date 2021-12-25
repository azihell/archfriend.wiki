# Dual-booting alongside <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Windows.svg" width="25" title="Windows">

I will use <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Windows.svg" width="15" title="Windows"> for some tasks, and it's likely you will do so as well. What's important is: it's kind of common knowledge that a multi-boot PC in which one of the systems is <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Windows.svg" width="15" title="Windows">, **you should install if first and foremost**, since it's installation process wipes out the boot partition, which would make you lose the Linux boot data.

> ⚠️ Let me stop here for a **very important remark**: the EFI partition size can be a problem. If it's possible to select it's size, something around the 500 MB should suffice.

## Preparing a USB flash drive

I use [Ventoy](https://www.ventoy.net/en/index.html) **to boot directly from the `.iso` file**, it's really easy! I installed it into a [Sandisk Dual Type C](https://www.westerndigital.com/en-au/products/usb-flash-drives/sandisk-ultra-dual-drive-m30-usb-3-1-type-c#SDDDC2-016G-G46), because it has both USB C and B plugs and delivers USB 3.0 speed. Then I downloaded [Arch Linux `.iso`](https://archlinux.org/download/) into the correct partition Ventoy created, and the flash drive is ready.

***

# Installation steps

> ⚠️ Make sure you're connected to the web using an Ethernet cable. As far as I know, there's one download needed to get connected wirelessly, and one is all it takes! 😅 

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
6. [Define hostname and root password](#define-hostname-and-root-password)
7. [GRUB](#grub)
8. [Software](#software)
9. [Enable basic services](#enable-basic-services)
10. [Adding custom user](#adding-custom-user)
11. [Reboot](#reboot)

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
> 📌 If you need to use `cfdisk` to manage your disk partitions, I can recommend reading [this](http://manual.aptosid.com/en/part-cfdisk-en.htm).

> ⚰️ Be very sure of the next step, or you can lose important files!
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

> 📌 You can add `nano` to the list above, if you're not comfortable with [vim](https://www.vim.org/).

With `genfstab` **create the file system tab**, a file that defines how to mount partitions every time Linux boots. It should be located at `/etc/fstab`.

```console
root@archiso ~ # genfstab -U /mnt >> /mnt/etc/fstab
```

This accomplishes the bare minimum for running a Linux system, but **booting won't be possible until you update the boot manager**.

## Changing root

To effectively act from inside the brand new <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Arch-svg.svg" width="15" title="Arch Linux"> system, issue the command:

```console
root@archiso ~ # arch-chroot /mnt
[root@archiso /]#
```

⚠️ Notice the new prompt on the second line. The user and hostnames are the same, but now the path refers to the hard disk <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Arch-svg.svg" width="15" title="Arch Linux">, and not the flash drive live <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Arch-svg.svg" width="15" title="Arch Linux"> you were up until now. Time to set up your custom **hostname** and locale settings.

## Define locales

First, find out which city/state *from the known `timedatectl list-timezones` shares the same timezone of your actual location. Now set the clock to the right time with `set-ntp true`. Then *create a link* for it by using `ln` **on the `/etc/localime` path** like shown below. Finally, check the link using the `ls` command.

> 📌 Suppose your timezone is the same as "Bahia" Brazil state, then it would be like:

```console
[root@archiso /]# timedatectl list-timezones
Africa/Abidjan
Africa/Accra
Africa/Addis_Ababa
Africa/Algiers
...
America/Bahia
...
[root@archiso /]# timedatectl set-timezone America/Bahia
[root@archiso /]# timedatectl set-ntp true
[root@archiso /]# ln -sf /usr/share/zoneinfo/America/Bahia /etc/localtime
[root@archiso /]# ls -l /etc/localtime
lrwxrwxrwx    33 root 24 Dec 21:10  /etc/localtime -> /usr/share/zoneinfo/America/Bahia
```

- Now set the hardware clock to the same value as the system clock you just set up

```console
[root@archiso /]# hwclock --systohc
```

- Define the locale by uncommenting the right line from `/etc/locale.gen`. If you want to set it to **Brazil**, then uncomment `pt_BR.UTF-8 UTF-8`.

- Make the preferred language and keyboard layout persistent by creating the files:

```console
[root@archiso /]# echo "LANG=en_US.UTF-8" >> /etc/locale/conf
[root@archiso /]# echo "KEYMAP=br-abnt2" >> /etc/vconsole.conf
```

## Define hostname and root password

- Create `/etc/hostname` containing the desired hostname, let's say, **archie**.
- With the hostname chosen above, create `/etc/hosts` as shown:

```
# Static table lookup for hostnames.
# See hosts(5) for details.
127.0.0.1	localhost
::1	localhost
127.0.1.1	archie.localdomain	archie
```

- Finally, define a password for the root user:
```console
[root@archiso /]# passwd
```

## GRUB

[GRUB](https://www.gnu.org/software/grub/) manages the computer startup. It's mission is to find out all boot information on every system installed and list them on startup so the user can easily choose among them.

If you followed the instructions on [Disk partitioning](#disk-partitioning), the boot setup for Windows and Arch Linux is probably ok. Now GRUB can read that information and prepare a boot loading screen for you.

> ⚠️  **FORMATTING IS THE LAST MEASURE** - There are many subtleties involved in booting, so always research properly or you'll end up with a broken boot partition! This is the worst outcome, and can cost you a few hours to fix it, but don't give up!

### GRUB package

The packages needed to install GRUB are:

```console
[root@archiso /]# pacman -S grub efibootmgr os-prober ntfs-3g dialog dosftools
```

### Installing GRUB

```console
[root@archiso /]# grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
```

`/boot` was the path defined [here](#the-boot-partition). Now there should be a file `/etc/default/grub`, it contains directives for creation of the `grub.cfg` file mentioned on the next step.

### Editing GRUB settings

📌 To detect Windows boot information and indlude it on the booting list, GRUB needs your authorization to look for it. This is done by editing `/etc/grub/default` and adding a line containing

```
GRUB_DISABLE_OS_PROBER=false
```

Now the `os-prober` you just installed can find Windows boot settings. So let's proceed to the last step and create the `/boot/grub/grub.cfg` file.

### Create `grub.cfg`

```console
[root@archiso /]# grub-mkconfig -o /boot/grub/grub.cfg
```

Now GRUB it's all set and you can reboot your computer and pick the system you want to boot. But there's still some setting up to do.

## Software

Now it's time to install software with [pacman](https://wiki.archlinux.org/title/pacman), the Arch **pac**kage **man**ager. The list of software to install is quite long and mistakes happen. I wrote a very simple shell script to simplify things. Most (if not all of them) can be researched on Arch Wiki if you want to know what part they'll play in your system.

> ⚠️ Download the script with the command below. Feel free to edit the file and modify the packages. Then source (the `.` command on the second prompt line) it.

```console
[root@archiso /]# curl -LJO tinyurl.com/basic-pacman-packages
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   522    0   522    0     0   1034      0 --:--:-- --:--:-- --:--:--  1033
100   451  100   451    0     0    553      0 --:--:-- --:--:-- --:--:--   553
[root@archiso /]# . basic-pacman-packages
```

### `paru` installer

Just follow the very simple instructions from the [official repository](https://github.com/Morganamilo/paru#installation).

The <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Arch-svg.svg" width="15" title="Arch Linux"> community has a parallel repository made for the Arch Users, the [AUR](https://aur.archlinux.org/). It contains many packages but they cannot be accessed with `pacman`. So you must use `paru`.

> ⚠️ `paru` is written in **Rust**. A somewhat long **Rust** installation awaits you, because `paru` needs to be compiled.

Install some packages with `paru`:
- `picom-ibhagwan-git` is a fork of `picom` that enables round corners on windows, blur and transparency;
- `glxinfo` and `optimus-manager` are necessary to switch between discrete GPU and integrated Intel graphics.

```console
[root@archiso /]# paru -S picom-ibhagwan-git glxinfo optimus-manager
```

### `pip` installer

`pip` is the Python package manager. Some Python packages will be needed. They will be installed in the "main" Python environment, since they are related to basic functions.
- `Pillow` is used by `picom`;
- `pynvim` is used by [Neovim](https://neovim.io/);
- `psutil` and `dbus-next` are used by `qtile`.

```console
[root@archiso /]# pip install Pillow pynvim psutil dbus-next
```

## Enable basic services

Linux services are applications that run in the background, and can do many things like managing peripherals used in networking and Bluetooth, screen brightness. It also creates system users, manages journal service and more.

```console
[root@archiso /]# systemctl enable NetworkManager bluetooth cups.service sshd firewalld lightdm.service
```
> 📌 You can check running services with `systemctl list-units --type=service`!

## Adding custom user

Finally, add a custom user **with superuser privileges** and give him/her a password. Let's call him/her **boss**:

```console
[root@archiso /]# useradd -mG wheel boss
[root@archiso /]# passwd boss
```

Add the user to the "**wheel**" group. To do that, you must edit the `/etc/sudoers` file by running `visudo` with your editor

```console
# If you are running Neovim
[root@archiso /]# EDITOR=nvim visudo
# If you are running nano
[root@archiso /]# EDITOR=nano visudo
```

> ⚠️ `visudo` is an application designed to edit the `/etc/sudoers` file in a safe and ensuring way. Priorize it's usage!

`/etc/sudoers` will be opened. Look for the line containing "#%wheel ALL=(ALL) ALL" and uncomment it by removing the "#". Save the file and leave the editor.

## Reboot

Now <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Arch-svg.svg" width="15" title="Arch Linux"> is ready and fully functional. Now it's time to configure the `Qtile`environment!

### One last thing

> 📌 Prevent time conflict when loading Windows after Linux by issuing the command:

```console
[root@archiso /]# timedatectl set-local-rtc 1 --adjust-system-clock
```