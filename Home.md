# Installation

* For a VM Download the ISO file from the latest version [here](https://cdn.openbsd.org/pub/OpenBSD/6.6/amd64/) - choose the install.iso file.
* For a bare metal install download the `installXX.img` file from the the [OpenBSD Website](https://www.openbsd.org/faq/faq4.html#Download)
  - create a bootable usb
  - run sudo fdisk -l to get the device name (in this case it's sda1)
  - reformat drive
    - if you're on ubuntu you can do this with the disk utility
  - make a bootable: sudo dd if=install66.fs of=/dev/sda1 bs=1M
  - or `sudo dd if=install69.img of=/dev/sdb1 status=progress`
* Check if you have UEFI or MBR: sudo parted -l
* [Guide](https://www.romanzolotarev.com/virtualbox/openbsd.html) specifically for a virtualbox install
* [Guide for bare metal install with disk encryption](https://www.romanzolotarev.com/openbsd/install.html) - use this only for encryption piece. Use the guide below for everything else.
* [This](https://www.openbsdhandbook.com/) is another good guide I've found. Supplement it with Absolute OpenBSD.
## Disk Encryption
* Use the [OpenBSD FAQ](https://www.openbsd.org/faq/faq14.html#softraidFDE)
* Read [this alternative guide](https://www.tumfatig.net/20190311/openbsd-laptop-with-full-disk-encryption/) then read the openBSD disk encrption documentation -- try it on a vulture instance.- Better Yet, try OpenBSD amsterdam 
* Google MBR vs. GPT/UEFI (something to do with the BIOS)
## Install
Use the defaults, except be sure to set start X window with xendom to YES

## Setup Wifi
Use the instructions here: [https://www.c0ffee.net/blog/openbsd-on-a-laptop/#networking](https://www.c0ffee.net/blog/openbsd-on-a-laptop/#networking)
* Set up `/etc/hostname.iwn0` file (assuming iwn0 is your wifi device) - be sure to quote both the network name and password
Assuming your wireless card is iwn0, create /etc/hostname.iwn0 with the following:
```
/etc/hostname.iwn0
join "YOUR_SSID" wpakey "YOUR_PASSPHRASE"
# you can specify other networks here too, in order of priority:
# join "WORK_SSID" wpakey "WORK_PASSPHRASE"
# join "OPEN_COFFEE_SHOP"
dhcp
inet6 autoconf
up powersave
```

To test your changes, undo the manual configuration we performed and run the netstart script:
```
ifconfig em0 down
ifconfig iwn0 down
pkill dhclient
sh /etc/netstart
```
* Make sure your channel is set to "auto" in your router
  
## Setup Doas
[https://www.c0ffee.net/blog/openbsd-on-a-laptop/#initial-configuration](https://www.c0ffee.net/blog/openbsd-on-a-laptop/#initial-configuration)

## Fix url to install packages
replace what's in etc/installurl with:
https://cdn.openbsd.org/pub/OpenBSD

## Window Managers
### Set up suckless dwn and other tools
- [use this link](https://paedubucher.ch/articles/2020-09-05-openbsd-on-the-desktop-part-i.html)
- for st term, use [this fork](https://github.com/khuedoan/st)
- You can also get a lot of suckless programs via [OpenBSD packages](https://openports.se/)
Make sure xenodm is enabled

#### To Switch Window managers
* create a file called .xsession in home dir
* add exec /usr/local/bin/NEW_WINDOW_MANAGER as the last line in xsession
* any other sh commands should come before it and end with "&" so they run in the background

### Make your Desktop Env nicer
https://edakawa.org/guide-customize-x-openbsd.html

### Make nice terminal fonts
xterm*faceName: Monospace
xterm*faceSize: 14

### Change fish shell prompt
in .config/fish/functions/fish_prompt.fish
`function fish_prompt
    echo (basename $PWD)"$ "
end`

Then run the following:

xrdb -merge ~/.Xresources

## Setup Firefox -- Harden it
doas pkg_add firefox
### Setup your python environment
doas pkg_add python

### Setup up bash
- see file
use this site to get good colors on ls command https://openbsd-systems.blogspot.com/2005/04/how-to-get-colors-in-openbsd-terminals.html
  
**Download the rest of your packages from here**
http://ports.su/lang/python
This will allow you to use online guides
## Next Cloud
https://adrianobarbosa.xyz/blog/compile-nextcloud-client.html

## Nordvpn / Wireguard / OpenVPN
https://adrianobarbosa.xyz/blog/compile-nextcloud-client.html

## Signal
https://h3artbl33d.nl/communication/2019/05/20/signal-openbsd/


## 
## Create Initial Settings and Set up X11 and a Window Manager
https://www.c0ffee.net/blog/openbsd-on-a-laptop

## Vim/vimrc (needs update for neovim)
- YouCompleteMe
- Pathogen or Vundle package manager

## Map Caps Lock to Escape
  - In .xsession file, put the following:
  - xmodmap -e "clear lock" -e "keycode 66 = Escape" -e "keycode 9 = Caps_Lock"

## Bash/Bashrc
- get settings from your current bashrc or look something up -- need good fonts

## use ksh (the default)

## Programs
### Firefox - be sure to harden it using guide on privacy tools i/o

### Keepassxc
pkg_add keepassxc

### Okular
### norvpn (either openvpn or wireguard)

### NextCloud
use [this guide](https://adrianobarbosa.xyz/blog/compile-nextcloud-client.html)

### IRC
- Try xchat (Gui) or epic (CLI)
- Try suckless simple IRC

### Crypto stuff

# Good general pages
https://www.romanzolotarev.com/openbsd/




