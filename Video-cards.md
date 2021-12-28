# NVIDIA and Intel graphics

Some laptops have two graphic cards. These steps cover the driver installation for a NVIDIA (a Geforce GTX 1050 Mobile), and an Intel graphic card.

On last page's [Software](https://github.com/azihell/archfriend/wiki/Arch-Linux-basics#software) section the Intel video card drivers were installed by the package `xf86-video-intel`. If you got some setting without an Intel graphic card, this package probably won't be useful (but I guess that's rare) Now let's proceed to the NVIDIA installation.

## Find out which are your cards

The output of the `lspci` can be filtered with `grep` to reveal the information needed:

```console
[boss@archie ~]$ lspci | grep VGA
00:02.0 VGA compatible controller: Intel Corporation CoffeeLake-H GT2 [UHD Graphics 630]
01:00.0 VGA compatible controller: NVIDIA Corporation GP107M [GeForce GTX 1050 Mobile] (rev a1)
```

That output shows both cards installed with details on their **code names** and their PCI slots.

> ⚠️ Recognizing the device and it's model is paramount to downloading the correct driver version. [This webpage](https://nouveau.freedesktop.org/CodeNames.html#NVE0) can help.


## Software

```console
[boss@archie ~]$ sudo pacman -
```