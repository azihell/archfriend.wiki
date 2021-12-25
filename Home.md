# My personal *<img src="https://github.com/azihell/archfriend/blob/main/.github/images/Arch-svg.svg" width="25" title="Arch Linux"> based* computer (2021)

## First words 

I wanted to try building up a Linux based desktop **of my own**. Which would be tailormade for **my** necessities. That's what I believe **PERSONAL COMPUTER** actually means.

Well, first I thought of trying [Linux from Scratch](https://www.linuxfromscratch.org/) (LFS), but I didn't have one spare computer (or the guts) for an undertaking that bold. So I decided to try something with a little less complication. That's where I got the idea of using a Linux distribution that was known to be flexible and popular.

> 📌 And thus comes [Arch Linux <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Arch-svg.svg" width="20"> ](https://archlinux.org/) into play!

So this guide will cover installation and a minimum set up for a dual-booting PC running <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Arch-svg.svg" width="20" title="Arch Linux"> and <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Windows.svg" width="15" title="Windows">. There are many ways to accomplish the same task in Linux, and Linux tries to be very accommodating on different hardware, so I hope the steps provided here will be useful for lots of people who wander this same path.

## Dual-booting is generalist approach

A dual-boot setup where both systems are on the same hard disk drive is a *very generalist* one. You can have combinations of <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Windows.svg" width="15" title="Windows"> and Linux systems, for many tests and purposes, but you need your **booting partition** to take care of this. Every PC (probably) has a booting partition, and I like to think that *the boot partition is like a person* that rolls up it's sleeves and says "hold my beer, I'm gonna start this thing up".

> 📌 In a boot partition there's a booting software with information on the installed systems. I'll use [GRUB](https://www.gnu.org/software/grub/)!

## Ok, Arch is ready, now what?

After <img src="https://github.com/azihell/archfriend/blob/main/.github/images/Arch-svg.svg" width="20" title="Arch Linux"> is installed and GRUB took care of booting your system, there's tons of other settings that should be properly made in order to have a decent system running.

### "No desktop environment"

I decided to take customization to a different path. There's tons of people that can help you set up a mature desktop environment like KDE, GNOME, XFCE, Cinnamon, etc. But what I wanna do here is create a desktop computer that is **personal**, so I need to be able to fiddle with it, and the kind of liberty I want can be obtained by using *tiling window managers*.

#### Tiling window managers

These programs get this name from it's main idea usage: being able to split the computer screen into specific areas, containing (preferably) specific programs but still **occupying the whole screen**. Another feature is they are hell bent on keeping your hands away from the mouse, under the claim that "this wastes time and (alledgely) your wrists good health". They are supposed to provide a desktop that is optimized for your needs while still displaying an attractive look.

> 📌 I chose [QTile](http://www.qtile.org/) as my tiling manager.

## Proper graphics processing unit setup  

If you came here, there's a good chance you enjoy computers. A LOT. And your hardware probably has a dedicated graphics processing unit (an NVIDIA GeForce chip or something like that). I've got an Acer Nitro 5 with a 

📌 NVIDIA Corporation GP107M [GeForce GTX 1050 Mobile]

The whole point of this guide is to enable you to fully grasp your hardware capacities, so I'll cover GPU driver installation and setup. I also have two screens, so there's info on that too.