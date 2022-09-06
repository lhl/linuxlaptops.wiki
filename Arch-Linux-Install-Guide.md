# About

This is a personal install and setup guide that I've maintained/kept mostly up to date since 2015. This doc is migrated from [its original location on Dropbox Paper](https://paper.dropbox.com/doc/Arch-Linux-Install--BnWushdlRViNi5Puf13V2u65Ag-rJqQZXV8kp6qSX20nFEJ4) for stability and b/c Dropbox Paper seems to have dropped old revision history. 

Other resources:

* [Arch Linux Wiki: Installation guide](https://wiki.archlinux.org/title/Installation_guide)
* [LunaSec: Arch Linux Installation Guide For Developers](https://www.lunasec.io/docs/blog/arch-linux-installation-guide/)
* [GitHub - ejmg/an-idiots-guide-to-installing-arch-on-a-lenovo-carbon-x1-gen-6: so you wanted to install arch huh](https://github.com/ejmg/an-idiots-guide-to-installing-arch-on-a-lenovo-carbon-x1-gen-6#partitioning-and-configuring)
* [Arch Linux - UEFI, systemd-boot, LUKS, and btrfs - Austin Morlan](https://austinmorlan.com/posts/arch_linux_install/)
* [Arch Linux Full-Disk Encryption Installation Guide [Encrypted Boot, UEFI, NVMe, Evil Maid] · GitHub](https://gist.github.com/huntrar/e42aee630bee3295b2c671d098c81268)
* [User:Altercation/Bullet Proof Arch Install - ArchWiki](https://wiki.archlinux.org/title/User:Altercation/Bullet_Proof_Arch_Install)
* [The Arch Linux Handbook – Learn Arch Linux for Beginners](https://www.freecodecamp.org/news/how-to-install-arch-linux/)

# USB Boot Stick

- Download ISO
  
  - From: https://www.archlinux.org/download/
  - Directly: https://mirrors.kernel.org/archlinux/iso/latest/

- Check Signature
  
  - `gpg --verify archlinux-xxx.iso.sig archlinux-xxx.iso` 

- Write to USB stick
  
  - `lsblk -l` 
  
  - `dd bs=4M if=archlinux.iso of=/dev/sdb && sync` 
    
    - run as root
    
    - `/dev/sdb` should be USB drive
    
    - you can double check device w/ `fdisk -l` 
    
    - Docs: https://wiki.archlinux.org/index.php/USB_flash_installation_media#In_GNU.2FLinux

****

# **Initial Boot and Getting into New System**

- See Reference
  
  - https://wiki.archlinux.org/index.php/Installation_guide
    - High level, bare bones
  - https://wiki.archlinux.org/index.php/Beginners'_guide
    - More detailed, but lots of links
  - http://www.cdavis.us/wiki/index.php/Arch_Linux_Install_Guide
    - A complete personal guide

- Get a network connection
  
  - `ip link` to get device
  - `systemctl restart dhcpcd.service` for hardline
  - WiFi (uses `iwctl`)
    - `device list`
    - `station [wlan0] scan`
    - `station [wlan0] get-networks`
    - `station [wlan0] connect [SSID]`
  - See: https://wiki.archlinux.org/title/installation_guide#Connect_to_the_internet

- Make sure your clock is OK
  
  - `timedatectl set-ntp true` 
  - `timedatectl status` 

- Figure out your storage devices
  
  - Blah blah blah: https://wiki.archlinux.org/index.php/Beginners'_guide#Prepare_the_storage_devices
  - `lsblk -f` 
  - `fdisk -l` 
  - `cfdisk` 

- Make File Systems and Mount
  
  - Traditional swap + ext4 + swap
    
    - `mkfs.ext4 /dev/sda2` 
    - `mkswap /dev/sda3` 
    - `swapon /dev/sda3` 
    - `mount /dev/sda2 /mnt` 
    - `mkdir -p /mnt/boot` 
    - `mkfs.fat -F32 /dev/sda1` (make sure partition type is set to EFI System in cfdisk)
    - `mount /dev/sda1 /mnt/boot` 
      - EFI partition
  
  - Encrypted BTRFS + encrypted swap
    
    - `cfdisk` to gpt and make volumes
    - `mkfs.vfat -F32 -n "EFI" /dev/nvme0n1p1`
    - `mkswap -L swap /dev/nvem0n1p2`
    - `cryptsetup luksFormat /dev/nvme0n1p3`
      cryptsetup open /dev/nme0n1p3 btrfs
      mkfs.btrfs -L "arch" /dev/mapper/btrfs
      mount /dev/mapper/btrfs /mnt
      mount /dev/mapper/btrfs /mnt
      cd /mnt
  
  - See: 
    
    - https://www.bassamsaeed.ca/posts/encrypted-btrfs-archlinux/
    - https://wiki.archlinux.org/title/Dm-crypt/Device_encryption
    - https://gist.github.com/gutoandreollo/e12455886149a6c85a70
  
  - Make sure your arch key ring is up to date
    
    - `pacman -S`
    - `pacman -S archlinux-keyring` 

- Install the base system
  
  - `pacstrap -i /mnt base base-devel` linux linux-firmware linux-headers amd-ucode Intel-ucode 

- Generate fstab (w/ UUID)
  
  - `genfstab -U /mnt > /mnt/etc/fstab` 
  - `cat /mnt/etc/fstab` 

- chroot
  
  - `arch-chroot /mnt /bin/bash` 

****

# **In New System (chroot)**

- Select a mirror
  
  - `pacman -S reflector rsync` 
    - [https://wiki.archlinux.org/index.php/Reflector](https://wiki.archlinux.org/index.php/Reflector)
    - `reflector --verbose --country 'United States' -l 200 -p http --sort rate --save /etc/pacman.d/mirrorlist` 

- Update
  
  - `pacman -Syu` 
  - `pacman -Sy fish vim` 
  - `cd /usr/bin; rm vi; ln -s vim vi` 

- Locale
  
  - `vi /etc/locale.gen` and uncomment `en_US.UTF-8 UTF-8` 
  - `locale-gen` 
  - `echo LANG=en_US.UTF-8 > /etc/locale.conf` 

- Time
  
  - `ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime` 
  - `hwclock --systohc --utc` 

- Hostname
  
  - `echo '{$hostname}' > /etc/hostname`  

- Root
  
  - `passwd` 

- Boot Loader
  
  - systemd-boot (gummiboot)
    
    - `bootctl —path=/boot install` 
    
    - `vi /boot/loader/entries/arch.conf` 
      
            - title          Arch Linux
            - linux          /vmlinuz-linux
            - initrd         /initramfs-linux.img
            - options        root=/dev/sda2 rw
    
    - `vi /boot/loader/loader.conf` 
      
            - timeout 3
            - default arch
  
  - Notes
    
    - $esp = /boot if you’ve mounted things as I have (should be where the EFI folder is)
    - you need to boot from the boot stick as UEFI I order for UEFI to work
    - See also: https://wiki.archlinux.org/index.php/Archboot
    - You could use grub but it’s more of a PITA
      - GRUB UEFI - refuses to boot properly…
        - `pacman -S dosfstools grub os-prober efibootmgr` 
        - `grub-install —target=x86_64-efi —efi-directory=/boot —bootloader-id=grub —recheck` 
        - `grub-mkconfig -o /boot/grub/grub.cfg` 
        - `efibootmgr -v` 

- Network Setup
  
  - Here’s a basic thing you *could* do:
    - Wired on startup
      - `systemctl enable dhcpcd` 
    - Wireless
      - `pacman -S dialog` 
      - `wifi-menu` 
  - To simply start up the network once
    - `ip link`  to get your network devices
    - `ip link set {$interface_name} up`  to bring it up
    - `dhcpcd {$interface_name}`  to get a dhcp lease
  - Lets save ourselves some trouble and set up NetworkManager now though (otherwise you will need to `systemctl --type=service` and `systemctl disable` other network services)
  - `pacman -S networkmanager` 
  - `sudo systemctl enable NetworkManager` 
  - `sudo systemctl start NetworkManager` 

- Network Accessibility
  
  - `pacman -S openssh`
  - `systemctl enable sshd`
  - `systemctl start sshd`
  - `pacman -S avahi nss-mdns` 
  - `vi /etc/nsswitch.conf` and append mdns to the `hosts:` line
  - `sudo systemctl enable avahi-daemon.service` 
  - `sudo systemctl start avahi-daemon.service` 
  - Reference: https://wiki.archlinux.org/index.php/Avahi

- Install optional Packages
  
  - Honestly, we can do most of the stuff we know we want or need now, or we can just reboot and do w/ it once we’re not in chroot (make a user of course)

- Reboot
  
  - `exit` 
  - `umount -R /mnt` 
  - `reboot` 

----------

****

## **Create a Local User**

- Reference
  - [https://wiki.archlinux.org/index.php/Users_and_groups](https://wiki.archlinux.org/index.php/Users_and_groups)
- `useradd -m -G wheel -s /usr/bin/fish lhl` 
- `passwd lhl` 
- `visudo` 
  - uncomment `%``[wheel](https://notes.dropbox.com/?q=%23wheel)` `ALL=(ALL) ALL` 

## **Install pacaur for Package Management**

- `makepkg` won’t run as root so you need to make a local user first
- Reference
  - See: http://www.cdavis.us/wiki/index.php/Arch_Linux_Install_Guide#Installing_from_AUR
  - [https://aur.archlinux.org/packages/cower/](https://aur.archlinux.org/packages/cower/)
  - [https://aur.archlinux.org/packages/pacaur/](https://aur.archlinux.org/packages/pacaur/)
- Set up keys so packages will build
  - `gpg —list-keys` 
    - makes sure your current user has a gpg database
  - `echo ‘keyring /etc/pacman.d/gnupg/pubring.gpg’ >> ~/.gnupg/gpg.conf` 
  - Reference
    - https://bbs.archlinux.org/viewtopic.php?pid=1188316#p1188316
- Get Packages (as user)
  - `sudo pacman -S git wget curl perl yajl expac bash-completion` 
  - cower
    wget https://aur.archlinux.org/cgit/aur.git/snapshot/cower.tar.gz
    tar xvfz cower.tar.gz
    cd cower
    makepkg
    sudo pacman -U cower-{$version}.pkg.tar.xz 
    - No longer needed but if you need to add keys…
      - $ gpg --recv-key 1EB2638FF56C0C53
      - gpg: key F56C0C53: public key "Dave Reisner <d@falconindy.com>" imported
      - gpg: no ultimately trusted keys found
      - gpg: Total number processed: 1
      - gpg:               imported: 1
      - makepkg requires `/usr/bin/core_perl` in the path
        - bash `export PATH=/usr/bin:/usr/local/bin:/usr/bin/core_perl` 
        - fish `set PATH /usr/bin /usr/local/bin /usr/bin/core_perl` 
  - pacaur
    wget https://aur.archlinux.org/cgit/aur.git/snapshot/pacaur.tar.gz
    tar xvfz pacaur.tar.gz
    cd pacaur
    makepkg
    sudo pacman -U pacaur-{$version}.pkg.tar.xz 
- We can now use `pacaur` instead of pacman to install both official arch and unofficial AUR packages.

## **NTFS Drive Mounting**

NTFS is the best choice for data drives as it is the only modern FS that has support on Linux, OSX, and Windows.

- `pacaur -S ntfs-3g` 
- NTFS doesn’t support POSIX permissions well for cross-platform mounts
- Will fail to mount rw if there’s leftover metadata or other issues, usually fixable by `ntfsfix` 
  - Rather than adding to fstab, better to use a custom script for mounting which will try to run ntfsfix (called via rc.local systemd oneshot - see rc.local section)
  - See also: https://sudopacman.wordpress.com/2015/01/09/dont-use-ntfsfix-in-linux-just-turn-off-fast-boot-in-windows/
- Reference: https://wiki.archlinux.org/index.php/NTFS-3G

## **Other File Systems**

- `pacaur -S btrfs-progs dosfstools exfat-utils f2fs-tools fuse-exfat gdisk gpart gparted ms-sys mtools nilfs-utils` 
- Note Linux can only mount journaled HFS+ partitions as read-only

## **rc.local w/ systemd**

- Use: http://notes.ponderworthy.com/rclocal-in-arch-linux-systemd
  - `/etc/systemd/system/rc-local.service` can't be symlink, doesn’t work, don't know why
- `sudo systemctl enable rc-local.service` 
- Make sure `/etc/rc.local` is an executable script (this can be a symlink)
- Alternatively: https://aur.archlinux.org/packages/rc-local/

****

## **NTP**

systemd-timesyncd might not work w/o systemd-networkd - this doesn’t necessarily play well with networkmanager 

- `sudo timedatectl set-ntp true` 
- `sudo timedatectl status` 
- Uncomment NTP in `/etc/systemd/timesyncd.conf`  if necessary
- Reference
  - https://wiki.archlinux.org/index.php/Systemd-timesyncd
  - https://github.com/systemd/systemd/issues/798
  - http://xmodulo.com/switch-from-networkmanager-to-systemd-networkd.html
  - https://wiki.archlinux.org/index.php/systemd-networkd

Alternative

- `pacaur -S ntpdate`
- `sudo ntpdate -s time.nist.gov`

## **CPU Drivers**

- Intel
  
  - `pacaur -S intel-ucode` 

- AMD
  
  - `pacaur -S amd-ucode`

- Grub
  
  # grub-mkconfig -o /boot/grub/grub.cfg

- gummiboot
  
  - Add `initrd  /intel-ucode.img` before other initrd in `/boot/loader/entries/arch.conf` 

## **Power Management**

If laptop:

- `pacaur -S ethtool lm_sensors lsb-release smartmontools tlp tp_smapi x86_energy_perf_policy` 
- `pacaur -S powertop` 
- `sudo systemctl enable tlp.service` 
- `sudo systemctl enable tlp-sleep.service` 
- `sudo tlp start` 
- Stats
  - 4.6W idle w/ Lenovo X250 (i7-5600 2.6GHz, 8GB RAM, 512GB SSD) @ 30% backlight, 5GHz Wifi (70/70 quality, -22dB)
    - [https://mjg59.dreamwidth.org/34868.html](https://mjg59.dreamwidth.org/34868.html)
      - Wait for v4.2 kernel for better power? currently when idle, state is in pc6, 0% pc7
    - `powertune --auto-tune` increases discharge rate for some reason, but worth testing
- Reference
  - https://wiki.archlinux.org/index.php/TLP
  - https://wiki.archlinux.org/index.php/Power_management
  - https://www.reddit.com/r/thinkpad/comments/3gpmqc/tlppowertop_optimizations_and_suspend_to_ram_linux/

## **Wifi Drivers**

If you have weird hardware, this may be an issue…

- Reference
  - https://wiki.archlinux.org/index.php/Wireless_network_configuration
  - https://wiki.archlinux.org/index.php/Broadcom_wireless
- Find out what HW you have
  - `lspci -k` for PCI, or for USB `lsusb -v` 
- Broadcom
  - While there are open source drives, `broadcom-wl` (restricted) is supposedly the most stable. You will need to wait until setting up pacaur to install those (dkms version makes kernel upgrades less likely to break things) 
  - `pacaur -S broadcom-wl-dkms` 
    - If you don’t have wired ethernet or a USB wireless interface you will need to use the offline installation instructions:
      - https://wiki.archlinux.org/index.php/Broadcom_wireless
  - `modprobe wl` 
- Realtek
  - Some Realtek drivers should be in the mainline kernel. If not
  - `pacaur -S dkms linux-headers` 
  - Search for appropriate drivers https://aur.archlinux.org/packages/?O=0&SeB=nd&K=realtek&outdated=&SB=n&SO=a&PP=50&do_Search=Go
- Kernel Upgrades
  - Regular
    - `pacaur -S broadcom-wl` 
    - `sudo modprobe wl` 
  - DKMS
    - While dkms is listed as less likely to break things, this hasn’t been the case for me. If you upgrade the kernel, you will probably want to `pacuar -R broadcom-wl-dkms` and `pacaur -S broadcom-wl-dkms` to reinstall before rebooting
    - If not you probably can do the following:
      - `dkms status` 
      - `sudo dkms remove broadcom-wl/6.30.233.271 --all` 
        - this should be whatever version is listed
      - `sudo dkms build broadcom-wl/6.30.233.271` 
      - `sudo dkms install broadcom-wl/6.30.233.271` 
      - `sudo systemctl restart dkms.service` 
      - `modprobe wl` 
        - If this doesn’t work a reboot might help
  - If that doesn’t work, you’re going to need to want to either remove/install `broadcom-wl-dkms` from a hard line or copy the package over sneakernet. Terrible I know. 

****

## **Video Card Drivers**

- `lspci | grep VGA` 
- Intel
  - `pacaur -S xf86-video-intel` 
- Nvidia
  - `pacaur -S nvidia nvidia-libgl nvidia-settings nvidia-utils cuda`  
  - Reference: [https://wiki.archlinux.org/index.php/NVIDIA](https://wiki.archlinux.org/index.php/NVIDIA)
- AMD
  - `pacaur -S amdgpu-pro` 
  - `yay -S xf86-video-amdgpu`
  - OpenCL stuff
    - `pacaur -S opencl-headers ocl-icd opencl-amd amdapp-sdk` 
      - You may need to `pacaur -Se amdapp-sdk` and fix a dangling symlink: https://github.com/cviebig/arch-aur-amdapp-sdk/commit/97fde4b432ff2bdda186da4d81bc24a2241111a9
  - Reference
    - https://wiki.archlinux.org/index.php/AMDGPU

****

## **Basic Apps**

- `pacaur -Syu` 
- `pacaur -S cpio lbzip2 links lsof lzop mlocate net-tools openssh p7zip rsync sift the_silver_searcher time unace unrar unzip wireless_tools xz zip` 
- `pacaur -S bind-tools` 
- `pacaur -S python2 python2-setuptools` 
- `sudo easy_install-2.7 pip` 
- `pacaur -S python python-setuptools` 
- `sudo easy_install pip` 
- CLI niceness
  - `pacaur -S fish` 
  - `chsh -s /usr/bin/fish` 
  - `pacaur -S byobu` 
  - `sudo pip install powerline-status psutil` 
  - `pacaur -S python-pygit2` 
- mdns
  - `pacaur -S avahi nss-mdns` 
  - `vi /etc/nsswitch.conf` and append mdns to the `hosts:` line
  - `sudo systemctl enable avahi-daemon.service` 
  - `sudo systemctl start avahi-daemon.service` 
  - Reference: https://wiki.archlinux.org/index.php/Avahi
- Arch feedback
  - `pacaur -S pkgstats` 

## **Monitoring Tools**

- `pacaur -S dstat htop nmon` 
- `pacaur -S bmon iftop nbwmon nethogs nload slurm vnstat wavemon` 
  - https://wiki.archlinux.org/index.php/VnStat
- `pacaur -S baobab` 
- `sudo pip install glances` 

## **XWindows**

- `pacaur -S xorg xorg-server xorg-server-utils xorg-server-xephyr` 
- `sudo nvidia-xconfig` 
- Be sure to add     `Option         "NoLogo"` to the `/etc/X11/xorg.conf` if you don't want the logo to flash w/ an Nvidia card
  - https://wiki.archlinux.org/index.php/NVIDIA#Minimal_configuration

## Wayland
Wayland window managers:
```
paru -S labwc
paru -S sway
paru -S qtile python-pywlroots
paru -S gnome gnome-extra
```
* https://github.com/labwc/labwc - openbox inspired stacking window manager
* https://wiki.archlinux.org/title/sway - i3 compatible tiling manager
* https://wiki.archlinux.org/title/Qtile - Python based tiling manager
* https://wiki.archlinux.org/title/GNOME - big integrated desktop environment (DE)

****

****

## **LightDM**

- `pacaur -S lightdm lightdm-gtk-greeter accountsservice` 
- `systemctl enable lightdm.service` 

## **GUI**

- WM & Friends
  
  - `pacaur -S compton gnome-keyring gsimplecal hsetroot openbox network-manager-applet scrot tint2` 

- Fonts (infinality-bundle)
  
  - infanility is dead. here’s how to remove it:
    
    - https://gist.github.com/cryzed/e002e7057435f02cc7894b9e748c5671
      pacaur -S cairo
      pacaur -S fontconfig
      pacaur -S pkgbrowser
      pacaur -Rns ibfonts-meta-extended
      pacaur -S gsfonts
      pacaur -S ttf-dejavu
      pacaur -S cantarell-fonts
      pacaur -S tt-droid
      pacaur -S ttf-liberation
      
      # Remove/replace rest of the fonts
      
      pacaur -S fonts-meta-extended-lt
      ln -s /etc/fonts/conf.avail/11-lcdfilter-default.conf /etc/fonts/conf.d
      ln -s /etc/fonts/conf.avail/10-sub-pixel-rgb.conf /etc/fonts/conf.d

- Powerline Fonts
  
  - `git clone https://github.com/powerline/fonts.git` 
  - `cd fonts; ./install.sh; cd ..; rm -rf fonts` 

- Terminal
  
  - `pacaur -S rxvt-unicode termite` 
  - See also: https://randomfoo.net/2018/06/30/switching-from-urxvt-to-termite

- File Manager (including iOS + Android support)
  
  - `pacaur -S gvfs gvfs-afc gvfs-gphoto2 gvfs-mtp mtpfs thunar thunar-volman thunar-archive-plugin thunar-media-tags-plugin tumbler usbmuxd xarchiver` 

- Clipboard Manager
  
  - `pacaur -S copyq clipit` 

- Notifications
  
  - `pacaur -S dunst` 

- Launcher
  
  - `pacaur -S bc pastebinit albert` 

- Search (recoll may be better, will test if it ever becomes a need/problem)
  
  - `pacaur -S tracker` 
  - `tracker daemon -s` 
  - `tracker status` 
  - `tracker-needle` for search gui
  - `pacaur -S ripgrep`

- Sound
  
  - `pacaur -S alsa-utils pulseaudio pulseaudio-alsa pavucontrol pnmixer` 

## **Browsers**

- Chromium
  - `pacuar -S chromium` 
- Google Chrome
  - `pacaur -S google-chrome` 
  - `pacaur -S google-chrome-beta` 
- Firefox
  - `pacaur -S firefox` 
- Firefox Developer (use Firefox dependencies)
  - the AUR is broken and we want regular updates anyway
  - wget https://download.mozilla.org/?product=firefox-devedition-latest-ssl&os=linux64&lang=en-US
    - see also: https://download-installer.cdn.mozilla.net/pub/firefox/nightly/latest-mozilla-aurora/
  - `tar xvfj firefox-{$version}.en-US.linux-x86_64.tar.bz2` 
  - `sudo mv firefox /opt/firefox-developer` 
  - `sudo ln -s /opt/firefox-developer/firefox /usr/bin/firefox-developer` 
- Flash for Firefox
  - `pacaur -S freshplayerplugin-git` 
  - Chek version: http://www.adobe.com/software/flash/about/
- H.264 for Firefox
  - `pacaur -S gstreamer gst-libav gst-plugins-base gst-plugins-good gst-plugins-ugly` 
  - about:config
    - media.gstreamer.enabled=true
    - media.mediasource.enabled=true
    - media.mediasource.mp4.enabled=true
    - media.mediasource.webm.enabled=true
  - Check support: https://www.youtube.com/html5
  - Firefox Developer Edition has issues w/ H.264
- Google Talk
  - `pacuar -S google-talkplugin` 
- Set Default Browser
  - `xdg-settings set default-web-browser google-chrome-beta.desktop` 
  - Settings are in `~/.config/mimeapps.list` 
  - You can debug via:
    - `bash -x xdg-open http://www.google.com` 
    - See https://wiki.archlinux.org/index.php/Default_applications

****

## **Development**

- General
  - `pacaur -S gvim` 
    - make sure .vimrc is installed (see config)
    - `git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim` 
    - `vim +PluginInstall +qall` 
  - `pacaur -S npm` 
  - `sudo npm install http-server -g` 
  - `pacaur -S racket` 
  - `sudo pip install httpie` 
  - `sudo pip install ipython[notebook]` 
- Lensley
  - `sudo easy_install-2.7 pip` 
  - `sudo pip2 install envoy ll-xist==3.25 pycurl pyserial python-memcached` 
  - `pacaur -S imagemagick openjpeg2` 
  - `pacaur -S mysql-workbench` 
- VR
  - `pacaur -S unity-editor` 
  - `pacaur -S osvr-core-git osvr-libfunctionality-git osvr-oculus-rift-git osvr-steamvr-git osvr-tracker-viewer-git` 
- ARM
  - `pacaur -S debootstrap qemu-user-static binfmt-support` 

## **WINE/1Password**

- uncomment [multilib] in /etc/pacman.conf
- `pacaur -Syu` 
- `pacaur -S wine winetricks lib32-alsa-lib lib32-alsa-plugins lib32-mpg123 lib32-libpulse lib32-gnutls samba` 
- `winetricks allfonts` 
- `wine 1Password-4.6.0.585.exe` 
  - where 1Password... is the installer
- To run 1Password
  - `wine 'C:\Program Files (x86)\1Password 4\1Password.exe'` 
  - see `~/.local/share/applications/wine/Programs/1Password/1Password 4.desktop` 
- Browser plugin
  - Disable signature validation in 1Password > Help > Advanced
    - [https://support.1password.com/invalid-code-signature-win/](https://support.1password.com/invalid-code-signature-win/)
  - Install as Normal (ie via Extension Stores)
- To autostart 1Password Helper
  - Add to `.config/openbox/autostart` 
    - `wine 'C:\Program Files (x86)\1Password 4\Agile1pAgent.exe'` 
- See also:
  - [https://gist.github.com/matchy2/7c3c3eb82c5056d0fd59](https://gist.github.com/matchy2/7c3c3eb82c5056d0fd59) 
  - Protocol
    - https://discussions.agilebits.com/discussion/2936/chrome-extension-on-linux/p2
    - https://discussions.agilebits.com/discussion/38328/1password-and-wine-safety
    - https://blog.agilebits.com/2015/06/17/1password-inter-process-communication-discussion/
  - http://niels.kobschaetzki.net/blog/2014/07/10/1password-4-in-linux/
  - https://discussions.agilebits.com/discussion/2846/new-product-request-1password-for-linux/p9

****

## **Multimedia**

- Images
  - `pacaur -S eog gthumb qiv` 
  - `pacaur -S evince mcomix` 
  - `pacaur -S gimp`
  - `pacaur` `` `-S okular`
- Music
  - `pacaur -S clamz moc-svn mopidy mopidy-spotify spotify` 
  - Spotify may have issues w/ the AUR (2017-04-25)
    gpg --recv-keys --keyserver hkp://pgp.mit.edu D9C4D26D0E604491
    gpg --recv-keys --keyserver hkp://pgp.mit.edu 5CC908FDB71E12C2
    pacaur -S libopenssl-1.0-compat libcurl-openssl-1.0
    cd ~/.cache/pacaur/spotify
    git clean -fdx
    git pull origin # cheers agm28011997
    git checkout 226c803
  - Reference:
    - https://aur.archlinux.org/packages/spotify/
- Video
  - `pacaur -S atomicparsley ffmpeg rtmpdump gnome-vfs gst-libav gst-plugins-bad gst-plugins-good libva-vdpau-driver libmtp lua-socket mpv vlc youtube-dl` 
    - new versions of vlc may segfault w/o intel-ucode update

## **Slack**

- `pacaur -S slack-desktop` 
  ****## **Dropbox**
- `pacaur -S dropbox dropbox-cli thunar-dropbox` 
- Reference[:](https://wiki.archlinux.org/index.php/Dropbox) https://wiki.archlinux.org/index.php/Dropbox
- MAX file watches
  - `echo fs.inotify.max_user_watches=100000 | sudo tee -a /etc/sysctl.conf; sudo sysctl -p` 

****

## **Android Development**

- Install
  - `vi /etc/pacman.conf` and enable `[multilib]` and `[multilib-testing]` 
  - `pacaur -S android-sdk android-sdk-platform-tools android-sdk-build-tools android-studio android-udev` 
  - infinality bundles preferred but maybe not available?
- Permissions for sdk manager updates
  - `sudo chown -R :lhl /opt/android-sdk` 
  - `sudo chmod -R g+w /opt/android-sdk` 
- Fix Fonts
  - `sudo vi /opt/android-studio/bin/studio64.vmoptions` 
    - `-Dawt.useSystemAAFontSettings=on` 
- Reference: https://wiki.archlinux.org/index.php/Android

## **Steam**

- `pacaur -S steam` 
- requires `multilib`

## **Bluetooth**

- `pacaur -S bluez bluez-firmware bluez-libs bluez-utils pulseaudio-alsa pulseaudio-bluetooth` 
- `pacaur -S blueman` 
- Notes
  - depending on your tlp settings, you may need to `rfkill list` and `rfkill unblock bluetooth` to enable Bluetooth. You can change settings in `/etc/default/tlp` 
  - Once bluetooth is enabled, `blueman-applet` works great for searching, pairing, and setting up devices as an audio sink.
  - See: http://askubuntu.com/questions/180744/how-to-enable-hard-blocked-bluetooth-in-thinkpad-edge-320
- Reference
  - https://wiki.archlinux.org/index.php/Bluetooth
  - https://wiki.archlinux.org/index.php/Bluetooth_headset
  - https://wiki.archlinux.org/index.php/Blueman
  - http://vlsd.blogspot.com/2013/11/bluetooth-headphones-and-arch-linux.html
- Autostart (on boot)
  - https://wiki.archlinux.org/index.php/Bluetooth#Auto_power-on_after_boot
- For advanced BT audio support use `pulseaudio-modules-bt-git`
  - https://aur.archlinux.org/packages/pulseaudio-modules-bt-git/
  - https://github.com/EHfive/pulseaudio-modules-bt
  - https://bytee.net/blog/sony-mdr-1000x-on-linux
  - https://eischmann.wordpress.com/2019/02/11/better-bluetooth-sound-quality-on-linux/

Sony MDR-1000XM3 Setup

    ## Requires pulseaudio-modules-bt-git (w/ libldac)
    # echo 'load-module module-bluetooth-discover a2dp_config="ldac_eqmid=hq"' >> /etc/pulse/default.pa
    # echo 'load-module module-bluez5-discover a2dp_config="ldac_eqmid=sq"' >> /etc/pulse/default.pa
    $ pulseaudio -k; pulseaudio --start
    
    # Reconnect w/ blueman or bluetoothctl
    
    $ pactl list sinks | grep -e bluez -e a2dp_codec
            Name: bluez_sink.XX_XX_XX_XX_XX_XX.a2dp_sink
            Driver: module-bluez5-device.c
            Monitor Source: bluez_sink.XX_XX_XX_XX_XX_XX.a2dp_sink.monitor
                    bluetooth.a2dp_codec = "LDAC"
                    device.api = "bluez"
                    bluez.path = "/org/bluez/hci0/dev_XX_XX_XX_XX_XX_XX"
                    bluez.class = "0x240404"
                    bluez.alias = "WH-1000XM3"

## Fonts

    pacaur -S all-repository-fonts
    pacaur -S nerd-fonts-git

See also: https://aur.archlinux.org/packages/ttf-google-fonts-git/
(updated too often to install)

https://github.com/ryanoasis/nerd-fonts

## Printing

    pacaur -S cups cups-pdf
    systemctl enable org.cups.cupsd
    systemctl start org.cups.cupsd
    
    ### Add user to sys to be able to lpinfo as user (vigr, vigr -s)
    
    # https://willhaley.com/blog/printing-in-arch-linux/
    # https://wiki.archlinux.org/index.php/CUPS/Troubleshooting#Bad_permissions
    /etc/udev/rules.d/10-dymo.rules
    SUBSYSTEMS=="usb", ATTRS{idVendor}=="0922", ATTRS{idProduct}=="1001", MODE="0664", GROUP="lp", OWNER="lhl"
    udevadm control --reload-rules
    # replug device
    # to check lsusb to get device bus etc, the ls -l /dev/bus/usb/[bus] to make sure permissions are correct

## Electron Apps

**Dropbox Paper**
Papyrus

**Wunderlist**
Wunderlistux
https://github.com/edipox/wunderlistux

- Run installer script (be sure to review it yourself)
    cd /usr/local/bin
    sudo ln -s /opt/wunderlistux/Wunderlistux

**Facebook Messenger**
Messenger for Desktop
https://github.com/aluxian/Messenger-for-Desktop

Caprine
https://github.com/sindresorhus/caprine

**Evernote**
Whatever
https://github.com/CellarD0-0r/whatever

****

## **Config**

- Setup .ssh keys
- Clone private dotfiles repo
  - Checkout onto home/local volume in case /data doesn’t mount
- Symlink config
  - `mv .config .config.local` 
  - `ln -s dotfiles/common/config .config` 

# Maintenance

## wifi

breaks w/ every kernel update

    pacaur -S broadcom-wl 
    sudo modprobe wl

## ncurses5-compat-libs

if you have verification issues
https://aur.archlinux.org/packages/ncurses5-compat-libs/

    gpg --keyserver pgp.mit.edu --recv-keys F7E48EDB

Compton not working

- glx issue, check w/ `glxinfo | grep OpenGL` to see what’s up
- no glx, bwaa, is it the nvidia drivers?
- try `nvidia-beta nvidia-libgl-beta` 
- yep, that fixed it, isn’t that a bitch?

----------

# **TODO**

- Clipboard Manager - function like ClipMenu
  - Clipit is not as nice as [ClipMenu for OS X](http://ClipMenu for OS X). [GPaste](https://github.com/Keruspe/GPaste) looks good but requires a bajillion packages (and then the AUR fails to build).
    - gpaste
      - `pacaur -S gobject-introspection` 
      - `pacaur -S gpaste-git` 
- SSB
  - Make it easy to launch executables
  - Better work on the favicon.ico
- Sound
  - Smartly adjust volume and output (headphone, speaker, bluetooth speaker)

----------

​

# **Extra Ref/WIP**

ip link set enp0s25 up
ip addr add 192.168.2.2/24 broadcast 192.168.2.255 dev enp0s25
ip route add default via 192.168.2.1

DNS
[https://wiki.archlinux.org/index.php/Resolv.conf](https://wiki.archlinux.org/index.php/Resolv.conf)
echo 'nameserver 8.8.8.8' >> /etc/resolve.conf

**1Password**

- 1Password Anywhere
  - put into `rc.local`:
    - `/usr/bin/http-server -p 8000 /data/Dropbox/1Password.agilekeychain &` 
- vs keepass http://www.slant.co/topics/900/compare/~lastpass_vs_1password_vs_keepass
  - https://itunes.apple.com/en/app/minikeepass-secure-password/id451661808?mt=8
  - http://keepass.info/plugins.html

## **USB 3 Drive Troubleshooting**

Issues appear to be w/ the USB port itself…

- If experiencing hangs while transferring files, this may be due to bugs with the UAS (USB Attached SCSI) system
- debug (see hangups/resets) w/ `journalctl -f` 
- Disable the UAS module
  - `sudo echo ‘blacklist uas’ > /etc/modprobe.d/usb3-drives.conf` 
- See also:
  - [http://forum.siduction.org/index.php?topic=5400.0](http://forum.siduction.org/index.php?topic=5400.0)
  - [https://bbs.archlinux.org/viewtopic.php?id=183190](https://bbs.archlinux.org/viewtopic.php?id=183190)
  - [http://archlinuxarm.org/forum/viewtopic.php?f=53&t=7854](http://archlinuxarm.org/forum/viewtopic.php?f=53&t=7854) 
  - [http://electronicdesign.com/embedded/whats-difference-between-usb-uasp-and-bot](http://electronicdesign.com/embedded/whats-difference-between-usb-uasp-and-bot)

http://blog.goodstuff.im/1password
https://github.com/asianmack/1password-anywhere
https://github.com/Gyran/chrome-1passwordanywhere-extension
https://learn2.agilebits.com/1Password4/Security/keychain-design.html
https://github.com/openpassword/blimey
https://github.com/robbiev/multipass-chrome
http://www.lucianofiandesio.com/1password-in-linux

**Network Sharing**
[https://wiki.archlinux.org/index.php/NetworkManager](https://wiki.archlinux.org/index.php/NetworkManager)
dnsmasq
https://wiki.archlinux.org/index.php/Advanced_traffic_control
https://www.archlinux.org/packages/community/x86_64/netbrake/
http://freecode.com/projects/pyshaper/

**Wunderlist**

******Evernote**

- `pacaur -S nixnote-beta` 

http://www.geeknote.me/
geeknote-improved-git

- `pacaur -S lib32-gnutls samba` 
- Notes:
  - https://www.codeweavers.com/support/wiki/diag/missinglibgnutls
  - https://bbs.archlinux.org/viewtopic.php?id=164320

******SSB**
https://aur.archlinux.org/packages/fogger-bzr/
https://github.com/rubiojr/bottles

Übersicht for Linux
http://tracesof.net/uebersicht/

http://www.webupd8.org/2009/04/conky-like-desktop-info-application.html
https://launchpad.net/~m-buck/+archive/ubuntu/gtk-desktop-info
https://code.launchpad.net/~m-buck/+junk/gtk-desktop-info
http://ubuntuforums.org/showthread.php?t=1010808
http://bloc.eurion.net/archives/2009/standalone-pygtk-desktop-widgets/

Almost works...
Dead project.
https://launchpad.net/screenlets
https://en.wikipedia.org/wiki/Screenlets

- screenlets
  - `pacaur -S python2-feedparser python2-pillow python2-pytz python2-numpy screenlets screenlets-pack-basic` 
  - `sudo gdk-pixbuf-query-loaders --update-cache` 
  - `sudo gtk-update-icon-cache -t -f /usr/share/icons/hicolor` 

byobu++ 
automated terminal management and history

Power Management
https://wiki.archlinux.org/index.php/Power_management#Power_management_with_systemd
https://wiki.archlinux.org/index.php/Power_management#Sleep_hooks

See also:
https://github.com/uncon/wiki/blob/master/arch_linux/xps13.md

Figure out
https://wiki.archlinux.org/index.php/Openbox#obm-xdg

LemonBar
[https://www.linux.org.ru/gallery/11843658.png](https://www.linux.org.ru/gallery/11843658.png) 

![](http://i.imgur.com/cVPylyx.png)

[http://i.imgur.com/cVPylyx.png](http://i.imgur.com/cVPylyx.png) 
https://wiki.archlinux.org/index.php/Lemonbar

Aliases
https://www.reddit.com/r/archlinux/comments/3sh9q4/what_aliasesbash_functions_do_you_use_to_that/

Fixing Tearing
this seems to work: https://bbs.archlinux.org/viewtopic.php?id=161403
see also:
https://bbs.archlinux.org/viewtopic.php?id=173890
https://bbs.archlinux.org/viewtopic.php?id=199445
http://unix.stackexchange.com/questions/182801/why-is-video-tearing-such-a-problem-in-linux

Evernote w/ Wine
// 
// winetricks wininet
// https://forum.winehq.org/viewtopic.php?p=74609
pacaur -S lib32-openssl098
pacaur -S openssl098
// http://comments.gmane.org/gmane.comp.emulators.wine.bugs/396702

Time Zone switching
https://wiki.archlinux.org/index.php/time

    timedatectl set-timezone America/Los_Angeles

## Suspend on Idle

    pacaur -S xautolock
    
    Add to .xinitrc
    xautolock -time 15 -locker 'systemctl suspend' -notify [margin] -notifier [notifier] &

https://wiki.archlinux.org/index.php/Allow_users_to_shutdown

Don’t Lock if watching video:

- locker calls script

- script checks for video playing or app whitelist

- fullscreen
  
  - http://unix.stackexchange.com/questions/251318/how-do-i-find-out-the-window-name-of-fullscreen-internet-content-eg-flash

- or just when sound is active
    cat /proc/asound/card*/pcm*/sub*/status | grep RUNNING
    pacmd list-sink-inputs
  
        - http://stackoverflow.com/questions/17404443/how-to-detect-that-the-sound-is-currently-playing-in-linux
        - http://superuser.com/questions/393448/detecting-audio-playing-in-a-bash-script
        - http://unix.stackexchange.com/questions/61337/testing-from-a-script-if-audio-devices-are-in-silent

- file operation
  
  - dstat? - raw amount
  - atop or iotop for process
    - Another option is to use: `sudo iotop -aoP` 
      -a    Will show accumulated output
      -o    Will only output 
      -P    Will only show processes instead of threads
    - This program will tell you how much a process has written to disk and read from disk since iotop was started.
    - http://serverfault.com/questions/169676/howto-check-disk-i-o-utilisation-per-process
  - https://wiki.archlinux.org/index.php/Zeitgeist
  - http://unix.stackexchange.com/questions/66795/how-to-check-progress-of-running-cp
  - http://askubuntu.com/questions/14252/how-in-a-script-can-i-determine-if-a-file-is-currently-being-written-to-by-ano
  - http://serverfault.com/questions/415596/determine-if-file-is-in-the-process-of-being-written-upon
  - http://unix.stackexchange.com/questions/5959/how-can-i-pause-resume-rsync
  - http://unix.stackexchange.com/questions/176387/move-file-but-only-if-its-closed

http://stackoverflow.com/questions/17020031/how-can-i-determine-if-html5-player-is-running-in-browser

Adapt https://github.com/iye/lightsOn/blob/master/lightsOn.sh

https://aur.archlinux.org/packages/caffeine-ng
[https://gist.github.com/boarpig/8118854](https://gist.github.com/boarpig/8118854)

suspend/hibernate
http://blog.programmableproduction.com/2016/02/22/ArchLinux-Powermanagement-Setting-Hibernate/
https://wiki.archlinux.org/index.php/Power_management#Hybrid_sleep
https://wiki.archlinux.org/index.php/Laptop#Power_management
https://wiki.archlinux.org/index.php/hibernate-script
https://feeding.cloud.geek.nz/posts/creating-a-modern-tiling-desktop-environment-using-i3/
https://bbs.archlinux.org/viewtopic.php?id=150867
https://wiki.archlinux.org/index.php/Power_management#Delayed_hibernation_service_file

Notifications
https://github.com/sboli/twmn
notify-send
http://askubuntu.com/questions/65184/the-notify-send-bubble-looks-ugly-with-openbox-yellow-black-and-non-transpare
http://www.knopwob.org/dunst/screenshots.html
https://github.com/halhen/statnot

Moom/Resizer

- easy commands / help/kb shortcut to resize windows, smaller, left half etc

Styling Notifications
https://github.com/tatou-tatou/Themes/tree/master/Stendhal
https://www.reddit.com/r/unixporn/comments/3eqxba/i3gaps_gruvbox_inspired/
http://dotshare.it/dots/1013/
https://github.com/zachbwh/bspwm_rice
https://github.com/atweiden/dotfiles

https://github.com/knopwob/dunst/issues/114

[knopwob/dunst#114](https://github.com/knopwob/dunst/issues/114)
https://nildeala.fr/2013/02/16/dunst-notifications-minimalistes-et-elegantes.html
https://www.reddit.com/r/unixporn/comments/3otrjh/i3gaps_got_bored_of_using_the_gruvbox_setup_for/
https://github.com/TomboFry/dotfiles
https://plus.google.com/106152149097741431219/posts/f48dhBiRtpg
https://m.reddit.com/r/unixporn/comments/46g091
http://www.gulfweb.net/rlwalker/astronomy/calendar/GoogleCalendarSearchCommandLine.htm
https://github.com/magdeoz/i3-Arch-config
https://github.com/casey/dotbot-user-study/blob/master/configs/jubnzv-dotfiles_install.conf.yaml

## sudoers.d

- Can’t have a ‘.’ in the filename
- Need to be chmod a+x along path
- need to be own by root

--- Copy and paste

# Maintenance

## wifi

breaks w/ every kernel update

`pacaur -S broadcom-wl` 

`sudo modprobe wl`

## ncurses5-compat-libs

if you have verification issues

[AUR (en) - ncurses5-compat-libs](https://aur.archlinux.org/packages/ncurses5-compat-libs/)

`gpg --keyserver pgp.mit.edu --recv-keys F7E48EDB`

Compton not working

- glx issue, check w/ glxinfo | grep OpenGL to see what’s up
- no glx, bwaa, is it the nvidia drivers?
- try nvidia-beta nvidia-libgl-beta 
- yep, that fixed it, isn’t that a bitch?

---

# **TODO**

- Clipboard Manager - function like ClipMenu

- Clipit is not as nice as [ClipMenu for OS X](http://ClipMenu for OS X). [GPaste](https://github.com/Keruspe/GPaste) looks good but requires a bajillion packages (and then the AUR fails to build).

- gpaste

- pacaur -S gobject-introspection 

- pacaur -S gpaste-git 

- SSB

- Make it easy to launch executables

- Better work on the favicon.ico

- Sound

- Smartly adjust volume and output (headphone, speaker, bluetooth speaker)

---

​

# **Extra Ref/WIP**

ip link set enp0s25 up

ip addr add 192.168.2.2/24 broadcast 192.168.2.255 dev enp0s25

ip route add default via 192.168.2.1

DNS

[Domain name resolution - ArchWiki](https://wiki.archlinux.org/index.php/Resolv.conf)

echo 'nameserver 8.8.8.8' >> /etc/resolve.conf

**1Password**

- 1Password Anywhere

- put into rc.local:

- /usr/bin/http-server -p 8000 /data/Dropbox/1Password.agilekeychain & 

- vs keepass [url next</title><path fill="currentColor" d="M17 32.153l-2.121-2.122 12.15-12.15h-6.847v-3.002h11.97v11.97h-3.001v-6.847z" fill-rule="evenodd"></path></symbol><symbol viewbox="0 0 48 48" id="i-ban" xmlns="http://www.w3.org/2000/svg"><path d="M24 4C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm0 36c-8.84 0-16-7.16-16-16 0-3.7 1.27-7.09 3.37-9.8L33.8 36.63C31.09 38.73 27.7 40 24 40zm12.63-6.2L14.2 11.37C16.91 9.27 20.3 8 24 8c8.84 0 16 7.16 16 16 0 3.7-1.27 7.09-3.37 9.8z"></path></symbol><symbol viewbox="0 0 48 48" id="i-bell" xmlns="http://www.w3.org/2000/svg"><path d="M24 42a3 3 0 0 0 3-3h-6a3 3 0 0 0 3 3zm9.75-9v-8.25c0-4.613-3.203-8.46-7.5-9.48v-1.02A2.247 2.247 0 0 0 24 12a2.247 2.247 0 0 0-2.25 2.25v1.02c-4.298 1.02-7.5 4.867-7.5 9.48V33l-3 3v1.5h25.5V36l-3-3z"></path></symbol><symbol viewbox="0 0 48 48" id="i-calendar" xmlns="http://www.w3.org/2000/svg"><g fill="none" fill-rule="evenodd"><path d="M18 22h-4v4h4v-4zm8 0h-4v4h4v-4zm8 0h-4v4h4v-4zm4-14h-2V4h-4v4H16V4h-4v4h-2c-2.22 0-3.98 1.8-3.98 4L6 40c0 2.2 1.78 4 4 4h28c2.2 0 4-1.8 4-4V12c0-2.2-1.8-4-4-4zm0 32H10V18h28v22z" fill="#000" fill-rule="nonzero"></path><path d="M0 0h48v48H0z"></path></g></symbol><symbol viewbox="0 0 34 34" id="i-caret-circle-down-solid" xmlns="http://www.w3.org/2000/svg"><path d="M17 34C7.611 34 0 26.389 0 17S7.611 0 17 0s17 7.611 17 17-7.611 17-17 17zm.5-11.667L23 15H12l5.5 7.333z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-down" xmlns="http://www.w3.org/2000/svg"><path d="M14 19l10 10 10-10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-left" xmlns="http://www.w3.org/2000/svg"><path d="M29 14L19 24l10 10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-right" xmlns="http://www.w3.org/2000/svg"><path d="M19 34l10-10-10-10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-up" xmlns="http://www.w3.org/2000/svg"><path d="M14 29l10-10 10 10z"></path></symbol><symbol viewbox="0 0 15 15" id="i-categories" xmlns="http://www.w3.org/2000/svg"><path d="M11.5 0H15v3.5h-3.5zm0 5.75H15v3.5h-3.5zm0 5.75H15V15h-3.5zM5.75 0h3.5v3.5h-3.5zM0 11.5h3.5V15H0zm5.75 0h3.5V15h-3.5zm0-5.75h3.5v3.5h-3.5zM0 5.75h3.5v3.5H0zM0 0h3.5v3.5H0z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chart-bar" xmlns="http://www.w3.org/2000/svg"><path d="M33.333 12H14.667A2.666 2.666 0 0 0 12 14.667v18.666A2.666 2.666 0 0 0 14.667 36h18.666A2.666 2.666 0 0 0 36 33.333V14.667A2.666 2.666 0 0 0 33.333 12zM20 30.667h-2.667v-9.334H20v9.334zm5.333 0h-2.666V17.333h2.666v13.334zm5.334 0H28v-5.334h2.667v5.334z"></path></symbol><symbol viewbox="0 0 36 36" id="i-chart-bar-circle-solid" xmlns="http://www.w3.org/2000/svg"><path d="M18 36C8.059 36 0 27.941 0 18S8.059 0 18 0s18 8.059 18 18-8.059 18-18 18zm-4-11V15h-3v10h3zm5.5 0V11h-3v14h3zm5.5 0v-6h-3v6h3z"></path></symbol><symbol viewbox="0 0 48 48" id="i-check" xmlns="http://www.w3.org/2000/svg"><path d="M18 31.34L9.66 23l-2.83 2.83L18 37l24-24-2.83-2.83z"></path></symbol><symbol viewbox="0 0 13 13" id="i-check-circle-solid" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M6.662 12.5a6 6 0 1 0 0-12 6 6 0 0 0 0 12zm2.636-8.175L5.814 7.808 4.44 6.436l-.819.82 2.192 2.19 4.303-4.302-.82-.82z"></path></symbol><symbol viewbox="0 0 18 20" id="i-check-hexagon" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M2.129 3.939a3 3 0 0 0-1.54 2.62v7.27a3 3 0 0 0 1.54 2.62l5.254 2.93a3 3 0 0 0 2.922 0l5.254-2.93a3 3 0 0 0 1.539-2.62v-7.27a3 3 0 0 0-1.539-2.62l-5.254-2.93a3 3 0 0 0-2.922 0l-5.254 2.93zm10.6 2.157L7.155 11.67 4.959 9.474l-1.31 1.31 3.506 3.507 6.884-6.884-1.31-1.311z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-down" xmlns="http://www.w3.org/2000/svg"><path d="M33.17 16.67L24 25.84l-9.17-9.17L12 19.5l12 12 12-12z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-left" xmlns="http://www.w3.org/2000/svg"><path d="M31.83 14.83L29 12 17 24l12 12 2.83-2.83L22.66 24z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-right" xmlns="http://www.w3.org/2000/svg"><path d="M20 12l-2.83 2.83L26.34 24l-9.17 9.17L20 36l12-12z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-up" xmlns="http://www.w3.org/2000/svg"><path d="M24 16.5l-12 12 2.83 2.83L24 22.16l9.17 9.17L36 28.5z"></path></symbol><symbol viewbox="0 0 48 48" id="i-comment" xmlns="http://www.w3.org/2000/svg"><path d="M44 21.1c0 2.625-.893 5.05-2.679 7.276-1.785 2.225-4.21 3.983-7.276 5.273-3.066 1.29-6.414 1.935-10.045 1.935-1.042 0-2.12-.06-3.237-.181-2.946 2.64-6.369 4.465-10.267 5.476a16.71 16.71 0 0 1-2.545.498 1.028 1.028 0 0 1-.744-.222c-.2-.166-.32-.367-.38-.639s.112-.621.186-.734l.134-.204.157-.192.178-.204a325.263 325.263 0 0 1 1.462-1.64c.156-.174.387-.472.692-.895.305-.422.547-.807.726-1.154.178-.347.38-.792.602-1.335a14.52 14.52 0 0 0 .58-1.72c-2.336-1.343-4.177-3.002-5.524-4.979C4.673 25.483 4 23.363 4 21.1c0-1.96.528-3.835 1.585-5.623 1.056-1.788 2.478-3.33 4.263-4.628 1.786-1.298 3.914-2.327 6.384-3.09 2.47-.761 5.06-1.142 7.768-1.142 3.631 0 6.98.645 10.045 1.935 3.065 1.29 5.49 3.047 7.276 5.273C43.107 16.05 44 18.475 44 21.1zM18.859 32.806l.995-.892 1.328.144c.978.105 1.917.158 2.818.158 3.132 0 5.985-.55 8.582-1.643 2.532-1.065 4.478-2.475 5.885-4.228 1.315-1.639 1.939-3.334 1.939-5.183 0-1.848-.624-3.543-1.94-5.182-1.406-1.753-3.352-3.163-5.884-4.228-2.597-1.093-5.45-1.643-8.582-1.643-2.332 0-4.546.326-6.653.976-2.093.645-3.86 1.5-5.315 2.557-1.406 1.022-2.504 2.214-3.317 3.59-.756 1.28-1.12 2.573-1.12 3.93 0 1.585.466 3.055 1.439 4.482 1.043 1.53 2.49 2.835 4.376 3.919l2.005 1.152-.606 2.232a17.082 17.082 0 0 1-.683 2.024c-.202.49-.392.919-.573 1.29a20.395 20.395 0 0 0 5.306-3.455z"></path></symbol><symbol viewbox="0 0 48 48" id="i-compare-cards" xmlns="http://www.w3.org/2000/svg"><path d="M17.949 32.855c.39.383.861.683 1.393.87l-.945.253a2.385 2.385 0 0 1-2.92-1.686l-3.395-12.668a2.385 2.385 0 0 1 1.686-2.92l5.297-1.42-.247 1.42-4.575 1.199a1.192 1.192 0 0 0-.843 1.46l3.41 12.52c.158.59.55.77 1.139.686v.286zm-1.795-11.854a1.192 1.192 0 1 1-.617-2.303A1.192 1.192 0 0 1 16.154 21zm7.337-6.021a2.26 2.26 0 0 0-2.552 1.923L19.21 29.21a2.26 2.26 0 0 0 1.924 2.552l8.95 1.258a2.26 2.26 0 0 0 2.553-1.923l1.73-12.307a2.26 2.26 0 0 0-1.924-2.552l-8.95-1.258zm-.016-1.68l9.446 1.328a3.577 3.577 0 0 1 3.044 4.04l-1.826 12.987A3.577 3.577 0 0 1 30.1 34.7l-9.445-1.328a3.577 3.577 0 0 1-3.044-4.04l1.825-12.987a3.577 3.577 0 0 1 4.04-3.045zm.185 7.25a1.192 1.192 0 1 1 .332-2.36 1.192 1.192 0 0 1-.332 2.36zm3.542.498a1.192 1.192 0 1 1 .332-2.361 1.192 1.192 0 0 1-.332 2.361zm3.542.498a1.192 1.192 0 1 1 .332-2.361 1.192 1.192 0 0 1-.332 2.361z"></path></symbol><symbol viewbox="0 0 48 48" id="i-compress" xmlns="http://www.w3.org/2000/svg"><path d="M12.084 38.037l-2.121-2.121 7.908-7.908h-6.848v-3.002h11.97v11.97h-3V30.13l-7.909 7.908zM35.879 10L38 12.121l-7.908 7.909h6.847v3.001H24.97v-11.97h3.001v6.847L35.88 10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-control-bars" xmlns="http://www.w3.org/2000/svg"><path d="M12 30.667v2.666h8v-2.666h-8zm0-16v2.666h13.333v-2.666H12zM25.333 36v-2.667H36v-2.666H25.333V28h-2.666v8h2.666zm-8-16v2.667H12v2.666h5.333V28H20v-8h-2.667zM36 25.333v-2.666H22.667v2.666H36zM28 20h2.667v-2.667H36v-2.666h-5.333V12H28v8z"></path></symbol><symbol viewbox="0 0 48 48" id="i-copy" xmlns="http://www.w3.org/2000/svg"><path d="M6 10H2v32c0 2.21 1.79 4 4 4h32v-4H6V10zm36-8H14c-2.21 0-4 1.79-4 4v28c0 2.21 1.79 4 4 4h28c2.21 0 4-1.79 4-4V6c0-2.21-1.79-4-4-4zm0 32H14V6h28v28zm-8-8h-8v-4h4c2.21 0 4-1.79 4-4v-4c0-2.21-1.79-4-4-4h-8v4h8v4h-4c-2.21 0-4 1.79-4 4v8h12v-4z"></path></symbol><symbol viewbox="0 0 48 48" id="i-crown" xmlns="http://www.w3.org/2000/svg"><path d="M35.395 11C37.386 11 39 12.68 39 14.75c0 1.69-1.074 3.118-2.55 3.588l-2.724 13.157V37H14.492v-5.505l-2.706-13.092C10.19 18.018 9 16.53 9 14.75 9 12.68 10.614 11 12.605 11c.077.003.154 0 .232 0 1.991 0 3.605 1.68 3.605 3.75a3.803 3.803 0 0 1-1.318 2.9l3.346 2.976 3.399-3.044a3.807 3.807 0 0 1-1.241-2.832c0-2.07 1.614-3.75 3.605-3.75 1.99 0 3.604 1.68 3.604 3.75a3.8 3.8 0 0 1-1.372 2.945l3.283 2.931 3.358-2.979a3.803 3.803 0 0 1-1.315-2.897c0-2.07 1.614-3.75 3.604-3.75z"></path></symbol><symbol viewbox="0 0 48 48" id="i-ellipsis" xmlns="http://www.w3.org/2000/svg"><path d="M12 20c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4zm24 0c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4zm-12 0c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4z"></path></symbol><symbol viewbox="0 0 17 13" id="i-envelope" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M16.824 1.866c0-.825-.745-1.5-1.655-1.5H1.93c-.91 0-1.655.675-1.655 1.5v9c0 .825.745 1.5 1.655 1.5H15.17c.91 0 1.655-.675 1.655-1.5v-9zm-1.655 0l-6.62 3.75-6.619-3.75H15.17zm-6.62 5.25L1.93 3.366v7.5H15.17v-7.5l-6.62 3.75z"></path></symbol><symbol viewbox="0 0 16 16" id="i-exclamation-triangle" xmlns="http://www.w3.org/2000/svg"><path d="M0 14.91h16L8 1.09zm8.727-2.183H7.273v-1.454h1.454zm0-2.909H7.273V6.91h1.454z"></path></symbol><symbol viewbox="0 0 48 48" id="i-expand" xmlns="http://www.w3.org/2000/svg"><path d="M20.891 24.987l2.122 2.122-7.909 7.908h6.848v3.002H9.982v-11.97h3.001v6.847l7.908-7.909zm6.218-1.974l-2.122-2.122 7.909-7.908h-6.848V9.981h11.97v11.97h-3.001v-6.847l-7.908 7.909z"></path></symbol><symbol viewbox="0 0 48 48" id="i-eye" xmlns="http://www.w3.org/2000/svg"><path d="M24 9C14 9 5.46 15.22 2 24c3.46 8.78 12 15 22 15 10.01 0 18.54-6.22 22-15-3.46-8.78-11.99-15-22-15zm0 25c-5.52 0-10-4.48-10-10s4.48-10 10-10 10 4.48 10 10-4.48 10-10 10zm0-16c-3.31 0-6 2.69-6 6s2.69 6 6 6 6-2.69 6-6-2.69-6-6-6z"></path></symbol><symbol viewbox="0 0 128 128" id="i-facebook" xmlns="http://www.w3.org/2000/svg"><path d="M55.488 19.152c3.927-3.713 9.512-4.967 14.78-5.124 5.573-.05 11.143-.02 16.715-.017.022 5.838.024 11.677-.002 17.515-3.601-.007-7.205.009-10.806-.007-2.283-.14-4.628 1.578-5.043 3.826-.055 3.906-.02 7.815-.018 11.72 5.282.022 10.564-.006 15.845.014-.387 5.65-1.093 11.276-1.92 16.879-4.666.043-9.334-.005-13.999.024-.041 16.666.022 33.332-.032 49.999-6.93.028-13.863-.014-20.792.019-.132-16.668.01-33.345-.072-50.016-3.381-.035-6.764.024-10.144-.028.013-5.603.004-11.206.006-16.807 3.379-.041 6.76.008 10.138-.024.102-5.447-.103-10.9.107-16.343.338-4.31 1.992-8.653 5.237-11.63z"></path></symbol><symbol viewbox="0 0 48 48" id="i-feedback" xmlns="http://www.w3.org/2000/svg"><path d="M14.4 12h19.2a2.39 2.39 0 0 1 2.388 2.4L36 36l-4.8-4.8H14.4a2.4 2.4 0 0 1-2.4-2.4V14.4a2.4 2.4 0 0 1 2.4-2.4zm2.4 5.733v2.4h14.4v-2.4H16.8zm9.6 6v-2.4h-9.6v2.4h9.6z"></path></symbol><symbol viewbox="0 0 128 128" id="i-fire" xmlns="http://www.w3.org/2000/svg"><path d="M103.335 32.065a4.02 4.02 0 0 0-1.466-3.88 3.953 3.953 0 0 0-4.106-.504c-.346.15-8.475 3.908-11.593 14.926-.798 2.777-1.305 5.63-1.65 8.33-1.174-1.96-2.24-3.922-3.04-5.606-8.555-18.563-4.504-40.343-4.477-40.566a4.024 4.024 0 0 0-1.226-3.71 4.006 4.006 0 0 0-3.81-.898c-1.04.303-25.48 7.75-31.263 38.86-2.106 11.338-.827 22.38.88 29.727-2.506-1.7-4.718-4.147-6.93-7.606-3.252-5.144-5.73-14.408-5.757-14.5a3.967 3.967 0 0 0-3.33-2.952c-1.654-.178-3.2.592-4 2.013-.4.69-9.567 17.195-9.567 32.506C12 107.057 33.374 128 63.517 128c30.383 0 52.424-20.943 52.424-49.796 0-11.926-1.678-18.152-7.408-27.75-6.37-10.628-5.25-18.117-5.197-18.39z"></path></symbol><symbol viewbox="0 0 48 48" id="i-flag" xmlns="http://www.w3.org/2000/svg"><path d="M27.8 11L27 7H9v34h4V27h11.2l.8 4h14V11z"></path></symbol><symbol viewbox="0 0 48 48" id="i-globe" xmlns="http://www.w3.org/2000/svg"><path d="M24 4C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm-2 35.86C14.11 38.88 8 32.16 8 24c0-1.23.15-2.43.42-3.58L18 30v2c0 2.21 1.79 4 4 4v3.86zm13.79-5.07A3.974 3.974 0 0 0 32 32h-2v-6c0-1.1-.9-2-2-2H16v-4h4c1.1 0 2-.9 2-2v-4h4c2.21 0 4-1.79 4-4v-.83c5.86 2.37 10 8.11 10 14.83 0 4.16-1.6 7.94-4.21 10.79z"></path></symbol><symbol viewbox="0 0 128 128" id="i-google" xmlns="http://www.w3.org/2000/svg"><path d="M64.816 58.143V72.2h23.149c-.933 6.033-6.997 17.689-23.149 17.689C50.88 89.889 39.51 78.29 39.51 64c0-14.291 11.37-25.889 25.306-25.889 7.93 0 13.236 3.398 16.269 6.326L92.163 33.72C85.05 27.04 75.837 23 64.816 23 42.251 23 24 41.333 24 64s18.25 41 40.816 41C88.373 105 104 88.366 104 64.937c0-2.694-.292-4.744-.641-6.794H64.816z" fill-rule="evenodd"></path></symbol><symbol viewbox="0 0 48 48" id="i-happy-face" xmlns="http://www.w3.org/2000/svg"><path d="M23.982 6C33.936 6 42 14.064 42 24s-8.064 18-18.018 18C14.046 42 6 33.936 6 24S14.046 6 23.982 6zM24 31.2c-2.664 0-4.95-1.458-6.21-3.6h-3.006c1.44 3.69 5.022 6.3 9.216 6.3 4.194 0 7.776-2.61 9.216-6.3H30.21c-1.26 2.142-3.546 3.6-6.21 3.6zm6.3-9a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4zm-12.6 0a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4z"></path></symbol><symbol viewbox="0 0 21 19" id="i-heart" xmlns="http://www.w3.org/2000/svg"><path d="M19.615 6.433c0 5.31-9 11-9 11s-9-5.69-9-11c0-3.465 2-5 4.5-5s4.5 3 4.5 3 2-3 4.5-3 4.5 1.535 4.5 5z"></path></symbol><symbol viewbox="0 0 48 48" id="i-image" xmlns="http://www.w3.org/2000/svg"><path d="M15 19.857l6.429 7.727 9-11.584L42 31.429H6z"></path></symbol><symbol viewbox="0 0 48 48" id="i-image-solid" xmlns="http://www.w3.org/2000/svg"><path d="M42 38V10c0-2.21-1.79-4-4-4H10c-2.21 0-4 1.79-4 4v28c0 2.21 1.79 4 4 4h28c2.21 0 4-1.79 4-4zM17 27l5 6.01L29 24l9 12H10l7-9z"></path></symbol><symbol viewbox="0 0 48 48" id="i-info-circle" xmlns="http://www.w3.org/2000/svg"><path d="M22 34h4V22h-4v12zm2-30C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm0 36c-8.82 0-16-7.18-16-16S15.18 8 24 8s16 7.18 16 16-7.18 16-16 16zm-2-22h4v-4h-4v4z"></path></symbol><symbol viewbox="0 0 48 48" id="i-info-circle-solid" xmlns="http://www.w3.org/2000/svg"><path d="M24 4C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm2 30h-4V22h4v12zm0-16h-4v-4h4v4z"></path></symbol><symbol viewbox="0 0 48 48" id="i-link" xmlns="http://www.w3.org/2000/svg"><path d="M7.8 24c0-3.42 2.78-6.2 6.2-6.2h8V14h-8C8.48 14 4 18.48 4 24s4.48 10 10 10h8v-3.8h-8c-3.42 0-6.2-2.78-6.2-6.2zm8.2 2h16v-4H16v4zm18-12h-8v3.8h8c3.42 0 6.2 2.78 6.2 6.2 0 3.42-2.78 6.2-6.2 6.2h-8V34h8c5.52 0 10-4.48 10-10s-4.48-10-10-10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-neutral-face" xmlns="http://www.w3.org/2000/svg"><path d="M23.982 6C33.936 6 42 14.064 42 24s-8.064 18-18.018 18C14.046 42 6 33.936 6 24S14.046 6 23.982 6zM30.3 22.2a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4zm-12.6 0a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4zm.9 5.4v2.7h10.8v-2.7H18.6z"></path></symbol><symbol viewbox="0 0 48 48" id="i-pencil" xmlns="http://www.w3.org/2000/svg"><path d="M6 34.5V42h7.5l22.13-22.13-7.5-7.5L6 34.5zm35.41-20.41c.78-.78.78-2.05 0-2.83l-4.67-4.67c-.78-.78-2.05-.78-2.83 0l-3.66 3.66 7.5 7.5 3.66-3.66z"></path></symbol><symbol viewbox="0 0 48 48" id="i-plus" xmlns="http://www.w3.org/2000/svg"><path d="M38 26H26v12h-4V26H10v-4h12V10h4v12h12z"></path></symbol><symbol viewbox="0 0 36 36" id="i-plus-circle" xmlns="http://www.w3.org/2000/svg"><path d="M18 35C8.611 35 1 27.389 1 18S8.611 1 18 1s17 7.611 17 17-7.611 17-17 17zm0-1.889c8.346 0 15.111-6.765 15.111-15.111S26.346 2.889 18 2.889 2.889 9.654 2.889 18 9.654 33.111 18 33.111zm1.133-20.778v4.534h4.534v2.266h-4.534v4.534h-2.266v-4.534h-4.534v-2.266h4.534v-4.534h2.266z"></path></symbol><symbol viewbox="0 0 48 48" id="i-price-drop" xmlns="http://www.w3.org/2000/svg"><title>price drop](http://www.slant.co/topics/900/compare/~lastpass_vs_1password_vs_keepass)

- https://itunes.apple.com/en/app/minikeepass-secure-password/id451661808?mt=8

- [Plugins - KeePass](http://keepass.info/plugins.html)

## **USB 3 Drive Troubleshooting**

Issues appear to be w/ the USB port itself…

- If experiencing hangs while transferring files, this may be due to bugs with the UAS (USB Attached SCSI) system

- debug (see hangups/resets) w/ journalctl -f 

- Disable the UAS module

- sudo echo ‘blacklist uas’ > /etc/modprobe.d/usb3-drives.conf 

- See also:

- [(solved) Terrible slow usb 3.0 ssd&nbsp;–&nbsp;Siduction Forum](http://forum.siduction.org/index.php?topic=5400.0)

- [uas problem in linux 3.15.1, need advice on the problem [SOLVED] / Kernel &amp; Hardware / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=183190)

- [Arch Linux ARM &bull; View topic - [solved]system hang after attached USB hard disk](http://archlinuxarm.org/forum/viewtopic.php?f=53&t=7854) 

- http://electronicdesign.com/embedded/whats-difference-between-usb-uasp-and-bot

[Post: 1Password on Linux and OS X](http://blog.goodstuff.im/1password)

[GitHub - asianmack/1password-anywhere: Chrome Extension for 1Password Anywhere use on Chromebooks—requires Dropbox authentication](https://github.com/asianmack/1password-anywhere)

[GitHub - Gyran/chrome-1passwordanywhere-extension: use 1Passwordanywhere to use your 1Passwords on any platform](https://github.com/Gyran/chrome-1passwordanywhere-extension)

[1Password Support](https://learn2.agilebits.com/1Password4/Security/keychain-design.html)

[GitHub - openpassword/blimey](https://github.com/openpassword/blimey)

[GitHub - robbiev/multipass-chrome: Unofficial 1Password Chrome extension](https://github.com/robbiev/multipass-chrome)

http://www.lucianofiandesio.com/1password-in-linux

**Network Sharing**

[NetworkManager - ArchWiki](https://wiki.archlinux.org/index.php/NetworkManager)

dnsmasq

[Advanced traffic control - ArchWiki](https://wiki.archlinux.org/index.php/Advanced_traffic_control)

[Arch Linux - netbrake 0.2-7 (x86_64)](https://www.archlinux.org/packages/community/x86_64/netbrake/)

[Best Open Source Linux Software 2022](http://freecode.com/projects/pyshaper/)

**Wunderlist**

**Evernote**

- pacaur -S nixnote-beta 

[http://www.geeknote.me/](http://www.geeknote.me/)

geeknote-improved-git

- pacaur -S lib32-gnutls samba 

- Notes:

- [Missing or broken libgnutls library | Knowledge Base | CodeWeavers](https://www.codeweavers.com/support/wiki/diag/missinglibgnutls)

- [[SOLVED] ntlm_auth errors / Networking, Server, and Protection / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=164320)

**SSB**

https://aur.archlinux.org/packages/fogger-bzr/

[GitHub - rubiojr/bottles: Turn Your Web Apps into Real Linux Apps :)](https://github.com/rubiojr/bottles)

Übersicht for Linux

[Übersicht](http://tracesof.net/uebersicht/)

[Conky-like Desktop Info Application With Html Support (gtk-desktop-info) [Ubuntu / Linux] ~ Web Upd8: Ubuntu / Linux blog](http://www.webupd8.org/2009/04/conky-like-desktop-info-application.html)

[PPA named gtk-desktop-info for Kaivalagi : Kaivalagi](https://launchpad.net/~m-buck/+archive/ubuntu/gtk-desktop-info)

[gtk-desktop-info : Code : Kaivalagi](https://code.launchpad.net/~m-buck/+junk/gtk-desktop-info)

[[all variants] Desktop Info App With Html Support (gtk-desktop-info)](http://ubuntuforums.org/showthread.php?t=1010808)

http://bloc.eurion.net/archives/2009/standalone-pygtk-desktop-widgets/

Almost works...

Dead project.

https://launchpad.net/screenlets

[Screenlets - Wikipedia](https://en.wikipedia.org/wiki/Screenlets)

- screenlets

- pacaur -S python2-feedparser python2-pillow python2-pytz python2-numpy screenlets screenlets-pack-basic 

- sudo gdk-pixbuf-query-loaders --update-cache 

- sudo gtk-update-icon-cache -t -f /usr/share/icons/hicolor 

byobu++ 

automated terminal management and history

Power Management

[Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Power_management_with_systemd)

[Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Sleep_hooks)

See also:

https://github.com/uncon/wiki/blob/master/arch_linux/xps13.md

Figure out

[Openbox - ArchWiki](https://wiki.archlinux.org/index.php/Openbox#obm-xdg)

LemonBar

https://www.linux.org.ru/gallery/11843658.png 

![](http://i.imgur.com/cVPylyx.png)

http://i.imgur.com/cVPylyx.png 

[Lemonbar - ArchWiki](https://wiki.archlinux.org/index.php/Lemonbar)

Aliases

https://www.reddit.com/r/archlinux/comments/3sh9q4/what_aliasesbash_functions_do_you_use_to_that/

Fixing Tearing

this seems to work: [[SOLVED] Tearless compositing. / Applications &amp; Desktop Environments / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=161403)

see also:

[[SOLVED] Nvidia tearing / Applications &amp; Desktop Environments / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=173890)

[[SOLVED] Nvidia Geforce GTX 970 Screen Tearing / Applications &amp; Desktop Environments / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=199445)

[graphics - Why is video tearing such a problem in Linux? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/182801/why-is-video-tearing-such-a-problem-in-linux)

Evernote w/ Wine

// 

// winetricks wininet

// [Evernote Cannot Connect To Internet - WineHQ Forums](https://forum.winehq.org/viewtopic.php?p=74609)

pacaur -S lib32-openssl098

pacaur -S openssl098

// http://comments.gmane.org/gmane.comp.emulators.wine.bugs/396702

Time Zone switching

[Time - ArchWiki](https://wiki.archlinux.org/index.php/time)

`timedatectl set-timezone America/Los_Angeles`

## Suspend on Idle

`pacaur -S xautolock`

`   `

`Add to .xinitrc`

`xautolock -time 15 -locker 'systemctl suspend' -notify [margin] -notifier [notifier] &`

`   `

[Allow users to shutdown - ArchWiki](https://wiki.archlinux.org/index.php/Allow_users_to_shutdown)

Don’t Lock if watching video:

- locker calls script

- script checks for video playing or app whitelist

- fullscreen

- [x11 - How do I find out the window name of fullscreen internet content (eg Flash)? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/251318/how-do-i-find-out-the-window-name-of-fullscreen-internet-content-eg-flash)

- or just when sound is active

`cat /proc/asound/card*/pcm*/sub*/status | grep RUNNING`

`pacmd list-sink-inputs`

- [bash - How to detect that the sound is currently playing in Linux? - Stack Overflow](http://stackoverflow.com/questions/17404443/how-to-detect-that-the-sound-is-currently-playing-in-linux)

- [ubuntu 11.10 - Detecting audio playing in a bash script - Super User](http://superuser.com/questions/393448/detecting-audio-playing-in-a-bash-script)

- [linux - Testing if audio devices / sound cards are currently playing? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/61337/testing-from-a-script-if-audio-devices-are-in-silent)

- file operation

- dstat? - raw amount

- atop or iotop for process

- Another option is to use: sudo iotop -aoP 

`-a    Will show accumulated output`

`-o    Will only output` 

`-P    Will only show processes instead of threads`

- This program will tell you how much a process has written to disk and read from disk since iotop was started.

- [linux - How to check disk I/O utilization per process? - Server Fault](http://serverfault.com/questions/169676/howto-check-disk-i-o-utilisation-per-process)

- [Zeitgeist - ArchWiki](https://wiki.archlinux.org/index.php/Zeitgeist)

- [How to check progress of running cp? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/66795/how-to-check-progress-of-running-cp)

- [bash - How, in a script, can I determine if a file is currently being written to by another process? - Ask Ubuntu](http://askubuntu.com/questions/14252/how-in-a-script-can-i-determine-if-a-file-is-currently-being-written-to-by-ano)

- [linux - Determine if file is in the process of being written upon? - Server Fault](http://serverfault.com/questions/415596/determine-if-file-is-in-the-process-of-being-written-upon)

- [process - How can I pause/resume rsync - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/5959/how-can-i-pause-resume-rsync)

- [linux - Move file but only if it&#39;s closed - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/176387/move-file-but-only-if-its-closed)

[html - How can I determine if HTML5 player is running in browser? - Stack Overflow](http://stackoverflow.com/questions/17020031/how-can-i-determine-if-html5-player-is-running-in-browser)

Adapt [lightsOn/lightsOn.sh at master · iye/lightsOn · GitHub](https://github.com/iye/lightsOn/blob/master/lightsOn.sh)

[AUR (en) - caffeine-ng](https://aur.archlinux.org/packages/caffeine-ng)

https://gist.github.com/boarpig/8118854

suspend/hibernate

[Archlinux enabling hibernation - Programmable Production](http://blog.programmableproduction.com/2016/02/22/ArchLinux-Powermanagement-Setting-Hibernate/)

[Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Hybrid_sleep)

[Laptop - ArchWiki](https://wiki.archlinux.org/index.php/Laptop#Power_management)

[ArchWiki:Archive - ArchWiki](https://wiki.archlinux.org/index.php/hibernate-script)

[Creating a modern tiling desktop environment using i3](https://feeding.cloud.geek.nz/posts/creating-a-modern-tiling-desktop-environment-using-i3/)

[Hibernate when i press power button / Newbie Corner / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=150867)

[Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Delayed_hibernation_service_file)

Notifications

[GitHub - sboli/twmn: A notification system for tiling window managers](https://github.com/sboli/twmn)

notify-send

[11.04 - The notify-send bubble looks ugly with openbox. (yellow, black and non transparent) - Ask Ubuntu](http://askubuntu.com/questions/65184/the-notify-send-bubble-looks-ugly-with-openbox-yellow-black-and-non-transpare)

http://www.knopwob.org/dunst/screenshots.html

[GitHub - halhen/statnot: Status / Notification system for lightweight Window Managers](https://github.com/halhen/statnot)

Moom/Resizer

- easy commands / help/kb shortcut to resize windows, smaller, left half etc

Styling Notifications

[Themes/Stendhal at master · tatou-tatou/Themes · GitHub](https://github.com/tatou-tatou/Themes/tree/master/Stendhal)

https://www.reddit.com/r/unixporn/comments/3eqxba/i3gaps_gruvbox_inspired/

[DotShare.it](http://dotshare.it/dots/1013/)

[GitHub - zachbwh/bspwm_rice: My configs that I use for my bspwm environment](https://github.com/zachbwh/bspwm_rice)

[GitHub - atweiden/dotfiles: Dotfiles](https://github.com/atweiden/dotfiles)

https://github.com/knopwob/dunst/issues/114  

[knopwob/dunst#114](https://github.com/knopwob/dunst/issues/114)

https://nildeala.fr/2013/02/16/dunst-notifications-minimalistes-et-elegantes.html

https://www.reddit.com/r/unixporn/comments/3otrjh/i3gaps_got_bored_of_using_the_gruvbox_setup_for/

[GitHub - TomboFry/dotfiles: [WIP] XTerm/urxvt/st, Oh-my-Zsh, Vim](https://github.com/TomboFry/dotfiles)

https://plus.google.com/106152149097741431219/posts/f48dhBiRtpg

https://m.reddit.com/r/unixporn/comments/46g091

[insanum/gcalcli · GitHub](http://www.gulfweb.net/rlwalker/astronomy/calendar/GoogleCalendarSearchCommandLine.htm)

[GitHub - magdeoz/dotfiles: dotfiles, bspwm, lemobar, ranger, X](https://github.com/magdeoz/i3-Arch-config)

[dotbot-user-study/jubnzv-dotfiles_install.conf.yaml at master · casey/dotbot-user-study · GitHub](https://github.com/casey/dotbot-user-study/blob/master/configs/jubnzv-dotfiles_install.conf.yaml)

## sudoers.d

- Can’t have a ‘.’ in the filename
- Need to be chmod a+x along path
- need to be own by root

# Install

# Initial Setup

# Apps

# 

# **Create a USB Boot Stick**

- Download ISO

- From: [Arch Linux - Downloads](https://www.archlinux.org/download/)

- Directly: [Index of /archlinux/iso/latest/](https://mirrors.kernel.org/archlinux/iso/latest/)

- Check Signature

- gpg --verify archlinux-xxx.iso.sig archlinux-xxx.iso 

- Write to USB stick

- lsblk -l 

- dd bs=4M if=archlinux.iso of=/dev/sdb && sync 

- run as root

- /dev/sdb should be USB drive

- you can double check device w/ fdisk -l 

- Docs: [USB flash installation medium - ArchWiki](https://wiki.archlinux.org/index.php/USB_flash_installation_media#In_GNU.2FLinux)

# **Initial Boot and Getting into New System**

- See Reference

- [Installation guide - ArchWiki](https://wiki.archlinux.org/index.php/Installation_guide)

- High level, bare bones

- [Installation guide - ArchWiki](https://wiki.archlinux.org/index.php/Beginners'_guide)

- More detailed, but lots of links

- [Arch Linux Install Guide - My Big Bad Wiki](http://www.cdavis.us/wiki/index.php/Arch_Linux_Install_Guide)

- A complete personal guide

- Get a network connection

- ip link to get device

- systemctl restart dhcpcd.service for hardline

- WiFi (uses iwctl)

- device list

- station [wlan0] scan

- station [wlan0] get-networks

- station [wlan0] connect [SSID]

- See: [Installation guide - ArchWiki](https://wiki.archlinux.org/title/installation_guide#Connect_to_the_internet)

- Make sure your clock is OK

- timedatectl set-ntp true 

- timedatectl status 

- Figure out your storage devices

- Blah blah blah: [Installation guide - ArchWiki](https://wiki.archlinux.org/index.php/Beginners'_guide#Prepare_the_storage_devices)

- lsblk -f 

- fdisk -l 

- cfdisk 

- Make File Systems and Mount

- Traditional swap + ext4 + swap

- mkfs.ext4 /dev/sda2 

- mkswap /dev/sda3 

- swapon /dev/sda3 

- mount /dev/sda2 /mnt 

- mkdir -p /mnt/boot 

- mkfs.fat -F32 /dev/sda1 (make sure partition type is set to EFI System in cfdisk)

- mount /dev/sda1 /mnt/boot 

- EFI partition

- Encrypted BTRFS + encrypted swap

- cfdisk to gpt and make volumes

- mkfs.vfat -F32 -n "EFI" /dev/nvme0n1p1

- mkswap -L swap /dev/nvem0n1p2

- cryptsetup luksFormat /dev/nvme0n1p3

`cryptsetup open /dev/nme0n1p3 btrfs`

`mkfs.btrfs -L "arch" /dev/mapper/btrfs`

`mount /dev/mapper/btrfs /mnt`

`mount /dev/mapper/btrfs /mnt`

`cd /mnt`

`   `

- See: 

- [How-To: Encrypted Btrfs install on Arch Linux](https://www.bassamsaeed.ca/posts/encrypted-btrfs-archlinux/)

- [dm-crypt/Device encryption - ArchWiki](https://wiki.archlinux.org/title/Dm-crypt/Device_encryption)

- [Installing Arch Linux with an encrypted btrfs root, with GPT and UEFI support · GitHub](https://gist.github.com/gutoandreollo/e12455886149a6c85a70)

- Make sure your arch key ring is up to date

- pacman -S

- pacman -S archlinux-keyring 

- Install the base system

- pacstrap -i /mnt base base-devel linux linux-firmware linux-headers amd-ucode Intel-ucode 

- Generate fstab (w/ UUID)

- genfstab -U /mnt > /mnt/etc/fstab 

- cat /mnt/etc/fstab 

- chroot

- arch-chroot /mnt /bin/bash

# **In New System** **(chroot)**

- Select a mirror

- pacman -S reflector rsync 

- [Reflector - ArchWiki](https://wiki.archlinux.org/index.php/Reflector)

- reflector --verbose --country 'United States' -l 200 -p http --sort rate --save /etc/pacman.d/mirrorlist 

- Update

- pacman -Syu 

- pacman -Sy fish vim 

- cd /usr/bin; rm vi; ln -s vim vi 

- Locale

- vi /etc/locale.gen and uncomment en_US.UTF-8 UTF-8 

- locale-gen 

- echo LANG=en_US.UTF-8 > /etc/locale.conf 

- Time

- ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime 

- hwclock --systohc --utc 

- Hostname

- echo '{$hostname}' > /etc/hostname  

- Root

- passwd 

- Boot Loader

- systemd-boot (gummiboot)

- bootctl —path=/boot install 

- vi /boot/loader/entries/arch.conf 

- title          Arch Linux

- linux          /vmlinuz-linux

- initrd         /initramfs-linux.img

- options        root=/dev/sda2 rw

- vi /boot/loader/loader.conf 

- timeout 3

- default arch

- Notes

- $esp = /boot if you’ve mounted things as I have (should be where the EFI folder is)

- you need to boot from the boot stick as UEFI I order for UEFI to work

- See also: [ArchWiki:Archive - ArchWiki](https://wiki.archlinux.org/index.php/Archboot)

- You could use grub but it’s more of a PITA

- GRUB UEFI - refuses to boot properly…

-  pacman -S dosfstools grub os-prober efibootmgr 

- grub-install —target=x86_64-efi —efi-directory=/boot —bootloader-id=grub —recheck 

-  grub-mkconfig -o /boot/grub/grub.cfg 

- efibootmgr -v 

- Network Setup

- Here’s a basic thing you *could* do:

- Wired on startup

- systemctl enable dhcpcd 

- Wireless

- pacman -S dialog 

- wifi-menu 

- To simply start up the network once

- ip link  to get your network devices

- ip link set {$interface_name} up  to bring it up

- dhcpcd {$interface_name}  to get a dhcp lease

- Lets save ourselves some trouble and set up NetworkManager now though (otherwise you will need to systemctl --type=service and systemctl disable other network services)

- pacman -S networkmanager 

- sudo systemctl enable NetworkManager 

- sudo systemctl start NetworkManager 

- Network Accessibility

- pacman -S openssh

- systemctl enable sshd

- systemctl start sshd

- pacman -S avahi nss-mdns 

- vi /etc/nsswitch.conf and append mdns to the hosts: line

- sudo systemctl enable avahi-daemon.service 

- sudo systemctl start avahi-daemon.service 

- Reference: [Avahi - ArchWiki](https://wiki.archlinux.org/index.php/Avahi)

- Install optional Packages

- Honestly, we can do most of the stuff we know we want or need now, or we can just reboot and do w/ it once we’re not in chroot (make a user of course)

- Reboot

- exit 

- umount -R /mnt 

- reboot

## **Create a Local User**

- Reference

- [Users and groups - ArchWiki](https://wiki.archlinux.org/index.php/Users_and_groups)

- useradd -m -G wheel -s /usr/bin/fish lhl 

- passwd lhl 

- visudo 

- uncomment %[wheel](https://notes.dropbox.com/?q=%23wheel) ALL=(ALL) ALL

## **Install pacaur for Package Management**

- makepkg won’t run as root so you need to make a local user first

- Reference

- See: [Arch Linux Install Guide - My Big Bad Wiki](http://www.cdavis.us/wiki/index.php/Arch_Linux_Install_Guide#Installing_from_AUR)

- https://aur.archlinux.org/packages/cower/

- [AUR (en) - pacaur](https://aur.archlinux.org/packages/pacaur/)

- Set up keys so packages will build

- gpg —list-keys 

- makes sure your current user has a gpg database

- echo ‘keyring /etc/pacman.d/gnupg/pubring.gpg’ >> ~/.gnupg/gpg.conf 

- Reference

- [[Solved] makepkg warning about unknown key / AUR Issues, Discussion &amp; PKGBUILD Requests / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?pid=1188316#p1188316)

- Get Packages (as user)

- sudo pacman -S git wget curl perl yajl expac bash-completion 

- cower

`wget https://aur.archlinux.org/cgit/aur.git/snapshot/cower.tar.gz`

`tar xvfz cower.tar.gz`

`cd cower`

`makepkg`

`sudo pacman -U cower-{$version}.pkg.tar.xz` 

- No longer needed but if you need to add keys…

- $ gpg --recv-key 1EB2638FF56C0C53

- gpg: key F56C0C53: public key "Dave Reisner <d@falconindy.com>" imported

- gpg: no ultimately trusted keys found

- gpg: Total number processed: 1

- gpg:               imported: 1

- makepkg requires /usr/bin/core_perl in the path

- bash export PATH=/usr/bin:/usr/local/bin:/usr/bin/core_perl 

- fish set PATH /usr/bin /usr/local/bin /usr/bin/core_perl 

- pacaur

`wget https://aur.archlinux.org/cgit/aur.git/snapshot/pacaur.tar.gz`

`tar xvfz pacaur.tar.gz`

`cd pacaur`

`makepkg`

`sudo pacman -U pacaur-{$version}.pkg.tar.xz` 

- We can now use pacaur instead of pacman to install both official arch and unofficial AUR packages.

## **NTFS Drive Mounting**

NTFS is the best choice for data drives as it is the only modern FS that has support on Linux, OSX, and Windows.

- pacaur -S ntfs-3g 

- NTFS doesn’t support POSIX permissions well for cross-platform mounts

- Will fail to mount rw if there’s leftover metadata or other issues, usually fixable by ntfsfix 

- Rather than adding to fstab, better to use a custom script for mounting which will try to run ntfsfix (called via rc.local systemd oneshot - see rc.local section)

- See also: [Don&#8217;t use ntfsfix in Linux, just turn off Fast Boot in Windows &laquo; Arch Linux](https://sudopacman.wordpress.com/2015/01/09/dont-use-ntfsfix-in-linux-just-turn-off-fast-boot-in-windows/)

- Reference: [NTFS-3G - ArchWiki](https://wiki.archlinux.org/index.php/NTFS-3G)

## **Other File Systems**

- pacaur -S btrfs-progs dosfstools exfat-utils f2fs-tools fuse-exfat gdisk gpart gparted ms-sys mtools nilfs-utils 
- Note Linux can only mount journaled HFS+ partitions as read-only

## **rc.local w/ systemd**

- Use: [rc.local in Arch Linux (systemd) | Some Notes on the Machines](http://notes.ponderworthy.com/rclocal-in-arch-linux-systemd)

- /etc/systemd/system/rc-local.service can't be symlink, doesn’t work, don't know why

- sudo systemctl enable rc-local.service 

- Make sure /etc/rc.local is an executable script (this can be a symlink)

- Alternatively: [AUR (en) - rc-local](https://aur.archlinux.org/packages/rc-local/)

## **NTP**

systemd-timesyncd might not work w/o systemd-networkd - this doesn’t necessarily play well with networkmanager 

- sudo timedatectl set-ntp true 

- sudo timedatectl status 

- Uncomment NTP in /etc/systemd/timesyncd.conf  if necessary

- Reference

- [systemd-timesyncd - ArchWiki](https://wiki.archlinux.org/index.php/Systemd-timesyncd)

- [Document that timedatectl set-ntp == systemctl {enable/disable} systemd-timesyncd.service · Issue #798 · systemd/systemd · GitHub](https://github.com/systemd/systemd/issues/798)

- [How to switch from Network Manager to systemd-networkd on Linux](http://xmodulo.com/switch-from-networkmanager-to-systemd-networkd.html)

- [systemd-networkd - ArchWiki](https://wiki.archlinux.org/index.php/systemd-networkd)

Alternative

- pacaur -S ntpdate
- sudo ntpdate -s time.nist.gov

## **CPU Drivers**

- Intel

- pacaur -S intel-ucode 

- AMD

- pacaur -S amd-ucode

- Grub

`# grub-mkconfig -o /boot/grub/grub.cfg`

- gummiboot

- Add initrd  /intel-ucode.img before other initrd in /boot/loader/entries/arch.conf

## **Power Management**

If laptop:

- pacaur -S ethtool lm_sensors lsb-release smartmontools tlp tp_smapi x86_energy_perf_policy 

- pacaur -S powertop 

- sudo systemctl enable tlp.service 

- sudo systemctl enable tlp-sleep.service 

- sudo tlp start 

- Stats

- 4.6W idle w/ Lenovo X250 (i7-5600 2.6GHz, 8GB RAM, 512GB SSD) @ 30% backlight, 5GHz Wifi (70/70 quality, -22dB)

- [mjg59 | Reducing power consumption on Haswell and Broadwell systems](https://mjg59.dreamwidth.org/34868.html)

- Wait for v4.2 kernel for better power? currently when idle, state is in pc6, 0% pc7

- powertune --auto-tune increases discharge rate for some reason, but worth testing

- Reference

- [TLP - ArchWiki](https://wiki.archlinux.org/index.php/TLP)

- [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management)

- https://www.reddit.com/r/thinkpad/comments/3gpmqc/tlppowertop_optimizations_and_suspend_to_ram_linux/# Arch Linux Install
  
  Personal Install Guide/Notes. May be useful for you if you are experienced w/ Linux
  
  # **Create a USB Boot Stick**
  
  - Download ISO
  
  - From: https://www.archlinux.org/download/
  
  - Directly: [Index of /archlinux/iso/latest/](https://mirrors.kernel.org/archlinux/iso/latest/)
  
  - Check Signature
  
  - gpg --verify archlinux-xxx.iso.sig archlinux-xxx.iso 
  
  - Write to USB stick
  
  - lsblk -l 
  
  - dd bs=4M if=archlinux.iso of=/dev/sdb && sync 
  
  - run as root
  
  - /dev/sdb should be USB drive
  
  - you can double check device w/ fdisk -l 
  
  - Docs: [USB flash installation medium - ArchWiki](https://wiki.archlinux.org/index.php/USB_flash_installation_media#In_GNU.2FLinux)
  
  ---
  
  # **Initial Boot and Getting into New System**
  
  - See Reference
  
  - [Installation guide - ArchWiki](https://wiki.archlinux.org/index.php/Installation_guide)
  
  - High level, bare bones
  
  - [Installation guide - ArchWiki](https://wiki.archlinux.org/index.php/Beginners'_guide)
  
  - More detailed, but lots of links
  
  - [Arch Linux Install Guide - My Big Bad Wiki](http://www.cdavis.us/wiki/index.php/Arch_Linux_Install_Guide)
  
  - A complete personal guide
  
  - Get a network connection
  
  - ip link to get device
  
  - systemctl restart dhcpcd.service for hardline
  
  - WiFi (uses iwctl)
  
  - device list
  
  - station [wlan0] scan
  
  - station [wlan0] get-networks
  
  - station [wlan0] connect [SSID]
  
  - See: [Installation guide - ArchWiki](https://wiki.archlinux.org/title/installation_guide#Connect_to_the_internet)
  
  - Make sure your clock is OK
  
  - timedatectl set-ntp true 
  
  - timedatectl status 
  
  - Figure out your storage devices
  
  - Blah blah blah: [Installation guide - ArchWiki](https://wiki.archlinux.org/index.php/Beginners'_guide#Prepare_the_storage_devices)
  
  - lsblk -f 
  
  - fdisk -l 
  
  - cfdisk 
  
  - Make File Systems and Mount
  
  - Traditional swap + ext4 + swap
  
  - mkfs.ext4 /dev/sda2 
  
  - mkswap /dev/sda3 
  
  - swapon /dev/sda3 
  
  - mount /dev/sda2 /mnt 
  
  - mkdir -p /mnt/boot 
  
  - mkfs.fat -F32 /dev/sda1 (make sure partition type is set to EFI System in cfdisk)
  
  - mount /dev/sda1 /mnt/boot 
  
  - EFI partition
  
  - Encrypted BTRFS + encrypted swap
  
  - cfdisk to gpt and make volumes
  
  - mkfs.vfat -F32 -n "EFI" /dev/nvme0n1p1
  
  - mkswap -L swap /dev/nvem0n1p2
  
  - cryptsetup luksFormat /dev/nvme0n1p3
  
  `cryptsetup open /dev/nme0n1p3 btrfs`
  
  `mkfs.btrfs -L "arch" /dev/mapper/btrfs`
  
  `mount /dev/mapper/btrfs /mnt`
  
  `mount /dev/mapper/btrfs /mnt`
  
  `cd /mnt`
  
  `   `
  
  - See: 
  
  - [How-To: Encrypted Btrfs install on Arch Linux](https://www.bassamsaeed.ca/posts/encrypted-btrfs-archlinux/)
  
  - [dm-crypt/Device encryption - ArchWiki](https://wiki.archlinux.org/title/Dm-crypt/Device_encryption)
  
  - [Installing Arch Linux with an encrypted btrfs root, with GPT and UEFI support · GitHub](https://gist.github.com/gutoandreollo/e12455886149a6c85a70)
  
  - Make sure your arch key ring is up to date
  
  - pacman -S
  
  - pacman -S archlinux-keyring 
  
  - Install the base system
  
  - pacstrap -i /mnt base base-devel linux linux-firmware linux-headers amd-ucode Intel-ucode 
  
  - Generate fstab (w/ UUID)
  
  - genfstab -U /mnt > /mnt/etc/fstab 
  
  - cat /mnt/etc/fstab 
  
  - chroot
  
  - arch-chroot /mnt /bin/bash 
  
  # **In New System** **(chroot)**
  
  - Select a mirror
  
  - pacman -S reflector rsync 
  
  - [Reflector - ArchWiki](https://wiki.archlinux.org/index.php/Reflector)
  
  - reflector --verbose --country 'United States' -l 200 -p http --sort rate --save /etc/pacman.d/mirrorlist 
  
  - Update
  
  - pacman -Syu 
  
  - pacman -Sy fish vim 
  
  - cd /usr/bin; rm vi; ln -s vim vi 
  
  - Locale
  
  - vi /etc/locale.gen and uncomment en_US.UTF-8 UTF-8 
  
  - locale-gen 
  
  - echo LANG=en_US.UTF-8 > /etc/locale.conf 
  
  - Time
  
  - ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime 
  
  - hwclock --systohc --utc 
  
  - Hostname
  
  - echo '{$hostname}' > /etc/hostname  
  
  - Root
  
  - passwd 
  
  - Boot Loader
  
  - systemd-boot (gummiboot)
  
  - bootctl —path=/boot install 
  
  - vi /boot/loader/entries/arch.conf 
  
  - title          Arch Linux
  
  - linux          /vmlinuz-linux
  
  - initrd         /initramfs-linux.img
  
  - options        root=/dev/sda2 rw
  
  - vi /boot/loader/loader.conf 
  
  - timeout 3
  
  - default arch
  
  - Notes
  
  - $esp = /boot if you’ve mounted things as I have (should be where the EFI folder is)
  
  - you need to boot from the boot stick as UEFI I order for UEFI to work
  
  - See also: [ArchWiki:Archive - ArchWiki](https://wiki.archlinux.org/index.php/Archboot)
  
  - You could use grub but it’s more of a PITA
  
  - GRUB UEFI - refuses to boot properly…
  
  -  pacman -S dosfstools grub os-prober efibootmgr 
  
  - grub-install —target=x86_64-efi —efi-directory=/boot —bootloader-id=grub —recheck 
  
  -  grub-mkconfig -o /boot/grub/grub.cfg 
  
  - efibootmgr -v 
  
  - Network Setup
  
  - Here’s a basic thing you *could* do:
  
  - Wired on startup
  
  - systemctl enable dhcpcd 
  
  - Wireless
  
  - pacman -S dialog 
  
  - wifi-menu 
  
  - To simply start up the network once
  
  - ip link  to get your network devices
  
  - ip link set {$interface_name} up  to bring it up
  
  - dhcpcd {$interface_name}  to get a dhcp lease
  
  - Lets save ourselves some trouble and set up NetworkManager now though (otherwise you will need to systemctl --type=service and systemctl disable other network services)
  
  - pacman -S networkmanager 
  
  - sudo systemctl enable NetworkManager 
  
  - sudo systemctl start NetworkManager 
  
  - Network Accessibility
  
  - pacman -S openssh
  
  - systemctl enable sshd
  
  - systemctl start sshd
  
  - pacman -S avahi nss-mdns 
  
  - vi /etc/nsswitch.conf and append mdns to the hosts: line
  
  - sudo systemctl enable avahi-daemon.service 
  
  - sudo systemctl start avahi-daemon.service 
  
  - Reference: [Avahi - ArchWiki](https://wiki.archlinux.org/index.php/Avahi)
  
  - Install optional Packages
  
  - Honestly, we can do most of the stuff we know we want or need now, or we can just reboot and do w/ it once we’re not in chroot (make a user of course)
  
  - Reboot
  
  - exit 
  
  - umount -R /mnt 
  
  - reboot 
  
  ---
  
  ## **Create a Local User**
  
  - Reference
  
  - [Users and groups - ArchWiki](https://wiki.archlinux.org/index.php/Users_and_groups)
  
  - useradd -m -G wheel -s /usr/bin/fish lhl 
  
  - passwd lhl 
  
  - visudo 
  
  - uncomment %[wheel](https://notes.dropbox.com/?q=%23wheel) ALL=(ALL) ALL 
  
  ## **Install pacaur for Package Management**
  
  - makepkg won’t run as root so you need to make a local user first
  
  - Reference
  
  - See: [Arch Linux Install Guide - My Big Bad Wiki](http://www.cdavis.us/wiki/index.php/Arch_Linux_Install_Guide#Installing_from_AUR)
  
  - https://aur.archlinux.org/packages/cower/
  
  - [AUR (en) - pacaur](https://aur.archlinux.org/packages/pacaur/)
  
  - Set up keys so packages will build
  
  - gpg —list-keys 
  
  - makes sure your current user has a gpg database
  
  - echo ‘keyring /etc/pacman.d/gnupg/pubring.gpg’ >> ~/.gnupg/gpg.conf 
  
  - Reference
  
  - [[Solved] makepkg warning about unknown key / AUR Issues, Discussion &amp; PKGBUILD Requests / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?pid=1188316#p1188316)
  
  - Get Packages (as user)
  
  - sudo pacman -S git wget curl perl yajl expac bash-completion 
  
  - cower
  
  `wget https://aur.archlinux.org/cgit/aur.git/snapshot/cower.tar.gz`
  
  `tar xvfz cower.tar.gz`
  
  `cd cower`
  
  `makepkg`
  
  `sudo pacman -U cower-{$version}.pkg.tar.xz` 
  
  - No longer needed but if you need to add keys…
  
  - $ gpg --recv-key 1EB2638FF56C0C53
  
  - gpg: key F56C0C53: public key "Dave Reisner <d@falconindy.com>" imported
  
  - gpg: no ultimately trusted keys found
  
  - gpg: Total number processed: 1
  
  - gpg:               imported: 1
  
  - makepkg requires /usr/bin/core_perl in the path
  
  - bash export PATH=/usr/bin:/usr/local/bin:/usr/bin/core_perl 
  
  - fish set PATH /usr/bin /usr/local/bin /usr/bin/core_perl 
  
  - pacaur
  
  `wget https://aur.archlinux.org/cgit/aur.git/snapshot/pacaur.tar.gz`
  
  `tar xvfz pacaur.tar.gz`
  
  `cd pacaur`
  
  `makepkg`
  
  `sudo pacman -U pacaur-{$version}.pkg.tar.xz` 
  
  - We can now use pacaur instead of pacman to install both official arch and unofficial AUR packages.
  
  ## **NTFS Drive Mounting**
  
  NTFS is the best choice for data drives as it is the only modern FS that has support on Linux, OSX, and Windows.
  
  - pacaur -S ntfs-3g 
  
  - NTFS doesn’t support POSIX permissions well for cross-platform mounts
  
  - Will fail to mount rw if there’s leftover metadata or other issues, usually fixable by ntfsfix 
  
  - Rather than adding to fstab, better to use a custom script for mounting which will try to run ntfsfix (called via rc.local systemd oneshot - see rc.local section)
  
  - See also: [Don&#8217;t use ntfsfix in Linux, just turn off Fast Boot in Windows &laquo; Arch Linux](https://sudopacman.wordpress.com/2015/01/09/dont-use-ntfsfix-in-linux-just-turn-off-fast-boot-in-windows/)
  
  - Reference: [NTFS-3G - ArchWiki](https://wiki.archlinux.org/index.php/NTFS-3G)
  
  ## **Other File Systems**
  
  - pacaur -S btrfs-progs dosfstools exfat-utils f2fs-tools fuse-exfat gdisk gpart gparted ms-sys mtools nilfs-utils 
  - Note Linux can only mount journaled HFS+ partitions as read-only
  
  ## **rc.local w/ systemd**
  
  - Use: [rc.local in Arch Linux (systemd) | Some Notes on the Machines](http://notes.ponderworthy.com/rclocal-in-arch-linux-systemd)
  
  - /etc/systemd/system/rc-local.service can't be symlink, doesn’t work, don't know why
  
  - sudo systemctl enable rc-local.service 
  
  - Make sure /etc/rc.local is an executable script (this can be a symlink)
  
  - Alternatively: [AUR (en) - rc-local](https://aur.archlinux.org/packages/rc-local/)
  
  ## **NTP**
  
  systemd-timesyncd might not work w/o systemd-networkd - this doesn’t necessarily play well with networkmanager 
  
  - sudo timedatectl set-ntp true 
  
  - sudo timedatectl status 
  
  - Uncomment NTP in /etc/systemd/timesyncd.conf  if necessary
  
  - Reference
  
  - [systemd-timesyncd - ArchWiki](https://wiki.archlinux.org/index.php/Systemd-timesyncd)
  
  - [Document that timedatectl set-ntp == systemctl {enable/disable} systemd-timesyncd.service · Issue #798 · systemd/systemd · GitHub](https://github.com/systemd/systemd/issues/798)
  
  - http://xmodulo.com/switch-from-networkmanager-to-systemd-networkd.html
  
  - [systemd-networkd - ArchWiki](https://wiki.archlinux.org/index.php/systemd-networkd)
  
  Alternative
  
  - pacaur -S ntpdate
  - sudo ntpdate -s time.nist.gov
  
  ## **CPU Drivers**
  
  - Intel
  
  - pacaur -S intel-ucode 
  
  - AMD
  
  - pacaur -S amd-ucode
  
  - Grub
  
  `# grub-mkconfig -o /boot/grub/grub.cfg`
  
  - gummiboot
  
  - Add initrd  /intel-ucode.img before other initrd in /boot/loader/entries/arch.conf 
  
  ## **Power Management**
  
  If laptop:
  
  - pacaur -S ethtool lm_sensors lsb-release smartmontools tlp tp_smapi x86_energy_perf_policy 
  
  - pacaur -S powertop 
  
  - sudo systemctl enable tlp.service 
  
  - sudo systemctl enable tlp-sleep.service 
  
  - sudo tlp start 
  
  - Stats
  
  - 4.6W idle w/ Lenovo X250 (i7-5600 2.6GHz, 8GB RAM, 512GB SSD) @ 30% backlight, 5GHz Wifi (70/70 quality, -22dB)
  
  - [mjg59 | Reducing power consumption on Haswell and Broadwell systems](https://mjg59.dreamwidth.org/34868.html)
  
  - Wait for v4.2 kernel for better power? currently when idle, state is in pc6, 0% pc7
  
  - powertune --auto-tune increases discharge rate for some reason, but worth testing
  
  - Reference
  
  - [TLP - ArchWiki](https://wiki.archlinux.org/index.php/TLP)
  
  - [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management)
  
  - https://www.reddit.com/r/thinkpad/comments/3gpmqc/tlppowertop_optimizations_and_suspend_to_ram_linux/
  
  ## **Wifi Drivers**
  
  If you have weird hardware, this may be an issue…
  
  - Reference
  
  - [Network configuration/Wireless - ArchWiki](https://wiki.archlinux.org/index.php/Wireless_network_configuration)
  
  - [Broadcom wireless - ArchWiki](https://wiki.archlinux.org/index.php/Broadcom_wireless)
  
  - Find out what HW you have
  
  - lspci -k for PCI, or for USB lsusb -v 
  
  - Broadcom
  
  - While there are open source drives, broadcom-wl (restricted) is supposedly the most stable. You will need to wait until setting up pacaur to install those (dkms version makes kernel upgrades less likely to break things) 
  
  - pacaur -S broadcom-wl-dkms 
  
  - If you don’t have wired ethernet or a USB wireless interface you will need to use the offline installation instructions:
  
  - [Broadcom wireless - ArchWiki](https://wiki.archlinux.org/index.php/Broadcom_wireless)
  
  - modprobe wl 
  
  - Realtek
  
  - Some Realtek drivers should be in the mainline kernel. If not
  
  - pacaur -S dkms linux-headers 
  
  - Search for appropriate drivers [AUR (en) - Packages](https://aur.archlinux.org/packages/?O=0&SeB=nd&K=realtek&outdated=&SB=n&SO=a&PP=50&do_Search=Go)
  
  - Kernel Upgrades
  
  - Regular
  
  - pacaur -S broadcom-wl 
  
  - sudo modprobe wl 
  
  - DKMS
  
  - While dkms is listed as less likely to break things, this hasn’t been the case for me. If you upgrade the kernel, you will probably want to pacuar -R broadcom-wl-dkms and pacaur -S broadcom-wl-dkms to reinstall before rebooting
  
  - If not you probably can do the following:
  
  -  dkms status 
  
  - sudo dkms remove broadcom-wl/6.30.233.271 --all 
  
  - this should be whatever version is listed
  
  -  sudo dkms build broadcom-wl/6.30.233.271 
  
  -  sudo dkms install broadcom-wl/6.30.233.271 
  
  - sudo systemctl restart dkms.service 
  
  - modprobe wl 
  
  - If this doesn’t work a reboot might help
  
  - If that doesn’t work, you’re going to need to want to either remove/install broadcom-wl-dkms from a hard line or copy the package over sneakernet. Terrible I know. 
  
  ## **Video Card Drivers**
  
  -  lspci | grep VGA 
  
  - Intel
  
  - pacaur -S xf86-video-intel 
  
  - Nvidia
  
  - pacaur -S nvidia nvidia-libgl nvidia-settings nvidia-utils cuda  
  
  - Reference: [NVIDIA - ArchWiki](https://wiki.archlinux.org/index.php/NVIDIA)
  
  - AMD
  
  - pacaur -S amdgpu-pro 
  
  - yay -S xf86-video-amdgpu
  
  - OpenCL stuff
  
  - pacaur -S opencl-headers ocl-icd opencl-amd amdapp-sdk 
  
  - You may need to pacaur -Se amdapp-sdk and fix a dangling symlink: [Remove dangling symlink before operating on it · cviebig/arch-aur-amdapp-sdk@97fde4b · GitHub](https://github.com/cviebig/arch-aur-amdapp-sdk/commit/97fde4b432ff2bdda186da4d81bc24a2241111a9)
  
  - Reference
  
  - [AMDGPU - ArchWiki](https://wiki.archlinux.org/index.php/AMDGPU)
  
  ## **Basic Apps**
  
  - pacaur -Syu 
  
  - pacaur -S cpio lbzip2 links lsof lzop mlocate net-tools openssh p7zip rsync sift the_silver_searcher time unace unrar unzip wireless_tools xz zip 
  
  - pacaur -S bind-tools 
  
  - pacaur -S python2 python2-setuptools 
  
  - sudo easy_install-2.7 pip 
  
  - pacaur -S python python-setuptools 
  
  - sudo easy_install pip 
  
  - CLI niceness
  
  - pacaur -S fish 
  
  - chsh -s /usr/bin/fish 
  
  - pacaur -S byobu 
  
  - sudo pip install powerline-status psutil 
  
  - pacaur -S python-pygit2 
  
  - mdns
  
  - pacaur -S avahi nss-mdns 
  
  - vi /etc/nsswitch.conf and append mdns to the hosts: line
  
  - sudo systemctl enable avahi-daemon.service 
  
  - sudo systemctl start avahi-daemon.service 
  
  - Reference: [Avahi - ArchWiki](https://wiki.archlinux.org/index.php/Avahi)
  
  - Arch feedback
  
  - pacaur -S pkgstats 
  
  ## **Monitoring Tools**
  
  - pacaur -S dstat htop nmon 
  
  - pacaur -S bmon iftop nbwmon nethogs nload slurm vnstat wavemon 
  
  - [vnStat - ArchWiki](https://wiki.archlinux.org/index.php/VnStat)
  
  - pacaur -S baobab 
  
  - sudo pip install glances 
  
  ## **XWindows**
  
  - pacaur -S xorg xorg-server xorg-server-utils xorg-server-xephyr 
  
  - sudo nvidia-xconfig 
  
  - Be sure to add     Option         "NoLogo" to the /etc/X11/xorg.conf if you don't want the logo to flash w/ an Nvidia card
  
  - [NVIDIA - ArchWiki](https://wiki.archlinux.org/index.php/NVIDIA#Minimal_configuration)
  
  ## **LightDM**
  
  - pacaur -S lightdm lightdm-gtk-greeter accountsservice 
  - systemctl enable lightdm.service 
  
  ## **GUI**
  
  - WM & Friends
  
  - pacaur -S compton gnome-keyring gsimplecal hsetroot openbox network-manager-applet scrot tint2 
  
  - Fonts (infinality-bundle)
  
  - infanility is dead. here’s how to remove it:
  
  - [A set of instructions on how to fix the harfbuzz + Infinality issue and restoring good-looking, Infinality-like font rendering. · GitHub](https://gist.github.com/cryzed/e002e7057435f02cc7894b9e748c5671)
  
  `pacaur -S cairo`
  
  `pacaur -S fontconfig`
  
  `pacaur -S pkgbrowser`
  
  `pacaur -Rns ibfonts-meta-extended`
  
  `pacaur -S gsfonts`
  
  `pacaur -S ttf-dejavu`
  
  `pacaur -S cantarell-fonts`
  
  `pacaur -S tt-droid`
  
  `pacaur -S ttf-liberation`
  
  `# Remove/replace rest of the fonts`
  
  `pacaur -S fonts-meta-extended-lt`
  
  `ln -s /etc/fonts/conf.avail/11-lcdfilter-default.conf /etc/fonts/conf.d`
  
  `ln -s /etc/fonts/conf.avail/10-sub-pixel-rgb.conf /etc/fonts/conf.d`
  
  - Powerline Fonts
  
  - git clone https://github.com/powerline/fonts.git 
  
  - cd fonts; ./install.sh; cd ..; rm -rf fonts 
  
  - Terminal
  
  - pacaur -S rxvt-unicode termite 
  
  - See also: [Switching from urxvt to termite &#8211; random($foo)](https://randomfoo.net/2018/06/30/switching-from-urxvt-to-termite)
  
  - File Manager (including iOS + Android support)
  
  - pacaur -S gvfs gvfs-afc gvfs-gphoto2 gvfs-mtp mtpfs thunar thunar-volman thunar-archive-plugin thunar-media-tags-plugin tumbler usbmuxd xarchiver 
  
  - Clipboard Manager
  
  - pacaur -S copyq clipit 
  
  - Notifications
  
  - pacaur -S dunst 
  
  - Launcher
  
  - pacaur -S bc pastebinit albert 
  
  -  Search (recoll may be better, will test if it ever becomes a need/problem)
  
  - pacaur -S tracker 
  
  - tracker daemon -s 
  
  - tracker status 
  
  - tracker-needle for search gui
  
  - pacaur -S ripgrep
  
  - Sound
  
  - pacaur -S alsa-utils pulseaudio pulseaudio-alsa pavucontrol pnmixer 
  
  ## **Browsers**
  
  - Chromium
  
  - pacuar -S chromium 
  
  - Google Chrome
  
  - pacaur -S google-chrome 
  
  - pacaur -S google-chrome-beta 
  
  - Firefox
  
  - pacaur -S firefox 
  
  - Firefox Developer (use Firefox dependencies)
  
  - the AUR is broken and we want regular updates anyway
  
  `wget https://download.mozilla.org/?product=firefox-devedition-latest-ssl&os=linux64&lang=en-US`
  
  - see also: https://download-installer.cdn.mozilla.net/pub/firefox/nightly/latest-mozilla-aurora/
  
  - tar xvfj firefox-{$version}.en-US.linux-x86_64.tar.bz2 
  
  - sudo mv firefox /opt/firefox-developer 
  
  -  sudo ln -s /opt/firefox-developer/firefox /usr/bin/firefox-developer 
  
  - Flash for Firefox
  
  - pacaur -S freshplayerplugin-git 
  
  - Chek version: http://www.adobe.com/software/flash/about/
  
  - H.264 for Firefox
  
  - pacaur -S gstreamer gst-libav gst-plugins-base gst-plugins-good gst-plugins-ugly 
  
  - about:config
  
  - media.gstreamer.enabled=true
  
  - media.mediasource.enabled=true
  
  - media.mediasource.mp4.enabled=true
  
  - media.mediasource.webm.enabled=true
  
  - Check support: https://www.youtube.com/html5
  
  - Firefox Developer Edition has issues w/ H.264
  
  - Google Talk
  
  - pacuar -S google-talkplugin 
  
  - Set Default Browser
  
  - xdg-settings set default-web-browser google-chrome-beta.desktop 
  
  - Settings are in ~/.config/mimeapps.list 
  
  - You can debug via:
  
  -  bash -x xdg-open http://www.google.com 
  
  - See [Default applications - ArchWiki](https://wiki.archlinux.org/index.php/Default_applications)
  
  ## **Development**
  
  - General
  
  - pacaur -S gvim 
  
  - make sure .vimrc is installed (see config)
  
  - git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim 
  
  - vim +PluginInstall +qall 
  
  - pacaur -S npm 
  
  - sudo npm install http-server -g 
  
  - pacaur -S racket 
  
  - sudo pip install httpie 
  
  - sudo pip install ipython[notebook] 
  
  - Lensley
  
  - sudo easy_install-2.7 pip 
  
  - sudo pip2 install envoy ll-xist==3.25 pycurl pyserial python-memcached 
  
  - pacaur -S imagemagick openjpeg2 
  
  - pacaur -S mysql-workbench 
  
  - VR
  
  - pacaur -S unity-editor 
  
  - pacaur -S osvr-core-git osvr-libfunctionality-git osvr-oculus-rift-git osvr-steamvr-git osvr-tracker-viewer-git 
  
  - ARM
  
  - pacaur -S debootstrap qemu-user-static binfmt-support 
  
  ## **WINE/1Password**
  
  - uncomment [multilib] in /etc/pacman.conf
  
  - pacaur -Syu 
  
  - pacaur -S wine winetricks lib32-alsa-lib lib32-alsa-plugins lib32-mpg123 lib32-libpulse lib32-gnutls samba 
  
  - winetricks allfonts 
  
  - wine 1Password-4.6.0.585.exe 
  
  - where 1Password... is the installer
  
  - To run 1Password
  
  - wine 'C:\Program Files (x86)\1Password 4\1Password.exe' 
  
  - see ~/.local/share/applications/wine/Programs/1Password/1Password 4.desktop 
  
  - Browser plugin
  
  - Disable signature validation in 1Password > Help > Advanced
  
  - [https://support.1password.com/code-signature/](https://support.1password.com/invalid-code-signature-win/)
  
  - Install as Normal (ie via Extension Stores)
  
  - To autostart 1Password Helper
  
  - Add to .config/openbox/autostart 
  
  - wine 'C:\Program Files (x86)\1Password 4\Agile1pAgent.exe' 
  
  - See also:
  
  - https://gist.github.com/matchy2/7c3c3eb82c5056d0fd59 
  
  - Protocol
  
  - https://discussions.agilebits.com/discussion/2936/chrome-extension-on-linux/p2
  
  - [1Password and Wine, safety? — 1Password Support Community](https://discussions.agilebits.com/discussion/38328/1password-and-wine-safety)
  
  - [Blog | 1Password](https://blog.agilebits.com/2015/06/17/1password-inter-process-communication-discussion/)
  
  - http://niels.kobschaetzki.net/blog/2014/07/10/1password-4-in-linux/
  
  - [New Product Request: 1Password for Linux [In Progress] - Page 9 — 1Password Support Community](https://discussions.agilebits.com/discussion/2846/new-product-request-1password-for-linux/p9)
  
  ## **Multimedia**
  
  - Images
  
  - pacaur -S eog gthumb qiv 
  
  - pacaur -S evince mcomix 
  
  - pacaur -S gimp
  
  - pacaur  -S okular
  
  - Music
  
  - pacaur -S clamz moc-svn mopidy mopidy-spotify spotify 
  
  - Spotify may have issues w/ the AUR (2017-04-25)
  
  `gpg --recv-keys --keyserver hkp://pgp.mit.edu D9C4D26D0E604491`
  
  `gpg --recv-keys --keyserver hkp://pgp.mit.edu 5CC908FDB71E12C2`
  
  `pacaur -S libopenssl-1.0-compat libcurl-openssl-1.0`
  
  `cd ~/.cache/pacaur/spotify`
  
  `git clean -fdx`
  
  `git pull origin # cheers agm28011997`
  
  `git checkout 226c803`
  
  - Reference:
  
  - https://aur.archlinux.org/packages/spotify/
  
  - Video
  
  - pacaur -S atomicparsley ffmpeg rtmpdump gnome-vfs gst-libav gst-plugins-bad gst-plugins-good libva-vdpau-driver libmtp lua-socket mpv vlc youtube-dl 
  
  - new versions of vlc may segfault w/o intel-ucode update
  
  ## **Slack**
  
  - pacaur -S slack-desktop 
  
  ## **Dropbox**
  
  - pacaur -S dropbox dropbox-cli thunar-dropbox 
  
  - Reference[:](https://wiki.archlinux.org/index.php/Dropbox) [Dropbox - ArchWiki](https://wiki.archlinux.org/index.php/Dropbox)
  
  - MAX file watches
  
  - echo fs.inotify.max_user_watches=100000 | sudo tee -a /etc/sysctl.conf; sudo sysctl -p 
  
  ## **Android Development**
  
  - Install
  
  - vi /etc/pacman.conf and enable [multilib] and [multilib-testing] 
  
  - pacaur -S android-sdk android-sdk-platform-tools android-sdk-build-tools android-studio android-udev 
  
  - infinality bundles preferred but maybe not available?
  
  - Permissions for sdk manager updates
  
  - sudo chown -R :lhl /opt/android-sdk 
  
  - sudo chmod -R g+w /opt/android-sdk 
  
  - Fix Fonts
  
  - sudo vi /opt/android-studio/bin/studio64.vmoptions 
  
  - -Dawt.useSystemAAFontSettings=on 
  
  - Reference: [Android - ArchWiki](https://wiki.archlinux.org/index.php/Android)
  
  ## **Steam**
  
  - pacaur -S steam 
  - requires multilib
  
  ## **Bluetooth**
  
  - pacaur -S bluez bluez-firmware bluez-libs bluez-utils pulseaudio-alsa pulseaudio-bluetooth 
  
  - pacaur -S blueman 
  
  - Notes
  
  - depending on your tlp settings, you may need to rfkill list and rfkill unblock bluetooth to enable Bluetooth. You can change settings in /etc/default/tlp 
  
  - Once bluetooth is enabled, blueman-applet works great for searching, pairing, and setting up devices as an audio sink.
  
  - See: http://askubuntu.com/questions/180744/how-to-enable-hard-blocked-bluetooth-in-thinkpad-edge-320
  
  - Reference
  
  - [Bluetooth - ArchWiki](https://wiki.archlinux.org/index.php/Bluetooth)
  
  - [Bluetooth headset - ArchWiki](https://wiki.archlinux.org/index.php/Bluetooth_headset)
  
  - [Blueman - ArchWiki](https://wiki.archlinux.org/index.php/Blueman)
  
  - [name change in progress: Bluetooth headphones and Arch Linux: the endless battle](http://vlsd.blogspot.com/2013/11/bluetooth-headphones-and-arch-linux.html)
  
  - Autostart (on boot)
  
  - [Bluetooth - ArchWiki](https://wiki.archlinux.org/index.php/Bluetooth#Auto_power-on_after_boot)
  
  - For advanced BT audio support use pulseaudio-modules-bt-git
  
  - https://aur.archlinux.org/packages/pulseaudio-modules-bt-git/
  
  - [GitHub - EHfive/pulseaudio-modules-bt: [Deprecated, see https://github.com/EHfive/pulseaudio-modules-bt/issues/154] Adds Sony LDAC, aptX, aptX HD, AAC codecs (A2DP Audio) support to PulseAudio on Linux](https://github.com/EHfive/pulseaudio-modules-bt)
  
  - https://bytee.net/blog/sony-mdr-1000x-on-linux
  
  - [Better Bluetooth sound quality on Linux | Brno hat](https://eischmann.wordpress.com/2019/02/11/better-bluetooth-sound-quality-on-linux/)
  
  Sony MDR-1000XM3 Setup
  
  `## Requires pulseaudio-modules-bt-git (w/ libldac)`
  
  `# echo 'load-module module-bluetooth-discover a2dp_config="ldac_eqmid=hq"' >> /etc/pulse/default.pa`
  
  `# echo 'load-module module-bluez5-discover a2dp_config="ldac_eqmid=sq"' >> /etc/pulse/default.pa`
  
  `$ pulseaudio -k; pulseaudio --start`
  
  `   `
  
  `# Reconnect w/ blueman or bluetoothctl`
  
  `   `
  
  `$ pactl list sinks | grep -e bluez -e a2dp_codec`
  
          `Name: bluez_sink.XX_XX_XX_XX_XX_XX.a2dp_sink`
  
          `Driver: module-bluez5-device.c`
  
          `Monitor Source: bluez_sink.XX_XX_XX_XX_XX_XX.a2dp_sink.monitor`
  
                  `bluetooth.a2dp_codec = "LDAC"`
  
                  `device.api = "bluez"`
  
                  `bluez.path = "/org/bluez/hci0/dev_XX_XX_XX_XX_XX_XX"`
  
                  `bluez.class = "0x240404"`
  
                  `bluez.alias = "WH-1000XM3"`
  
  ## Fonts
  
  `pacaur -S all-repository-fonts`
  
  `pacaur -S nerd-fonts-git`
  
  See also: https://aur.archlinux.org/packages/ttf-google-fonts-git/
  
  (updated too often to install)
  
  [GitHub - ryanoasis/nerd-fonts: Iconic font aggregator, collection, &amp; patcher. 3,600+ icons, 50+ patched fonts: Hack, Source Code Pro, more. Glyph collections: Font Awesome, Material Design Icons, Octicons, &amp; more](https://github.com/ryanoasis/nerd-fonts)
  
  ## Printing
  
  `pacaur -S cups cups-pdf`
  
  `systemctl enable org.cups.cupsd`
  
  `systemctl start org.cups.cupsd`
  
  `   `
  
  `### Add user to sys to be able to lpinfo as user (vigr, vigr -s)`
  
  `   `
  
  `# https://willhaley.com/blog/printing-in-arch-linux/`
  
  `# https://wiki.archlinux.org/index.php/CUPS/Troubleshooting#Bad_permissions`
  
  `/etc/udev/rules.d/10-dymo.rules`
  
  `SUBSYSTEMS=="usb", ATTRS{idVendor}=="0922", ATTRS{idProduct}=="1001", MODE="0664", GROUP="lp", OWNER="lhl"`
  
  `udevadm control --reload-rules`
  
  `# replug device`
  
  `# to check lsusb to get device bus etc, the ls -l /dev/bus/usb/[bus] to make sure permissions are correct`
  
  ## Electron Apps
  
  **Dropbox Paper**
  
  Papyrus
  
  **Wunderlist**
  
  Wunderlistux
  
  [GitHub - edipox/wunderlistux: An electron wrapper for wunderlist made with for Linux (specially for elementary OS)](https://github.com/edipox/wunderlistux)
  
  - Run installer script (be sure to review it yourself)
  
  `cd /usr/local/bin`
  
  `sudo ln -s /opt/wunderlistux/Wunderlistux`
  
  **Facebook Messenger**
  
  Messenger for Desktop
  
  [GitHub - aluxian/Messenger-for-Desktop: This is not an official Facebook product, and is not affiliated with, or sponsored or endorsed by, Facebook.](https://github.com/aluxian/Messenger-for-Desktop)
  
  Caprine
  
  [GitHub - sindresorhus/caprine: Elegant Facebook Messenger desktop app](https://github.com/sindresorhus/caprine)
  
  **Evernote**
  
  Whatever
  
  [GitHub - sbrshk/whatever: An unofficial Evernote desktop client for Linux](https://github.com/CellarD0-0r/whatever)
  
  ## **Config**
  
  - Setup .ssh keys
  
  - Clone private dotfiles repo
  
  - Checkout onto home/local volume in case /data doesn’t mount
  
  - Symlink config
  
  - mv .config .config.local 
  
  - ln -s dotfiles/common/config .config 
  
  # Maintenance
  
  ## wifi
  
  breaks w/ every kernel update
  
  `pacaur -S broadcom-wl` 
  
  `sudo modprobe wl`
  
  ## ncurses5-compat-libs
  
  if you have verification issues
  
  https://aur.archlinux.org/packages/ncurses5-compat-libs/
  
  `gpg --keyserver pgp.mit.edu --recv-keys F7E48EDB`
  
  Compton not working
  
  - glx issue, check w/ glxinfo | grep OpenGL to see what’s up
  - no glx, bwaa, is it the nvidia drivers?
  - try nvidia-beta nvidia-libgl-beta 
  - yep, that fixed it, isn’t that a bitch?
  
  ---
  
  # **TODO**
  
  - Clipboard Manager - function like ClipMenu
  
  - Clipit is not as nice as [ClipMenu for OS X](http://ClipMenu for OS X). [GPaste](https://github.com/Keruspe/GPaste) looks good but requires a bajillion packages (and then the AUR fails to build).
  
  - gpaste
  
  - pacaur -S gobject-introspection 
  
  - pacaur -S gpaste-git 
  
  - SSB
  
  - Make it easy to launch executables
  
  - Better work on the favicon.ico
  
  - Sound
  
  - Smartly adjust volume and output (headphone, speaker, bluetooth speaker)
  
  ---
  
  ​
  
  # **Extra Ref/WIP**
  
  ip link set enp0s25 up
  
  ip addr add 192.168.2.2/24 broadcast 192.168.2.255 dev enp0s25
  
  ip route add default via 192.168.2.1
  
  DNS
  
  [Domain name resolution - ArchWiki](https://wiki.archlinux.org/index.php/Resolv.conf)
  
  echo 'nameserver 8.8.8.8' >> /etc/resolve.conf
  
  **1Password**
  
  - 1Password Anywhere
  
  - put into rc.local:
  
  - /usr/bin/http-server -p 8000 /data/Dropbox/1Password.agilekeychain & 
  
  - vs keepass [url next</title><path fill="currentColor" d="M17 32.153l-2.121-2.122 12.15-12.15h-6.847v-3.002h11.97v11.97h-3.001v-6.847z" fill-rule="evenodd"></path></symbol><symbol viewbox="0 0 48 48" id="i-ban" xmlns="http://www.w3.org/2000/svg"><path d="M24 4C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm0 36c-8.84 0-16-7.16-16-16 0-3.7 1.27-7.09 3.37-9.8L33.8 36.63C31.09 38.73 27.7 40 24 40zm12.63-6.2L14.2 11.37C16.91 9.27 20.3 8 24 8c8.84 0 16 7.16 16 16 0 3.7-1.27 7.09-3.37 9.8z"></path></symbol><symbol viewbox="0 0 48 48" id="i-bell" xmlns="http://www.w3.org/2000/svg"><path d="M24 42a3 3 0 0 0 3-3h-6a3 3 0 0 0 3 3zm9.75-9v-8.25c0-4.613-3.203-8.46-7.5-9.48v-1.02A2.247 2.247 0 0 0 24 12a2.247 2.247 0 0 0-2.25 2.25v1.02c-4.298 1.02-7.5 4.867-7.5 9.48V33l-3 3v1.5h25.5V36l-3-3z"></path></symbol><symbol viewbox="0 0 48 48" id="i-calendar" xmlns="http://www.w3.org/2000/svg"><g fill="none" fill-rule="evenodd"><path d="M18 22h-4v4h4v-4zm8 0h-4v4h4v-4zm8 0h-4v4h4v-4zm4-14h-2V4h-4v4H16V4h-4v4h-2c-2.22 0-3.98 1.8-3.98 4L6 40c0 2.2 1.78 4 4 4h28c2.2 0 4-1.8 4-4V12c0-2.2-1.8-4-4-4zm0 32H10V18h28v22z" fill="#000" fill-rule="nonzero"></path><path d="M0 0h48v48H0z"></path></g></symbol><symbol viewbox="0 0 34 34" id="i-caret-circle-down-solid" xmlns="http://www.w3.org/2000/svg"><path d="M17 34C7.611 34 0 26.389 0 17S7.611 0 17 0s17 7.611 17 17-7.611 17-17 17zm.5-11.667L23 15H12l5.5 7.333z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-down" xmlns="http://www.w3.org/2000/svg"><path d="M14 19l10 10 10-10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-left" xmlns="http://www.w3.org/2000/svg"><path d="M29 14L19 24l10 10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-right" xmlns="http://www.w3.org/2000/svg"><path d="M19 34l10-10-10-10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-up" xmlns="http://www.w3.org/2000/svg"><path d="M14 29l10-10 10 10z"></path></symbol><symbol viewbox="0 0 15 15" id="i-categories" xmlns="http://www.w3.org/2000/svg"><path d="M11.5 0H15v3.5h-3.5zm0 5.75H15v3.5h-3.5zm0 5.75H15V15h-3.5zM5.75 0h3.5v3.5h-3.5zM0 11.5h3.5V15H0zm5.75 0h3.5V15h-3.5zm0-5.75h3.5v3.5h-3.5zM0 5.75h3.5v3.5H0zM0 0h3.5v3.5H0z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chart-bar" xmlns="http://www.w3.org/2000/svg"><path d="M33.333 12H14.667A2.666 2.666 0 0 0 12 14.667v18.666A2.666 2.666 0 0 0 14.667 36h18.666A2.666 2.666 0 0 0 36 33.333V14.667A2.666 2.666 0 0 0 33.333 12zM20 30.667h-2.667v-9.334H20v9.334zm5.333 0h-2.666V17.333h2.666v13.334zm5.334 0H28v-5.334h2.667v5.334z"></path></symbol><symbol viewbox="0 0 36 36" id="i-chart-bar-circle-solid" xmlns="http://www.w3.org/2000/svg"><path d="M18 36C8.059 36 0 27.941 0 18S8.059 0 18 0s18 8.059 18 18-8.059 18-18 18zm-4-11V15h-3v10h3zm5.5 0V11h-3v14h3zm5.5 0v-6h-3v6h3z"></path></symbol><symbol viewbox="0 0 48 48" id="i-check" xmlns="http://www.w3.org/2000/svg"><path d="M18 31.34L9.66 23l-2.83 2.83L18 37l24-24-2.83-2.83z"></path></symbol><symbol viewbox="0 0 13 13" id="i-check-circle-solid" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M6.662 12.5a6 6 0 1 0 0-12 6 6 0 0 0 0 12zm2.636-8.175L5.814 7.808 4.44 6.436l-.819.82 2.192 2.19 4.303-4.302-.82-.82z"></path></symbol><symbol viewbox="0 0 18 20" id="i-check-hexagon" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M2.129 3.939a3 3 0 0 0-1.54 2.62v7.27a3 3 0 0 0 1.54 2.62l5.254 2.93a3 3 0 0 0 2.922 0l5.254-2.93a3 3 0 0 0 1.539-2.62v-7.27a3 3 0 0 0-1.539-2.62l-5.254-2.93a3 3 0 0 0-2.922 0l-5.254 2.93zm10.6 2.157L7.155 11.67 4.959 9.474l-1.31 1.31 3.506 3.507 6.884-6.884-1.31-1.311z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-down" xmlns="http://www.w3.org/2000/svg"><path d="M33.17 16.67L24 25.84l-9.17-9.17L12 19.5l12 12 12-12z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-left" xmlns="http://www.w3.org/2000/svg"><path d="M31.83 14.83L29 12 17 24l12 12 2.83-2.83L22.66 24z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-right" xmlns="http://www.w3.org/2000/svg"><path d="M20 12l-2.83 2.83L26.34 24l-9.17 9.17L20 36l12-12z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-up" xmlns="http://www.w3.org/2000/svg"><path d="M24 16.5l-12 12 2.83 2.83L24 22.16l9.17 9.17L36 28.5z"></path></symbol><symbol viewbox="0 0 48 48" id="i-comment" xmlns="http://www.w3.org/2000/svg"><path d="M44 21.1c0 2.625-.893 5.05-2.679 7.276-1.785 2.225-4.21 3.983-7.276 5.273-3.066 1.29-6.414 1.935-10.045 1.935-1.042 0-2.12-.06-3.237-.181-2.946 2.64-6.369 4.465-10.267 5.476a16.71 16.71 0 0 1-2.545.498 1.028 1.028 0 0 1-.744-.222c-.2-.166-.32-.367-.38-.639s.112-.621.186-.734l.134-.204.157-.192.178-.204a325.263 325.263 0 0 1 1.462-1.64c.156-.174.387-.472.692-.895.305-.422.547-.807.726-1.154.178-.347.38-.792.602-1.335a14.52 14.52 0 0 0 .58-1.72c-2.336-1.343-4.177-3.002-5.524-4.979C4.673 25.483 4 23.363 4 21.1c0-1.96.528-3.835 1.585-5.623 1.056-1.788 2.478-3.33 4.263-4.628 1.786-1.298 3.914-2.327 6.384-3.09 2.47-.761 5.06-1.142 7.768-1.142 3.631 0 6.98.645 10.045 1.935 3.065 1.29 5.49 3.047 7.276 5.273C43.107 16.05 44 18.475 44 21.1zM18.859 32.806l.995-.892 1.328.144c.978.105 1.917.158 2.818.158 3.132 0 5.985-.55 8.582-1.643 2.532-1.065 4.478-2.475 5.885-4.228 1.315-1.639 1.939-3.334 1.939-5.183 0-1.848-.624-3.543-1.94-5.182-1.406-1.753-3.352-3.163-5.884-4.228-2.597-1.093-5.45-1.643-8.582-1.643-2.332 0-4.546.326-6.653.976-2.093.645-3.86 1.5-5.315 2.557-1.406 1.022-2.504 2.214-3.317 3.59-.756 1.28-1.12 2.573-1.12 3.93 0 1.585.466 3.055 1.439 4.482 1.043 1.53 2.49 2.835 4.376 3.919l2.005 1.152-.606 2.232a17.082 17.082 0 0 1-.683 2.024c-.202.49-.392.919-.573 1.29a20.395 20.395 0 0 0 5.306-3.455z"></path></symbol><symbol viewbox="0 0 48 48" id="i-compare-cards" xmlns="http://www.w3.org/2000/svg"><path d="M17.949 32.855c.39.383.861.683 1.393.87l-.945.253a2.385 2.385 0 0 1-2.92-1.686l-3.395-12.668a2.385 2.385 0 0 1 1.686-2.92l5.297-1.42-.247 1.42-4.575 1.199a1.192 1.192 0 0 0-.843 1.46l3.41 12.52c.158.59.55.77 1.139.686v.286zm-1.795-11.854a1.192 1.192 0 1 1-.617-2.303A1.192 1.192 0 0 1 16.154 21zm7.337-6.021a2.26 2.26 0 0 0-2.552 1.923L19.21 29.21a2.26 2.26 0 0 0 1.924 2.552l8.95 1.258a2.26 2.26 0 0 0 2.553-1.923l1.73-12.307a2.26 2.26 0 0 0-1.924-2.552l-8.95-1.258zm-.016-1.68l9.446 1.328a3.577 3.577 0 0 1 3.044 4.04l-1.826 12.987A3.577 3.577 0 0 1 30.1 34.7l-9.445-1.328a3.577 3.577 0 0 1-3.044-4.04l1.825-12.987a3.577 3.577 0 0 1 4.04-3.045zm.185 7.25a1.192 1.192 0 1 1 .332-2.36 1.192 1.192 0 0 1-.332 2.36zm3.542.498a1.192 1.192 0 1 1 .332-2.361 1.192 1.192 0 0 1-.332 2.361zm3.542.498a1.192 1.192 0 1 1 .332-2.361 1.192 1.192 0 0 1-.332 2.361z"></path></symbol><symbol viewbox="0 0 48 48" id="i-compress" xmlns="http://www.w3.org/2000/svg"><path d="M12.084 38.037l-2.121-2.121 7.908-7.908h-6.848v-3.002h11.97v11.97h-3V30.13l-7.909 7.908zM35.879 10L38 12.121l-7.908 7.909h6.847v3.001H24.97v-11.97h3.001v6.847L35.88 10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-control-bars" xmlns="http://www.w3.org/2000/svg"><path d="M12 30.667v2.666h8v-2.666h-8zm0-16v2.666h13.333v-2.666H12zM25.333 36v-2.667H36v-2.666H25.333V28h-2.666v8h2.666zm-8-16v2.667H12v2.666h5.333V28H20v-8h-2.667zM36 25.333v-2.666H22.667v2.666H36zM28 20h2.667v-2.667H36v-2.666h-5.333V12H28v8z"></path></symbol><symbol viewbox="0 0 48 48" id="i-copy" xmlns="http://www.w3.org/2000/svg"><path d="M6 10H2v32c0 2.21 1.79 4 4 4h32v-4H6V10zm36-8H14c-2.21 0-4 1.79-4 4v28c0 2.21 1.79 4 4 4h28c2.21 0 4-1.79 4-4V6c0-2.21-1.79-4-4-4zm0 32H14V6h28v28zm-8-8h-8v-4h4c2.21 0 4-1.79 4-4v-4c0-2.21-1.79-4-4-4h-8v4h8v4h-4c-2.21 0-4 1.79-4 4v8h12v-4z"></path></symbol><symbol viewbox="0 0 48 48" id="i-crown" xmlns="http://www.w3.org/2000/svg"><path d="M35.395 11C37.386 11 39 12.68 39 14.75c0 1.69-1.074 3.118-2.55 3.588l-2.724 13.157V37H14.492v-5.505l-2.706-13.092C10.19 18.018 9 16.53 9 14.75 9 12.68 10.614 11 12.605 11c.077.003.154 0 .232 0 1.991 0 3.605 1.68 3.605 3.75a3.803 3.803 0 0 1-1.318 2.9l3.346 2.976 3.399-3.044a3.807 3.807 0 0 1-1.241-2.832c0-2.07 1.614-3.75 3.605-3.75 1.99 0 3.604 1.68 3.604 3.75a3.8 3.8 0 0 1-1.372 2.945l3.283 2.931 3.358-2.979a3.803 3.803 0 0 1-1.315-2.897c0-2.07 1.614-3.75 3.604-3.75z"></path></symbol><symbol viewbox="0 0 48 48" id="i-ellipsis" xmlns="http://www.w3.org/2000/svg"><path d="M12 20c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4zm24 0c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4zm-12 0c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4z"></path></symbol><symbol viewbox="0 0 17 13" id="i-envelope" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M16.824 1.866c0-.825-.745-1.5-1.655-1.5H1.93c-.91 0-1.655.675-1.655 1.5v9c0 .825.745 1.5 1.655 1.5H15.17c.91 0 1.655-.675 1.655-1.5v-9zm-1.655 0l-6.62 3.75-6.619-3.75H15.17zm-6.62 5.25L1.93 3.366v7.5H15.17v-7.5l-6.62 3.75z"></path></symbol><symbol viewbox="0 0 16 16" id="i-exclamation-triangle" xmlns="http://www.w3.org/2000/svg"><path d="M0 14.91h16L8 1.09zm8.727-2.183H7.273v-1.454h1.454zm0-2.909H7.273V6.91h1.454z"></path></symbol><symbol viewbox="0 0 48 48" id="i-expand" xmlns="http://www.w3.org/2000/svg"><path d="M20.891 24.987l2.122 2.122-7.909 7.908h6.848v3.002H9.982v-11.97h3.001v6.847l7.908-7.909zm6.218-1.974l-2.122-2.122 7.909-7.908h-6.848V9.981h11.97v11.97h-3.001v-6.847l-7.908 7.909z"></path></symbol><symbol viewbox="0 0 48 48" id="i-eye" xmlns="http://www.w3.org/2000/svg"><path d="M24 9C14 9 5.46 15.22 2 24c3.46 8.78 12 15 22 15 10.01 0 18.54-6.22 22-15-3.46-8.78-11.99-15-22-15zm0 25c-5.52 0-10-4.48-10-10s4.48-10 10-10 10 4.48 10 10-4.48 10-10 10zm0-16c-3.31 0-6 2.69-6 6s2.69 6 6 6 6-2.69 6-6-2.69-6-6-6z"></path></symbol><symbol viewbox="0 0 128 128" id="i-facebook" xmlns="http://www.w3.org/2000/svg"><path d="M55.488 19.152c3.927-3.713 9.512-4.967 14.78-5.124 5.573-.05 11.143-.02 16.715-.017.022 5.838.024 11.677-.002 17.515-3.601-.007-7.205.009-10.806-.007-2.283-.14-4.628 1.578-5.043 3.826-.055 3.906-.02 7.815-.018 11.72 5.282.022 10.564-.006 15.845.014-.387 5.65-1.093 11.276-1.92 16.879-4.666.043-9.334-.005-13.999.024-.041 16.666.022 33.332-.032 49.999-6.93.028-13.863-.014-20.792.019-.132-16.668.01-33.345-.072-50.016-3.381-.035-6.764.024-10.144-.028.013-5.603.004-11.206.006-16.807 3.379-.041 6.76.008 10.138-.024.102-5.447-.103-10.9.107-16.343.338-4.31 1.992-8.653 5.237-11.63z"></path></symbol><symbol viewbox="0 0 48 48" id="i-feedback" xmlns="http://www.w3.org/2000/svg"><path d="M14.4 12h19.2a2.39 2.39 0 0 1 2.388 2.4L36 36l-4.8-4.8H14.4a2.4 2.4 0 0 1-2.4-2.4V14.4a2.4 2.4 0 0 1 2.4-2.4zm2.4 5.733v2.4h14.4v-2.4H16.8zm9.6 6v-2.4h-9.6v2.4h9.6z"></path></symbol><symbol viewbox="0 0 128 128" id="i-fire" xmlns="http://www.w3.org/2000/svg"><path d="M103.335 32.065a4.02 4.02 0 0 0-1.466-3.88 3.953 3.953 0 0 0-4.106-.504c-.346.15-8.475 3.908-11.593 14.926-.798 2.777-1.305 5.63-1.65 8.33-1.174-1.96-2.24-3.922-3.04-5.606-8.555-18.563-4.504-40.343-4.477-40.566a4.024 4.024 0 0 0-1.226-3.71 4.006 4.006 0 0 0-3.81-.898c-1.04.303-25.48 7.75-31.263 38.86-2.106 11.338-.827 22.38.88 29.727-2.506-1.7-4.718-4.147-6.93-7.606-3.252-5.144-5.73-14.408-5.757-14.5a3.967 3.967 0 0 0-3.33-2.952c-1.654-.178-3.2.592-4 2.013-.4.69-9.567 17.195-9.567 32.506C12 107.057 33.374 128 63.517 128c30.383 0 52.424-20.943 52.424-49.796 0-11.926-1.678-18.152-7.408-27.75-6.37-10.628-5.25-18.117-5.197-18.39z"></path></symbol><symbol viewbox="0 0 48 48" id="i-flag" xmlns="http://www.w3.org/2000/svg"><path d="M27.8 11L27 7H9v34h4V27h11.2l.8 4h14V11z"></path></symbol><symbol viewbox="0 0 48 48" id="i-globe" xmlns="http://www.w3.org/2000/svg"><path d="M24 4C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm-2 35.86C14.11 38.88 8 32.16 8 24c0-1.23.15-2.43.42-3.58L18 30v2c0 2.21 1.79 4 4 4v3.86zm13.79-5.07A3.974 3.974 0 0 0 32 32h-2v-6c0-1.1-.9-2-2-2H16v-4h4c1.1 0 2-.9 2-2v-4h4c2.21 0 4-1.79 4-4v-.83c5.86 2.37 10 8.11 10 14.83 0 4.16-1.6 7.94-4.21 10.79z"></path></symbol><symbol viewbox="0 0 128 128" id="i-google" xmlns="http://www.w3.org/2000/svg"><path d="M64.816 58.143V72.2h23.149c-.933 6.033-6.997 17.689-23.149 17.689C50.88 89.889 39.51 78.29 39.51 64c0-14.291 11.37-25.889 25.306-25.889 7.93 0 13.236 3.398 16.269 6.326L92.163 33.72C85.05 27.04 75.837 23 64.816 23 42.251 23 24 41.333 24 64s18.25 41 40.816 41C88.373 105 104 88.366 104 64.937c0-2.694-.292-4.744-.641-6.794H64.816z" fill-rule="evenodd"></path></symbol><symbol viewbox="0 0 48 48" id="i-happy-face" xmlns="http://www.w3.org/2000/svg"><path d="M23.982 6C33.936 6 42 14.064 42 24s-8.064 18-18.018 18C14.046 42 6 33.936 6 24S14.046 6 23.982 6zM24 31.2c-2.664 0-4.95-1.458-6.21-3.6h-3.006c1.44 3.69 5.022 6.3 9.216 6.3 4.194 0 7.776-2.61 9.216-6.3H30.21c-1.26 2.142-3.546 3.6-6.21 3.6zm6.3-9a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4zm-12.6 0a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4z"></path></symbol><symbol viewbox="0 0 21 19" id="i-heart" xmlns="http://www.w3.org/2000/svg"><path d="M19.615 6.433c0 5.31-9 11-9 11s-9-5.69-9-11c0-3.465 2-5 4.5-5s4.5 3 4.5 3 2-3 4.5-3 4.5 1.535 4.5 5z"></path></symbol><symbol viewbox="0 0 48 48" id="i-image" xmlns="http://www.w3.org/2000/svg"><path d="M15 19.857l6.429 7.727 9-11.584L42 31.429H6z"></path></symbol><symbol viewbox="0 0 48 48" id="i-image-solid" xmlns="http://www.w3.org/2000/svg"><path d="M42 38V10c0-2.21-1.79-4-4-4H10c-2.21 0-4 1.79-4 4v28c0 2.21 1.79 4 4 4h28c2.21 0 4-1.79 4-4zM17 27l5 6.01L29 24l9 12H10l7-9z"></path></symbol><symbol viewbox="0 0 48 48" id="i-info-circle" xmlns="http://www.w3.org/2000/svg"><path d="M22 34h4V22h-4v12zm2-30C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm0 36c-8.82 0-16-7.18-16-16S15.18 8 24 8s16 7.18 16 16-7.18 16-16 16zm-2-22h4v-4h-4v4z"></path></symbol><symbol viewbox="0 0 48 48" id="i-info-circle-solid" xmlns="http://www.w3.org/2000/svg"><path d="M24 4C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm2 30h-4V22h4v12zm0-16h-4v-4h4v4z"></path></symbol><symbol viewbox="0 0 48 48" id="i-link" xmlns="http://www.w3.org/2000/svg"><path d="M7.8 24c0-3.42 2.78-6.2 6.2-6.2h8V14h-8C8.48 14 4 18.48 4 24s4.48 10 10 10h8v-3.8h-8c-3.42 0-6.2-2.78-6.2-6.2zm8.2 2h16v-4H16v4zm18-12h-8v3.8h8c3.42 0 6.2 2.78 6.2 6.2 0 3.42-2.78 6.2-6.2 6.2h-8V34h8c5.52 0 10-4.48 10-10s-4.48-10-10-10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-neutral-face" xmlns="http://www.w3.org/2000/svg"><path d="M23.982 6C33.936 6 42 14.064 42 24s-8.064 18-18.018 18C14.046 42 6 33.936 6 24S14.046 6 23.982 6zM30.3 22.2a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4zm-12.6 0a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4zm.9 5.4v2.7h10.8v-2.7H18.6z"></path></symbol><symbol viewbox="0 0 48 48" id="i-pencil" xmlns="http://www.w3.org/2000/svg"><path d="M6 34.5V42h7.5l22.13-22.13-7.5-7.5L6 34.5zm35.41-20.41c.78-.78.78-2.05 0-2.83l-4.67-4.67c-.78-.78-2.05-.78-2.83 0l-3.66 3.66 7.5 7.5 3.66-3.66z"></path></symbol><symbol viewbox="0 0 48 48" id="i-plus" xmlns="http://www.w3.org/2000/svg"><path d="M38 26H26v12h-4V26H10v-4h12V10h4v12h12z"></path></symbol><symbol viewbox="0 0 36 36" id="i-plus-circle" xmlns="http://www.w3.org/2000/svg"><path d="M18 35C8.611 35 1 27.389 1 18S8.611 1 18 1s17 7.611 17 17-7.611 17-17 17zm0-1.889c8.346 0 15.111-6.765 15.111-15.111S26.346 2.889 18 2.889 2.889 9.654 2.889 18 9.654 33.111 18 33.111zm1.133-20.778v4.534h4.534v2.266h-4.534v4.534h-2.266v-4.534h-4.534v-2.266h4.534v-4.534h2.266z"></path></symbol><symbol viewbox="0 0 48 48" id="i-price-drop" xmlns="http://www.w3.org/2000/svg"><title>price drop](http://www.slant.co/topics/900/compare/~lastpass_vs_1password_vs_keepass)
  
  - https://itunes.apple.com/en/app/minikeepass-secure-password/id451661808?mt=8
  
  - http://keepass.info/plugins.html
  
  ## **USB 3 Drive Troubleshooting**
  
  Issues appear to be w/ the USB port itself…
  
  - If experiencing hangs while transferring files, this may be due to bugs with the UAS (USB Attached SCSI) system
  
  - debug (see hangups/resets) w/ journalctl -f 
  
  - Disable the UAS module
  
  - sudo echo ‘blacklist uas’ > /etc/modprobe.d/usb3-drives.conf 
  
  - See also:
  
  - http://forum.siduction.org/index.php?topic=5400.0
  
  - [uas problem in linux 3.15.1, need advice on the problem [SOLVED] / Kernel &amp; Hardware / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=183190)
  
  - [Arch Linux ARM &bull; View topic - [solved]system hang after attached USB hard disk](http://archlinuxarm.org/forum/viewtopic.php?f=53&t=7854) 
  
  - http://electronicdesign.com/embedded/whats-difference-between-usb-uasp-and-bot
  
  http://blog.goodstuff.im/1password
  
  [GitHub - asianmack/1password-anywhere: Chrome Extension for 1Password Anywhere use on Chromebooks—requires Dropbox authentication](https://github.com/asianmack/1password-anywhere)
  
  [GitHub - Gyran/chrome-1passwordanywhere-extension: use 1Passwordanywhere to use your 1Passwords on any platform](https://github.com/Gyran/chrome-1passwordanywhere-extension)
  
  [1Password Support](https://learn2.agilebits.com/1Password4/Security/keychain-design.html)
  
  [GitHub - openpassword/blimey](https://github.com/openpassword/blimey)
  
  [GitHub - robbiev/multipass-chrome: Unofficial 1Password Chrome extension](https://github.com/robbiev/multipass-chrome)
  
  http://www.lucianofiandesio.com/1password-in-linux
  
  **Network Sharing**
  
  [NetworkManager - ArchWiki](https://wiki.archlinux.org/index.php/NetworkManager)
  
  dnsmasq
  
  [Advanced traffic control - ArchWiki](https://wiki.archlinux.org/index.php/Advanced_traffic_control)
  
  [Arch Linux - netbrake 0.2-7 (x86_64)](https://www.archlinux.org/packages/community/x86_64/netbrake/)
  
  [Best Open Source Linux Software 2022](http://freecode.com/projects/pyshaper/)
  
  **Wunderlist**
  
  **Evernote**
  
  - pacaur -S nixnote-beta 
  
  [http://www.geeknote.me/](http://www.geeknote.me/)
  
  geeknote-improved-git
  
  - pacaur -S lib32-gnutls samba 
  
  - Notes:
  
  - [Missing or broken libgnutls library | Knowledge Base | CodeWeavers](https://www.codeweavers.com/support/wiki/diag/missinglibgnutls)
  
  - [[SOLVED] ntlm_auth errors / Networking, Server, and Protection / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=164320)
  
  **SSB**
  
  https://aur.archlinux.org/packages/fogger-bzr/
  
  [GitHub - rubiojr/bottles: Turn Your Web Apps into Real Linux Apps :)](https://github.com/rubiojr/bottles)
  
  Übersicht for Linux
  
  [Übersicht](http://tracesof.net/uebersicht/)
  
  [Conky-like Desktop Info Application With Html Support (gtk-desktop-info) [Ubuntu / Linux] ~ Web Upd8: Ubuntu / Linux blog](http://www.webupd8.org/2009/04/conky-like-desktop-info-application.html)
  
  https://launchpad.net/~m-buck/+archive/ubuntu/gtk-desktop-info
  
  https://code.launchpad.net/~m-buck/+junk/gtk-desktop-info
  
  http://ubuntuforums.org/showthread.php?t=1010808
  
  http://bloc.eurion.net/archives/2009/standalone-pygtk-desktop-widgets/
  
  Almost works...
  
  Dead project.
  
  [Screenlets in Launchpad](https://launchpad.net/screenlets)
  
  https://en.wikipedia.org/wiki/Screenlets
  
  - screenlets
  
  - pacaur -S python2-feedparser python2-pillow python2-pytz python2-numpy screenlets screenlets-pack-basic 
  
  - sudo gdk-pixbuf-query-loaders --update-cache 
  
  - sudo gtk-update-icon-cache -t -f /usr/share/icons/hicolor 
  
  byobu++ 
  
  automated terminal management and history
  
  Power Management
  
  [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Power_management_with_systemd)
  
  [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Sleep_hooks)
  
  See also:
  
  https://github.com/uncon/wiki/blob/master/arch_linux/xps13.md
  
  Figure out
  
  [Openbox - ArchWiki](https://wiki.archlinux.org/index.php/Openbox#obm-xdg)
  
  LemonBar
  
  https://www.linux.org.ru/gallery/11843658.png 
  
  ![](http://i.imgur.com/cVPylyx.png)
  
  http://i.imgur.com/cVPylyx.png 
  
  [Lemonbar - ArchWiki](https://wiki.archlinux.org/index.php/Lemonbar)
  
  Aliases
  
  https://www.reddit.com/r/archlinux/comments/3sh9q4/what_aliasesbash_functions_do_you_use_to_that/
  
  Fixing Tearing
  
  this seems to work: [[SOLVED] Tearless compositing. / Applications &amp; Desktop Environments / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=161403)
  
  see also:
  
  [[SOLVED] Nvidia tearing / Applications &amp; Desktop Environments / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=173890)
  
  [[SOLVED] Nvidia Geforce GTX 970 Screen Tearing / Applications &amp; Desktop Environments / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=199445)
  
  [graphics - Why is video tearing such a problem in Linux? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/182801/why-is-video-tearing-such-a-problem-in-linux)
  
  Evernote w/ Wine
  
  // 
  
  // winetricks wininet
  
  // [Evernote Cannot Connect To Internet - WineHQ Forums](https://forum.winehq.org/viewtopic.php?p=74609)
  
  pacaur -S lib32-openssl098
  
  pacaur -S openssl098
  
  // http://comments.gmane.org/gmane.comp.emulators.wine.bugs/396702
  
  Time Zone switching
  
  [Time - ArchWiki](https://wiki.archlinux.org/index.php/time)
  
  `timedatectl set-timezone America/Los_Angeles`
  
  ## Suspend on Idle
  
  `pacaur -S xautolock`
  
  `   `
  
  `Add to .xinitrc`
  
  `xautolock -time 15 -locker 'systemctl suspend' -notify [margin] -notifier [notifier] &`
  
  `   `
  
  [Allow users to shutdown - ArchWiki](https://wiki.archlinux.org/index.php/Allow_users_to_shutdown)
  
  Don’t Lock if watching video:
  
  - locker calls script
  
  - script checks for video playing or app whitelist
  
  - fullscreen
  
  - [x11 - How do I find out the window name of fullscreen internet content (eg Flash)? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/251318/how-do-i-find-out-the-window-name-of-fullscreen-internet-content-eg-flash)
  
  - or just when sound is active
  
  `cat /proc/asound/card*/pcm*/sub*/status | grep RUNNING`
  
  `pacmd list-sink-inputs`
  
  - [bash - How to detect that the sound is currently playing in Linux? - Stack Overflow](http://stackoverflow.com/questions/17404443/how-to-detect-that-the-sound-is-currently-playing-in-linux)
  
  - [ubuntu 11.10 - Detecting audio playing in a bash script - Super User](http://superuser.com/questions/393448/detecting-audio-playing-in-a-bash-script)
  
  - [linux - Testing if audio devices / sound cards are currently playing? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/61337/testing-from-a-script-if-audio-devices-are-in-silent)
  
  - file operation
  
  - dstat? - raw amount
  
  - atop or iotop for process
  
  - Another option is to use: sudo iotop -aoP 
  
  `-a    Will show accumulated output`
  
  `-o    Will only output` 
  
  `-P    Will only show processes instead of threads`
  
  - This program will tell you how much a process has written to disk and read from disk since iotop was started.
  
  - http://serverfault.com/questions/169676/howto-check-disk-i-o-utilisation-per-process
  
  - [Zeitgeist - ArchWiki](https://wiki.archlinux.org/index.php/Zeitgeist)
  
  - [How to check progress of running cp? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/66795/how-to-check-progress-of-running-cp)
  
  - [bash - How, in a script, can I determine if a file is currently being written to by another process? - Ask Ubuntu](http://askubuntu.com/questions/14252/how-in-a-script-can-i-determine-if-a-file-is-currently-being-written-to-by-ano)
  
  - [linux - Determine if file is in the process of being written upon? - Server Fault](http://serverfault.com/questions/415596/determine-if-file-is-in-the-process-of-being-written-upon)
  
  - [process - How can I pause/resume rsync - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/5959/how-can-i-pause-resume-rsync)
  
  - [linux - Move file but only if it&#39;s closed - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/176387/move-file-but-only-if-its-closed)
  
  [html - How can I determine if HTML5 player is running in browser? - Stack Overflow](http://stackoverflow.com/questions/17020031/how-can-i-determine-if-html5-player-is-running-in-browser)
  
  Adapt [lightsOn/lightsOn.sh at master · iye/lightsOn · GitHub](https://github.com/iye/lightsOn/blob/master/lightsOn.sh)
  
  [AUR (en) - caffeine-ng](https://aur.archlinux.org/packages/caffeine-ng)
  
  https://gist.github.com/boarpig/8118854
  
  suspend/hibernate
  
  [Archlinux enabling hibernation - Programmable Production](http://blog.programmableproduction.com/2016/02/22/ArchLinux-Powermanagement-Setting-Hibernate/)
  
  [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Hybrid_sleep)
  
  [Laptop - ArchWiki](https://wiki.archlinux.org/index.php/Laptop#Power_management)
  
  [ArchWiki:Archive - ArchWiki](https://wiki.archlinux.org/index.php/hibernate-script)
  
  https://feeding.cloud.geek.nz/posts/creating-a-modern-tiling-desktop-environment-using-i3/
  
  [Hibernate when i press power button / Newbie Corner / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=150867)
  
  [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Delayed_hibernation_service_file)
  
  Notifications
  
  [GitHub - sboli/twmn: A notification system for tiling window managers](https://github.com/sboli/twmn)
  
  notify-send
  
  [11.04 - The notify-send bubble looks ugly with openbox. (yellow, black and non transparent) - Ask Ubuntu](http://askubuntu.com/questions/65184/the-notify-send-bubble-looks-ugly-with-openbox-yellow-black-and-non-transpare)
  
  http://www.knopwob.org/dunst/screenshots.html
  
  [GitHub - halhen/statnot: Status / Notification system for lightweight Window Managers](https://github.com/halhen/statnot)
  
  Moom/Resizer
  
  - easy commands / help/kb shortcut to resize windows, smaller, left half etc
  
  Styling Notifications
  
  [Themes/Stendhal at master · tatou-tatou/Themes · GitHub](https://github.com/tatou-tatou/Themes/tree/master/Stendhal)
  
  https://www.reddit.com/r/unixporn/comments/3eqxba/i3gaps_gruvbox_inspired/
  
  http://dotshare.it/dots/1013/
  
  [GitHub - zachbwh/bspwm_rice: My configs that I use for my bspwm environment](https://github.com/zachbwh/bspwm_rice)
  
  [GitHub - atweiden/dotfiles: Dotfiles](https://github.com/atweiden/dotfiles)
  
  https://github.com/knopwob/dunst/issues/114  
  
  [knopwob/dunst#114](https://github.com/knopwob/dunst/issues/114)
  
  https://nildeala.fr/2013/02/16/dunst-notifications-minimalistes-et-elegantes.html
  
  https://www.reddit.com/r/unixporn/comments/3otrjh/i3gaps_got_bored_of_using_the_gruvbox_setup_for/
  
  [GitHub - TomboFry/dotfiles: [WIP] XTerm/urxvt/st, Oh-my-Zsh, Vim](https://github.com/TomboFry/dotfiles)
  
  https://plus.google.com/106152149097741431219/posts/f48dhBiRtpg
  
  https://m.reddit.com/r/unixporn/comments/46g091
  
  http://www.gulfweb.net/rlwalker/astronomy/calendar/GoogleCalendarSearchCommandLine.htm
  
  [GitHub - magdeoz/dotfiles: dotfiles, bspwm, lemobar, ranger, X](https://github.com/magdeoz/i3-Arch-config)
  
  [dotbot-user-study/jubnzv-dotfiles_install.conf.yaml at master · casey/dotbot-user-study · GitHub](https://github.com/casey/dotbot-user-study/blob/master/configs/jubnzv-dotfiles_install.conf.yaml)
  
  ## sudoers.d
  
  - Can’t have a ‘.’ in the filename
  
  - Need to be chmod a+x along path
  
  - need to be own by root# Arch Linux Install
    
    Personal Install Guide/Notes. May be useful for you if you are experienced w/ Linux
    
    # **Create a USB Boot Stick**
    
    - Download ISO
    
    - From: [Arch Linux - Downloads](https://www.archlinux.org/download/)
    
    - Directly: [Index of /archlinux/iso/latest/](https://mirrors.kernel.org/archlinux/iso/latest/)
    
    - Check Signature
    
    - gpg --verify archlinux-xxx.iso.sig archlinux-xxx.iso 
    
    - Write to USB stick
    
    - lsblk -l 
    
    - dd bs=4M if=archlinux.iso of=/dev/sdb && sync 
    
    - run as root
    
    - /dev/sdb should be USB drive
    
    - you can double check device w/ fdisk -l 
    
    - Docs: [USB flash installation medium - ArchWiki](https://wiki.archlinux.org/index.php/USB_flash_installation_media#In_GNU.2FLinux)
    
    ---
    
    # **Initial Boot and Getting into New System**
    
    - See Reference
    
    - [Installation guide - ArchWiki](https://wiki.archlinux.org/index.php/Installation_guide)
    
    - High level, bare bones
    
    - [Installation guide - ArchWiki](https://wiki.archlinux.org/index.php/Beginners'_guide)
    
    - More detailed, but lots of links
    
    - [Arch Linux Install Guide - My Big Bad Wiki](http://www.cdavis.us/wiki/index.php/Arch_Linux_Install_Guide)
    
    - A complete personal guide
    
    - Get a network connection
    
    - ip link to get device
    
    - systemctl restart dhcpcd.service for hardline
    
    - WiFi (uses iwctl)
    
    - device list
    
    - station [wlan0] scan
    
    - station [wlan0] get-networks
    
    - station [wlan0] connect [SSID]
    
    - See: [Installation guide - ArchWiki](https://wiki.archlinux.org/title/installation_guide#Connect_to_the_internet)
    
    - Make sure your clock is OK
    
    - timedatectl set-ntp true 
    
    - timedatectl status 
    
    - Figure out your storage devices
    
    - Blah blah blah: [Installation guide - ArchWiki](https://wiki.archlinux.org/index.php/Beginners'_guide#Prepare_the_storage_devices)
    
    - lsblk -f 
    
    - fdisk -l 
    
    - cfdisk 
    
    - Make File Systems and Mount
    
    - Traditional swap + ext4 + swap
    
    - mkfs.ext4 /dev/sda2 
    
    - mkswap /dev/sda3 
    
    - swapon /dev/sda3 
    
    - mount /dev/sda2 /mnt 
    
    - mkdir -p /mnt/boot 
    
    - mkfs.fat -F32 /dev/sda1 (make sure partition type is set to EFI System in cfdisk)
    
    - mount /dev/sda1 /mnt/boot 
    
    - EFI partition
    
    - Encrypted BTRFS + encrypted swap
    
    - cfdisk to gpt and make volumes
    
    - mkfs.vfat -F32 -n "EFI" /dev/nvme0n1p1
    
    - mkswap -L swap /dev/nvem0n1p2
    
    - cryptsetup luksFormat /dev/nvme0n1p3
    
    `cryptsetup open /dev/nme0n1p3 btrfs`
    
    `mkfs.btrfs -L "arch" /dev/mapper/btrfs`
    
    `mount /dev/mapper/btrfs /mnt`
    
    `mount /dev/mapper/btrfs /mnt`
    
    `cd /mnt`
    
    `   `
    
    - See: 
    
    - [How-To: Encrypted Btrfs install on Arch Linux](https://www.bassamsaeed.ca/posts/encrypted-btrfs-archlinux/)
    
    - [dm-crypt/Device encryption - ArchWiki](https://wiki.archlinux.org/title/Dm-crypt/Device_encryption)
    
    - [Installing Arch Linux with an encrypted btrfs root, with GPT and UEFI support · GitHub](https://gist.github.com/gutoandreollo/e12455886149a6c85a70)
    
    - Make sure your arch key ring is up to date
    
    - pacman -S
    
    - pacman -S archlinux-keyring 
    
    - Install the base system
    
    - pacstrap -i /mnt base base-devel linux linux-firmware linux-headers amd-ucode Intel-ucode 
    
    - Generate fstab (w/ UUID)
    
    - genfstab -U /mnt > /mnt/etc/fstab 
    
    - cat /mnt/etc/fstab 
    
    - chroot
    
    - arch-chroot /mnt /bin/bash 
    
    # **In New System** **(chroot)**
    
    - Select a mirror
    
    - pacman -S reflector rsync 
    
    - [Reflector - ArchWiki](https://wiki.archlinux.org/index.php/Reflector)
    
    - reflector --verbose --country 'United States' -l 200 -p http --sort rate --save /etc/pacman.d/mirrorlist 
    
    - Update
    
    - pacman -Syu 
    
    - pacman -Sy fish vim 
    
    - cd /usr/bin; rm vi; ln -s vim vi 
    
    - Locale
    
    - vi /etc/locale.gen and uncomment en_US.UTF-8 UTF-8 
    
    - locale-gen 
    
    - echo LANG=en_US.UTF-8 > /etc/locale.conf 
    
    - Time
    
    - ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime 
    
    - hwclock --systohc --utc 
    
    - Hostname
    
    - echo '{$hostname}' > /etc/hostname  
    
    - Root
    
    - passwd 
    
    - Boot Loader
    
    - systemd-boot (gummiboot)
    
    - bootctl —path=/boot install 
    
    - vi /boot/loader/entries/arch.conf 
    
    - title          Arch Linux
    
    - linux          /vmlinuz-linux
    
    - initrd         /initramfs-linux.img
    
    - options        root=/dev/sda2 rw
    
    - vi /boot/loader/loader.conf 
    
    - timeout 3
    
    - default arch
    
    - Notes
    
    - $esp = /boot if you’ve mounted things as I have (should be where the EFI folder is)
    
    - you need to boot from the boot stick as UEFI I order for UEFI to work
    
    - See also: [ArchWiki:Archive - ArchWiki](https://wiki.archlinux.org/index.php/Archboot)
    
    - You could use grub but it’s more of a PITA
    
    - GRUB UEFI - refuses to boot properly…
    
    -  pacman -S dosfstools grub os-prober efibootmgr 
    
    - grub-install —target=x86_64-efi —efi-directory=/boot —bootloader-id=grub —recheck 
    
    -  grub-mkconfig -o /boot/grub/grub.cfg 
    
    - efibootmgr -v 
    
    - Network Setup
    
    - Here’s a basic thing you *could* do:
    
    - Wired on startup
    
    - systemctl enable dhcpcd 
    
    - Wireless
    
    - pacman -S dialog 
    
    - wifi-menu 
    
    - To simply start up the network once
    
    - ip link  to get your network devices
    
    - ip link set {$interface_name} up  to bring it up
    
    - dhcpcd {$interface_name}  to get a dhcp lease
    
    - Lets save ourselves some trouble and set up NetworkManager now though (otherwise you will need to systemctl --type=service and systemctl disable other network services)
    
    - pacman -S networkmanager 
    
    - sudo systemctl enable NetworkManager 
    
    - sudo systemctl start NetworkManager 
    
    - Network Accessibility
    
    - pacman -S openssh
    
    - systemctl enable sshd
    
    - systemctl start sshd
    
    - pacman -S avahi nss-mdns 
    
    - vi /etc/nsswitch.conf and append mdns to the hosts: line
    
    - sudo systemctl enable avahi-daemon.service 
    
    - sudo systemctl start avahi-daemon.service 
    
    - Reference: [Avahi - ArchWiki](https://wiki.archlinux.org/index.php/Avahi)
    
    - Install optional Packages
    
    - Honestly, we can do most of the stuff we know we want or need now, or we can just reboot and do w/ it once we’re not in chroot (make a user of course)
    
    - Reboot
    
    - exit 
    
    - umount -R /mnt 
    
    - reboot 
    
    ---
    
    ## **Create a Local User**
    
    - Reference
    
    - [Users and groups - ArchWiki](https://wiki.archlinux.org/index.php/Users_and_groups)
    
    - useradd -m -G wheel -s /usr/bin/fish lhl 
    
    - passwd lhl 
    
    - visudo 
    
    - uncomment %[wheel](https://notes.dropbox.com/?q=%23wheel) ALL=(ALL) ALL 
    
    ## **Install pacaur for Package Management**
    
    - makepkg won’t run as root so you need to make a local user first
    
    - Reference
    
    - See: [Arch Linux Install Guide - My Big Bad Wiki](http://www.cdavis.us/wiki/index.php/Arch_Linux_Install_Guide#Installing_from_AUR)
    
    - https://aur.archlinux.org/packages/cower/
    
    - [AUR (en) - pacaur](https://aur.archlinux.org/packages/pacaur/)
    
    - Set up keys so packages will build
    
    - gpg —list-keys 
    
    - makes sure your current user has a gpg database
    
    - echo ‘keyring /etc/pacman.d/gnupg/pubring.gpg’ >> ~/.gnupg/gpg.conf 
    
    - Reference
    
    - [[Solved] makepkg warning about unknown key / AUR Issues, Discussion &amp; PKGBUILD Requests / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?pid=1188316#p1188316)
    
    - Get Packages (as user)
    
    - sudo pacman -S git wget curl perl yajl expac bash-completion 
    
    - cower
    
    `wget https://aur.archlinux.org/cgit/aur.git/snapshot/cower.tar.gz`
    
    `tar xvfz cower.tar.gz`
    
    `cd cower`
    
    `makepkg`
    
    `sudo pacman -U cower-{$version}.pkg.tar.xz` 
    
    - No longer needed but if you need to add keys…
    
    - $ gpg --recv-key 1EB2638FF56C0C53
    
    - gpg: key F56C0C53: public key "Dave Reisner <d@falconindy.com>" imported
    
    - gpg: no ultimately trusted keys found
    
    - gpg: Total number processed: 1
    
    - gpg:               imported: 1
    
    - makepkg requires /usr/bin/core_perl in the path
    
    - bash export PATH=/usr/bin:/usr/local/bin:/usr/bin/core_perl 
    
    - fish set PATH /usr/bin /usr/local/bin /usr/bin/core_perl 
    
    - pacaur
    
    `wget https://aur.archlinux.org/cgit/aur.git/snapshot/pacaur.tar.gz`
    
    `tar xvfz pacaur.tar.gz`
    
    `cd pacaur`
    
    `makepkg`
    
    `sudo pacman -U pacaur-{$version}.pkg.tar.xz` 
    
    - We can now use pacaur instead of pacman to install both official arch and unofficial AUR packages.
    
    ## **NTFS Drive Mounting**
    
    NTFS is the best choice for data drives as it is the only modern FS that has support on Linux, OSX, and Windows.
    
    - pacaur -S ntfs-3g 
    
    - NTFS doesn’t support POSIX permissions well for cross-platform mounts
    
    - Will fail to mount rw if there’s leftover metadata or other issues, usually fixable by ntfsfix 
    
    - Rather than adding to fstab, better to use a custom script for mounting which will try to run ntfsfix (called via rc.local systemd oneshot - see rc.local section)
    
    - See also: [Don&#8217;t use ntfsfix in Linux, just turn off Fast Boot in Windows &laquo; Arch Linux](https://sudopacman.wordpress.com/2015/01/09/dont-use-ntfsfix-in-linux-just-turn-off-fast-boot-in-windows/)
    
    - Reference: [NTFS-3G - ArchWiki](https://wiki.archlinux.org/index.php/NTFS-3G)
    
    ## **Other File Systems**
    
    - pacaur -S btrfs-progs dosfstools exfat-utils f2fs-tools fuse-exfat gdisk gpart gparted ms-sys mtools nilfs-utils 
    - Note Linux can only mount journaled HFS+ partitions as read-only
    
    ## **rc.local w/ systemd**
    
    - Use: [rc.local in Arch Linux (systemd) | Some Notes on the Machines](http://notes.ponderworthy.com/rclocal-in-arch-linux-systemd)
    
    - /etc/systemd/system/rc-local.service can't be symlink, doesn’t work, don't know why
    
    - sudo systemctl enable rc-local.service 
    
    - Make sure /etc/rc.local is an executable script (this can be a symlink)
    
    - Alternatively: [AUR (en) - rc-local](https://aur.archlinux.org/packages/rc-local/)
    
    ## **NTP**
    
    systemd-timesyncd might not work w/o systemd-networkd - this doesn’t necessarily play well with networkmanager 
    
    - sudo timedatectl set-ntp true 
    
    - sudo timedatectl status 
    
    - Uncomment NTP in /etc/systemd/timesyncd.conf  if necessary
    
    - Reference
    
    - [systemd-timesyncd - ArchWiki](https://wiki.archlinux.org/index.php/Systemd-timesyncd)
    
    - [Document that timedatectl set-ntp == systemctl {enable/disable} systemd-timesyncd.service · Issue #798 · systemd/systemd · GitHub](https://github.com/systemd/systemd/issues/798)
    
    - [How to switch from Network Manager to systemd-networkd on Linux](http://xmodulo.com/switch-from-networkmanager-to-systemd-networkd.html)
    
    - [systemd-networkd - ArchWiki](https://wiki.archlinux.org/index.php/systemd-networkd)
    
    Alternative
    
    - pacaur -S ntpdate
    - sudo ntpdate -s time.nist.gov
    
    ## **CPU Drivers**
    
    - Intel
    
    - pacaur -S intel-ucode 
    
    - AMD
    
    - pacaur -S amd-ucode
    
    - Grub
    
    `# grub-mkconfig -o /boot/grub/grub.cfg`
    
    - gummiboot
    
    - Add initrd  /intel-ucode.img before other initrd in /boot/loader/entries/arch.conf 
    
    ## **Power Management**
    
    If laptop:
    
    - pacaur -S ethtool lm_sensors lsb-release smartmontools tlp tp_smapi x86_energy_perf_policy 
    
    - pacaur -S powertop 
    
    - sudo systemctl enable tlp.service 
    
    - sudo systemctl enable tlp-sleep.service 
    
    - sudo tlp start 
    
    - Stats
    
    - 4.6W idle w/ Lenovo X250 (i7-5600 2.6GHz, 8GB RAM, 512GB SSD) @ 30% backlight, 5GHz Wifi (70/70 quality, -22dB)
    
    - [mjg59 | Reducing power consumption on Haswell and Broadwell systems](https://mjg59.dreamwidth.org/34868.html)
    
    - Wait for v4.2 kernel for better power? currently when idle, state is in pc6, 0% pc7
    
    - powertune --auto-tune increases discharge rate for some reason, but worth testing
    
    - Reference
    
    - [TLP - ArchWiki](https://wiki.archlinux.org/index.php/TLP)
    
    - [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management)
    
    - https://www.reddit.com/r/thinkpad/comments/3gpmqc/tlppowertop_optimizations_and_suspend_to_ram_linux/
    
    ## **Wifi Drivers**
    
    If you have weird hardware, this may be an issue…
    
    - Reference
    
    - [Network configuration/Wireless - ArchWiki](https://wiki.archlinux.org/index.php/Wireless_network_configuration)
    
    - [Broadcom wireless - ArchWiki](https://wiki.archlinux.org/index.php/Broadcom_wireless)
    
    - Find out what HW you have
    
    - lspci -k for PCI, or for USB lsusb -v 
    
    - Broadcom
    
    - While there are open source drives, broadcom-wl (restricted) is supposedly the most stable. You will need to wait until setting up pacaur to install those (dkms version makes kernel upgrades less likely to break things) 
    
    - pacaur -S broadcom-wl-dkms 
    
    - If you don’t have wired ethernet or a USB wireless interface you will need to use the offline installation instructions:
    
    - [Broadcom wireless - ArchWiki](https://wiki.archlinux.org/index.php/Broadcom_wireless)
    
    - modprobe wl 
    
    - Realtek
    
    - Some Realtek drivers should be in the mainline kernel. If not
    
    - pacaur -S dkms linux-headers 
    
    - Search for appropriate drivers [AUR (en) - Packages](https://aur.archlinux.org/packages/?O=0&SeB=nd&K=realtek&outdated=&SB=n&SO=a&PP=50&do_Search=Go)
    
    - Kernel Upgrades
    
    - Regular
    
    - pacaur -S broadcom-wl 
    
    - sudo modprobe wl 
    
    - DKMS
    
    - While dkms is listed as less likely to break things, this hasn’t been the case for me. If you upgrade the kernel, you will probably want to pacuar -R broadcom-wl-dkms and pacaur -S broadcom-wl-dkms to reinstall before rebooting
    
    - If not you probably can do the following:
    
    -  dkms status 
    
    - sudo dkms remove broadcom-wl/6.30.233.271 --all 
    
    - this should be whatever version is listed
    
    -  sudo dkms build broadcom-wl/6.30.233.271 
    
    -  sudo dkms install broadcom-wl/6.30.233.271 
    
    - sudo systemctl restart dkms.service 
    
    - modprobe wl 
    
    - If this doesn’t work a reboot might help
    
    - If that doesn’t work, you’re going to need to want to either remove/install broadcom-wl-dkms from a hard line or copy the package over sneakernet. Terrible I know. 
    
    ## **Video Card Drivers**
    
    -  lspci | grep VGA 
    
    - Intel
    
    - pacaur -S xf86-video-intel 
    
    - Nvidia
    
    - pacaur -S nvidia nvidia-libgl nvidia-settings nvidia-utils cuda  
    
    - Reference: [NVIDIA - ArchWiki](https://wiki.archlinux.org/index.php/NVIDIA)
    
    - AMD
    
    - pacaur -S amdgpu-pro 
    
    - yay -S xf86-video-amdgpu
    
    - OpenCL stuff
    
    - pacaur -S opencl-headers ocl-icd opencl-amd amdapp-sdk 
    
    - You may need to pacaur -Se amdapp-sdk and fix a dangling symlink: [Remove dangling symlink before operating on it · cviebig/arch-aur-amdapp-sdk@97fde4b · GitHub](https://github.com/cviebig/arch-aur-amdapp-sdk/commit/97fde4b432ff2bdda186da4d81bc24a2241111a9)
    
    - Reference
    
    - [AMDGPU - ArchWiki](https://wiki.archlinux.org/index.php/AMDGPU)
    
    ## **Basic Apps**
    
    - pacaur -Syu 
    
    - pacaur -S cpio lbzip2 links lsof lzop mlocate net-tools openssh p7zip rsync sift the_silver_searcher time unace unrar unzip wireless_tools xz zip 
    
    - pacaur -S bind-tools 
    
    - pacaur -S python2 python2-setuptools 
    
    - sudo easy_install-2.7 pip 
    
    - pacaur -S python python-setuptools 
    
    - sudo easy_install pip 
    
    - CLI niceness
    
    - pacaur -S fish 
    
    - chsh -s /usr/bin/fish 
    
    - pacaur -S byobu 
    
    - sudo pip install powerline-status psutil 
    
    - pacaur -S python-pygit2 
    
    - mdns
    
    - pacaur -S avahi nss-mdns 
    
    - vi /etc/nsswitch.conf and append mdns to the hosts: line
    
    - sudo systemctl enable avahi-daemon.service 
    
    - sudo systemctl start avahi-daemon.service 
    
    - Reference: [Avahi - ArchWiki](https://wiki.archlinux.org/index.php/Avahi)
    
    - Arch feedback
    
    - pacaur -S pkgstats 
    
    ## **Monitoring Tools**
    
    - pacaur -S dstat htop nmon 
    
    - pacaur -S bmon iftop nbwmon nethogs nload slurm vnstat wavemon 
    
    - [vnStat - ArchWiki](https://wiki.archlinux.org/index.php/VnStat)
    
    - pacaur -S baobab 
    
    - sudo pip install glances 
    
    ## **XWindows**
    
    - pacaur -S xorg xorg-server xorg-server-utils xorg-server-xephyr 
    
    - sudo nvidia-xconfig 
    
    - Be sure to add     Option         "NoLogo" to the /etc/X11/xorg.conf if you don't want the logo to flash w/ an Nvidia card
    
    - [NVIDIA - ArchWiki](https://wiki.archlinux.org/index.php/NVIDIA#Minimal_configuration)
    
    ## **LightDM**
    
    - pacaur -S lightdm lightdm-gtk-greeter accountsservice 
    - systemctl enable lightdm.service 
    
    ## **GUI**
    
    - WM & Friends
    
    - pacaur -S compton gnome-keyring gsimplecal hsetroot openbox network-manager-applet scrot tint2 
    
    - Fonts (infinality-bundle)
    
    - infanility is dead. here’s how to remove it:
    
    - [A set of instructions on how to fix the harfbuzz + Infinality issue and restoring good-looking, Infinality-like font rendering. · GitHub](https://gist.github.com/cryzed/e002e7057435f02cc7894b9e748c5671)
    
    `pacaur -S cairo`
    
    `pacaur -S fontconfig`
    
    `pacaur -S pkgbrowser`
    
    `pacaur -Rns ibfonts-meta-extended`
    
    `pacaur -S gsfonts`
    
    `pacaur -S ttf-dejavu`
    
    `pacaur -S cantarell-fonts`
    
    `pacaur -S tt-droid`
    
    `pacaur -S ttf-liberation`
    
    `# Remove/replace rest of the fonts`
    
    `pacaur -S fonts-meta-extended-lt`
    
    `ln -s /etc/fonts/conf.avail/11-lcdfilter-default.conf /etc/fonts/conf.d`
    
    `ln -s /etc/fonts/conf.avail/10-sub-pixel-rgb.conf /etc/fonts/conf.d`
    
    - Powerline Fonts
    
    - git clone https://github.com/powerline/fonts.git 
    
    - cd fonts; ./install.sh; cd ..; rm -rf fonts 
    
    - Terminal
    
    - pacaur -S rxvt-unicode termite 
    
    - See also: [Switching from urxvt to termite &#8211; random($foo)](https://randomfoo.net/2018/06/30/switching-from-urxvt-to-termite)
    
    - File Manager (including iOS + Android support)
    
    - pacaur -S gvfs gvfs-afc gvfs-gphoto2 gvfs-mtp mtpfs thunar thunar-volman thunar-archive-plugin thunar-media-tags-plugin tumbler usbmuxd xarchiver 
    
    - Clipboard Manager
    
    - pacaur -S copyq clipit 
    
    - Notifications
    
    - pacaur -S dunst 
    
    - Launcher
    
    - pacaur -S bc pastebinit albert 
    
    -  Search (recoll may be better, will test if it ever becomes a need/problem)
    
    - pacaur -S tracker 
    
    - tracker daemon -s 
    
    - tracker status 
    
    - tracker-needle for search gui
    
    - pacaur -S ripgrep
    
    - Sound
    
    - pacaur -S alsa-utils pulseaudio pulseaudio-alsa pavucontrol pnmixer 
    
    ## **Browsers**
    
    - Chromium
    
    - pacuar -S chromium 
    
    - Google Chrome
    
    - pacaur -S google-chrome 
    
    - pacaur -S google-chrome-beta 
    
    - Firefox
    
    - pacaur -S firefox 
    
    - Firefox Developer (use Firefox dependencies)
    
    - the AUR is broken and we want regular updates anyway
    
    `wget https://download.mozilla.org/?product=firefox-devedition-latest-ssl&os=linux64&lang=en-US`
    
    - see also: https://download-installer.cdn.mozilla.net/pub/firefox/nightly/latest-mozilla-aurora/
    
    - tar xvfj firefox-{$version}.en-US.linux-x86_64.tar.bz2 
    
    - sudo mv firefox /opt/firefox-developer 
    
    -  sudo ln -s /opt/firefox-developer/firefox /usr/bin/firefox-developer 
    
    - Flash for Firefox
    
    - pacaur -S freshplayerplugin-git 
    
    - Chek version: http://www.adobe.com/software/flash/about/
    
    - H.264 for Firefox
    
    - pacaur -S gstreamer gst-libav gst-plugins-base gst-plugins-good gst-plugins-ugly 
    
    - about:config
    
    - media.gstreamer.enabled=true
    
    - media.mediasource.enabled=true
    
    - media.mediasource.mp4.enabled=true
    
    - media.mediasource.webm.enabled=true
    
    - Check support: https://www.youtube.com/html5
    
    - Firefox Developer Edition has issues w/ H.264
    
    - Google Talk
    
    - pacuar -S google-talkplugin 
    
    - Set Default Browser
    
    - xdg-settings set default-web-browser google-chrome-beta.desktop 
    
    - Settings are in ~/.config/mimeapps.list 
    
    - You can debug via:
    
    -  bash -x xdg-open http://www.google.com 
    
    - See [Default applications - ArchWiki](https://wiki.archlinux.org/index.php/Default_applications)
    
    ## **Development**
    
    - General
    
    - pacaur -S gvim 
    
    - make sure .vimrc is installed (see config)
    
    - git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim 
    
    - vim +PluginInstall +qall 
    
    - pacaur -S npm 
    
    - sudo npm install http-server -g 
    
    - pacaur -S racket 
    
    - sudo pip install httpie 
    
    - sudo pip install ipython[notebook] 
    
    - Lensley
    
    - sudo easy_install-2.7 pip 
    
    - sudo pip2 install envoy ll-xist==3.25 pycurl pyserial python-memcached 
    
    - pacaur -S imagemagick openjpeg2 
    
    - pacaur -S mysql-workbench 
    
    - VR
    
    - pacaur -S unity-editor 
    
    - pacaur -S osvr-core-git osvr-libfunctionality-git osvr-oculus-rift-git osvr-steamvr-git osvr-tracker-viewer-git 
    
    - ARM
    
    - pacaur -S debootstrap qemu-user-static binfmt-support 
    
    ## **WINE/1Password**
    
    - uncomment [multilib] in /etc/pacman.conf
    
    - pacaur -Syu 
    
    - pacaur -S wine winetricks lib32-alsa-lib lib32-alsa-plugins lib32-mpg123 lib32-libpulse lib32-gnutls samba 
    
    - winetricks allfonts 
    
    - wine 1Password-4.6.0.585.exe 
    
    - where 1Password... is the installer
    
    - To run 1Password
    
    - wine 'C:\Program Files (x86)\1Password 4\1Password.exe' 
    
    - see ~/.local/share/applications/wine/Programs/1Password/1Password 4.desktop 
    
    - Browser plugin
    
    - Disable signature validation in 1Password > Help > Advanced
    
    - [https://support.1password.com/code-signature/](https://support.1password.com/invalid-code-signature-win/)
    
    - Install as Normal (ie via Extension Stores)
    
    - To autostart 1Password Helper
    
    - Add to .config/openbox/autostart 
    
    - wine 'C:\Program Files (x86)\1Password 4\Agile1pAgent.exe' 
    
    - See also:
    
    - https://gist.github.com/matchy2/7c3c3eb82c5056d0fd59 
    
    - Protocol
    
    - https://discussions.agilebits.com/discussion/2936/chrome-extension-on-linux/p2
    
    - [1Password and Wine, safety? — 1Password Support Community](https://discussions.agilebits.com/discussion/38328/1password-and-wine-safety)
    
    - [Blog | 1Password](https://blog.agilebits.com/2015/06/17/1password-inter-process-communication-discussion/)
    
    - http://niels.kobschaetzki.net/blog/2014/07/10/1password-4-in-linux/
    
    - [New Product Request: 1Password for Linux [In Progress] - Page 9 — 1Password Support Community](https://discussions.agilebits.com/discussion/2846/new-product-request-1password-for-linux/p9)
    
    ## **Multimedia**
    
    - Images
    
    - pacaur -S eog gthumb qiv 
    
    - pacaur -S evince mcomix 
    
    - pacaur -S gimp
    
    - pacaur  -S okular
    
    - Music
    
    - pacaur -S clamz moc-svn mopidy mopidy-spotify spotify 
    
    - Spotify may have issues w/ the AUR (2017-04-25)
    
    `gpg --recv-keys --keyserver hkp://pgp.mit.edu D9C4D26D0E604491`
    
    `gpg --recv-keys --keyserver hkp://pgp.mit.edu 5CC908FDB71E12C2`
    
    `pacaur -S libopenssl-1.0-compat libcurl-openssl-1.0`
    
    `cd ~/.cache/pacaur/spotify`
    
    `git clean -fdx`
    
    `git pull origin # cheers agm28011997`
    
    `git checkout 226c803`
    
    - Reference:
    
    - https://aur.archlinux.org/packages/spotify/
    
    - Video
    
    - pacaur -S atomicparsley ffmpeg rtmpdump gnome-vfs gst-libav gst-plugins-bad gst-plugins-good libva-vdpau-driver libmtp lua-socket mpv vlc youtube-dl 
    
    - new versions of vlc may segfault w/o intel-ucode update
    
    ## **Slack**
    
    - pacaur -S slack-desktop 
    
    ## **Dropbox**
    
    - pacaur -S dropbox dropbox-cli thunar-dropbox 
    
    - Reference[:](https://wiki.archlinux.org/index.php/Dropbox) [Dropbox - ArchWiki](https://wiki.archlinux.org/index.php/Dropbox)
    
    - MAX file watches
    
    - echo fs.inotify.max_user_watches=100000 | sudo tee -a /etc/sysctl.conf; sudo sysctl -p 
    
    ## **Android Development**
    
    - Install
    
    - vi /etc/pacman.conf and enable [multilib] and [multilib-testing] 
    
    - pacaur -S android-sdk android-sdk-platform-tools android-sdk-build-tools android-studio android-udev 
    
    - infinality bundles preferred but maybe not available?
    
    - Permissions for sdk manager updates
    
    - sudo chown -R :lhl /opt/android-sdk 
    
    - sudo chmod -R g+w /opt/android-sdk 
    
    - Fix Fonts
    
    - sudo vi /opt/android-studio/bin/studio64.vmoptions 
    
    - -Dawt.useSystemAAFontSettings=on 
    
    - Reference: [Android - ArchWiki](https://wiki.archlinux.org/index.php/Android)
    
    ## **Steam**
    
    - pacaur -S steam 
    - requires multilib
    
    ## **Bluetooth**
    
    - pacaur -S bluez bluez-firmware bluez-libs bluez-utils pulseaudio-alsa pulseaudio-bluetooth 
    
    - pacaur -S blueman 
    
    - Notes
    
    - depending on your tlp settings, you may need to rfkill list and rfkill unblock bluetooth to enable Bluetooth. You can change settings in /etc/default/tlp 
    
    - Once bluetooth is enabled, blueman-applet works great for searching, pairing, and setting up devices as an audio sink.
    
    - See: http://askubuntu.com/questions/180744/how-to-enable-hard-blocked-bluetooth-in-thinkpad-edge-320
    
    - Reference
    
    - [Bluetooth - ArchWiki](https://wiki.archlinux.org/index.php/Bluetooth)
    
    - [Bluetooth headset - ArchWiki](https://wiki.archlinux.org/index.php/Bluetooth_headset)
    
    - [Blueman - ArchWiki](https://wiki.archlinux.org/index.php/Blueman)
    
    - [name change in progress: Bluetooth headphones and Arch Linux: the endless battle](http://vlsd.blogspot.com/2013/11/bluetooth-headphones-and-arch-linux.html)
    
    - Autostart (on boot)
    
    - [Bluetooth - ArchWiki](https://wiki.archlinux.org/index.php/Bluetooth#Auto_power-on_after_boot)
    
    - For advanced BT audio support use pulseaudio-modules-bt-git
    
    - https://aur.archlinux.org/packages/pulseaudio-modules-bt-git/
    
    - [GitHub - EHfive/pulseaudio-modules-bt: [Deprecated, see https://github.com/EHfive/pulseaudio-modules-bt/issues/154] Adds Sony LDAC, aptX, aptX HD, AAC codecs (A2DP Audio) support to PulseAudio on Linux](https://github.com/EHfive/pulseaudio-modules-bt)
    
    - https://bytee.net/blog/sony-mdr-1000x-on-linux
    
    - [Better Bluetooth sound quality on Linux | Brno hat](https://eischmann.wordpress.com/2019/02/11/better-bluetooth-sound-quality-on-linux/)
    
    Sony MDR-1000XM3 Setup
    
    `## Requires pulseaudio-modules-bt-git (w/ libldac)`
    
    `# echo 'load-module module-bluetooth-discover a2dp_config="ldac_eqmid=hq"' >> /etc/pulse/default.pa`
    
    `# echo 'load-module module-bluez5-discover a2dp_config="ldac_eqmid=sq"' >> /etc/pulse/default.pa`
    
    `$ pulseaudio -k; pulseaudio --start`
    
    `   `
    
    `# Reconnect w/ blueman or bluetoothctl`
    
    `   `
    
    `$ pactl list sinks | grep -e bluez -e a2dp_codec`
    
            `Name: bluez_sink.XX_XX_XX_XX_XX_XX.a2dp_sink`
    
            `Driver: module-bluez5-device.c`
    
            `Monitor Source: bluez_sink.XX_XX_XX_XX_XX_XX.a2dp_sink.monitor`
    
                    `bluetooth.a2dp_codec = "LDAC"`
    
                    `device.api = "bluez"`
    
                    `bluez.path = "/org/bluez/hci0/dev_XX_XX_XX_XX_XX_XX"`
    
                    `bluez.class = "0x240404"`
    
                    `bluez.alias = "WH-1000XM3"`
    
    ## Fonts
    
    `pacaur -S all-repository-fonts`
    
    `pacaur -S nerd-fonts-git`
    
    See also: https://aur.archlinux.org/packages/ttf-google-fonts-git/
    
    (updated too often to install)
    
    [GitHub - ryanoasis/nerd-fonts: Iconic font aggregator, collection, &amp; patcher. 3,600+ icons, 50+ patched fonts: Hack, Source Code Pro, more. Glyph collections: Font Awesome, Material Design Icons, Octicons, &amp; more](https://github.com/ryanoasis/nerd-fonts)
    
    ## Printing
    
    `pacaur -S cups cups-pdf`
    
    `systemctl enable org.cups.cupsd`
    
    `systemctl start org.cups.cupsd`
    
    `   `
    
    `### Add user to sys to be able to lpinfo as user (vigr, vigr -s)`
    
    `   `
    
    `# https://willhaley.com/blog/printing-in-arch-linux/`
    
    `# https://wiki.archlinux.org/index.php/CUPS/Troubleshooting#Bad_permissions`
    
    `/etc/udev/rules.d/10-dymo.rules`
    
    `SUBSYSTEMS=="usb", ATTRS{idVendor}=="0922", ATTRS{idProduct}=="1001", MODE="0664", GROUP="lp", OWNER="lhl"`
    
    `udevadm control --reload-rules`
    
    `# replug device`
    
    `# to check lsusb to get device bus etc, the ls -l /dev/bus/usb/[bus] to make sure permissions are correct`
    
    ## Electron Apps
    
    **Dropbox Paper**
    
    Papyrus
    
    **Wunderlist**
    
    Wunderlistux
    
    [GitHub - edipox/wunderlistux: An electron wrapper for wunderlist made with for Linux (specially for elementary OS)](https://github.com/edipox/wunderlistux)
    
    - Run installer script (be sure to review it yourself)
    
    `cd /usr/local/bin`
    
    `sudo ln -s /opt/wunderlistux/Wunderlistux`
    
    **Facebook Messenger**
    
    Messenger for Desktop
    
    [GitHub - aluxian/Messenger-for-Desktop: This is not an official Facebook product, and is not affiliated with, or sponsored or endorsed by, Facebook.](https://github.com/aluxian/Messenger-for-Desktop)
    
    Caprine
    
    [GitHub - sindresorhus/caprine: Elegant Facebook Messenger desktop app](https://github.com/sindresorhus/caprine)
    
    **Evernote**
    
    Whatever
    
    [GitHub - sbrshk/whatever: An unofficial Evernote desktop client for Linux](https://github.com/CellarD0-0r/whatever)
    
    ## **Config**
    
    - Setup .ssh keys
    
    - Clone private dotfiles repo
    
    - Checkout onto home/local volume in case /data doesn’t mount
    
    - Symlink config
    
    - mv .config .config.local 
    
    - ln -s dotfiles/common/config .config 
    
    # Maintenance
    
    ## wifi
    
    breaks w/ every kernel update
    
    `pacaur -S broadcom-wl` 
    
    `sudo modprobe wl`
    
    ## ncurses5-compat-libs
    
    if you have verification issues
    
    https://aur.archlinux.org/packages/ncurses5-compat-libs/
    
    `gpg --keyserver pgp.mit.edu --recv-keys F7E48EDB`
    
    Compton not working
    
    - glx issue, check w/ glxinfo | grep OpenGL to see what’s up
    - no glx, bwaa, is it the nvidia drivers?
    - try nvidia-beta nvidia-libgl-beta 
    - yep, that fixed it, isn’t that a bitch?
    
    ---
    
    # **TODO**
    
    - Clipboard Manager - function like ClipMenu
    
    - Clipit is not as nice as [ClipMenu for OS X](http://ClipMenu for OS X). [GPaste](https://github.com/Keruspe/GPaste) looks good but requires a bajillion packages (and then the AUR fails to build).
    
    - gpaste
    
    - pacaur -S gobject-introspection 
    
    - pacaur -S gpaste-git 
    
    - SSB
    
    - Make it easy to launch executables
    
    - Better work on the favicon.ico
    
    - Sound
    
    - Smartly adjust volume and output (headphone, speaker, bluetooth speaker)
    
    ---
    
    ​
    
    # **Extra Ref/WIP**
    
    ip link set enp0s25 up
    
    ip addr add 192.168.2.2/24 broadcast 192.168.2.255 dev enp0s25
    
    ip route add default via 192.168.2.1
    
    DNS
    
    [Domain name resolution - ArchWiki](https://wiki.archlinux.org/index.php/Resolv.conf)
    
    echo 'nameserver 8.8.8.8' >> /etc/resolve.conf
    
    **1Password**
    
    - 1Password Anywhere
    
    - put into rc.local:
    
    - /usr/bin/http-server -p 8000 /data/Dropbox/1Password.agilekeychain & 
    
    - vs keepass [url next</title><path fill="currentColor" d="M17 32.153l-2.121-2.122 12.15-12.15h-6.847v-3.002h11.97v11.97h-3.001v-6.847z" fill-rule="evenodd"></path></symbol><symbol viewbox="0 0 48 48" id="i-ban" xmlns="http://www.w3.org/2000/svg"><path d="M24 4C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm0 36c-8.84 0-16-7.16-16-16 0-3.7 1.27-7.09 3.37-9.8L33.8 36.63C31.09 38.73 27.7 40 24 40zm12.63-6.2L14.2 11.37C16.91 9.27 20.3 8 24 8c8.84 0 16 7.16 16 16 0 3.7-1.27 7.09-3.37 9.8z"></path></symbol><symbol viewbox="0 0 48 48" id="i-bell" xmlns="http://www.w3.org/2000/svg"><path d="M24 42a3 3 0 0 0 3-3h-6a3 3 0 0 0 3 3zm9.75-9v-8.25c0-4.613-3.203-8.46-7.5-9.48v-1.02A2.247 2.247 0 0 0 24 12a2.247 2.247 0 0 0-2.25 2.25v1.02c-4.298 1.02-7.5 4.867-7.5 9.48V33l-3 3v1.5h25.5V36l-3-3z"></path></symbol><symbol viewbox="0 0 48 48" id="i-calendar" xmlns="http://www.w3.org/2000/svg"><g fill="none" fill-rule="evenodd"><path d="M18 22h-4v4h4v-4zm8 0h-4v4h4v-4zm8 0h-4v4h4v-4zm4-14h-2V4h-4v4H16V4h-4v4h-2c-2.22 0-3.98 1.8-3.98 4L6 40c0 2.2 1.78 4 4 4h28c2.2 0 4-1.8 4-4V12c0-2.2-1.8-4-4-4zm0 32H10V18h28v22z" fill="#000" fill-rule="nonzero"></path><path d="M0 0h48v48H0z"></path></g></symbol><symbol viewbox="0 0 34 34" id="i-caret-circle-down-solid" xmlns="http://www.w3.org/2000/svg"><path d="M17 34C7.611 34 0 26.389 0 17S7.611 0 17 0s17 7.611 17 17-7.611 17-17 17zm.5-11.667L23 15H12l5.5 7.333z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-down" xmlns="http://www.w3.org/2000/svg"><path d="M14 19l10 10 10-10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-left" xmlns="http://www.w3.org/2000/svg"><path d="M29 14L19 24l10 10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-right" xmlns="http://www.w3.org/2000/svg"><path d="M19 34l10-10-10-10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-up" xmlns="http://www.w3.org/2000/svg"><path d="M14 29l10-10 10 10z"></path></symbol><symbol viewbox="0 0 15 15" id="i-categories" xmlns="http://www.w3.org/2000/svg"><path d="M11.5 0H15v3.5h-3.5zm0 5.75H15v3.5h-3.5zm0 5.75H15V15h-3.5zM5.75 0h3.5v3.5h-3.5zM0 11.5h3.5V15H0zm5.75 0h3.5V15h-3.5zm0-5.75h3.5v3.5h-3.5zM0 5.75h3.5v3.5H0zM0 0h3.5v3.5H0z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chart-bar" xmlns="http://www.w3.org/2000/svg"><path d="M33.333 12H14.667A2.666 2.666 0 0 0 12 14.667v18.666A2.666 2.666 0 0 0 14.667 36h18.666A2.666 2.666 0 0 0 36 33.333V14.667A2.666 2.666 0 0 0 33.333 12zM20 30.667h-2.667v-9.334H20v9.334zm5.333 0h-2.666V17.333h2.666v13.334zm5.334 0H28v-5.334h2.667v5.334z"></path></symbol><symbol viewbox="0 0 36 36" id="i-chart-bar-circle-solid" xmlns="http://www.w3.org/2000/svg"><path d="M18 36C8.059 36 0 27.941 0 18S8.059 0 18 0s18 8.059 18 18-8.059 18-18 18zm-4-11V15h-3v10h3zm5.5 0V11h-3v14h3zm5.5 0v-6h-3v6h3z"></path></symbol><symbol viewbox="0 0 48 48" id="i-check" xmlns="http://www.w3.org/2000/svg"><path d="M18 31.34L9.66 23l-2.83 2.83L18 37l24-24-2.83-2.83z"></path></symbol><symbol viewbox="0 0 13 13" id="i-check-circle-solid" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M6.662 12.5a6 6 0 1 0 0-12 6 6 0 0 0 0 12zm2.636-8.175L5.814 7.808 4.44 6.436l-.819.82 2.192 2.19 4.303-4.302-.82-.82z"></path></symbol><symbol viewbox="0 0 18 20" id="i-check-hexagon" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M2.129 3.939a3 3 0 0 0-1.54 2.62v7.27a3 3 0 0 0 1.54 2.62l5.254 2.93a3 3 0 0 0 2.922 0l5.254-2.93a3 3 0 0 0 1.539-2.62v-7.27a3 3 0 0 0-1.539-2.62l-5.254-2.93a3 3 0 0 0-2.922 0l-5.254 2.93zm10.6 2.157L7.155 11.67 4.959 9.474l-1.31 1.31 3.506 3.507 6.884-6.884-1.31-1.311z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-down" xmlns="http://www.w3.org/2000/svg"><path d="M33.17 16.67L24 25.84l-9.17-9.17L12 19.5l12 12 12-12z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-left" xmlns="http://www.w3.org/2000/svg"><path d="M31.83 14.83L29 12 17 24l12 12 2.83-2.83L22.66 24z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-right" xmlns="http://www.w3.org/2000/svg"><path d="M20 12l-2.83 2.83L26.34 24l-9.17 9.17L20 36l12-12z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-up" xmlns="http://www.w3.org/2000/svg"><path d="M24 16.5l-12 12 2.83 2.83L24 22.16l9.17 9.17L36 28.5z"></path></symbol><symbol viewbox="0 0 48 48" id="i-comment" xmlns="http://www.w3.org/2000/svg"><path d="M44 21.1c0 2.625-.893 5.05-2.679 7.276-1.785 2.225-4.21 3.983-7.276 5.273-3.066 1.29-6.414 1.935-10.045 1.935-1.042 0-2.12-.06-3.237-.181-2.946 2.64-6.369 4.465-10.267 5.476a16.71 16.71 0 0 1-2.545.498 1.028 1.028 0 0 1-.744-.222c-.2-.166-.32-.367-.38-.639s.112-.621.186-.734l.134-.204.157-.192.178-.204a325.263 325.263 0 0 1 1.462-1.64c.156-.174.387-.472.692-.895.305-.422.547-.807.726-1.154.178-.347.38-.792.602-1.335a14.52 14.52 0 0 0 .58-1.72c-2.336-1.343-4.177-3.002-5.524-4.979C4.673 25.483 4 23.363 4 21.1c0-1.96.528-3.835 1.585-5.623 1.056-1.788 2.478-3.33 4.263-4.628 1.786-1.298 3.914-2.327 6.384-3.09 2.47-.761 5.06-1.142 7.768-1.142 3.631 0 6.98.645 10.045 1.935 3.065 1.29 5.49 3.047 7.276 5.273C43.107 16.05 44 18.475 44 21.1zM18.859 32.806l.995-.892 1.328.144c.978.105 1.917.158 2.818.158 3.132 0 5.985-.55 8.582-1.643 2.532-1.065 4.478-2.475 5.885-4.228 1.315-1.639 1.939-3.334 1.939-5.183 0-1.848-.624-3.543-1.94-5.182-1.406-1.753-3.352-3.163-5.884-4.228-2.597-1.093-5.45-1.643-8.582-1.643-2.332 0-4.546.326-6.653.976-2.093.645-3.86 1.5-5.315 2.557-1.406 1.022-2.504 2.214-3.317 3.59-.756 1.28-1.12 2.573-1.12 3.93 0 1.585.466 3.055 1.439 4.482 1.043 1.53 2.49 2.835 4.376 3.919l2.005 1.152-.606 2.232a17.082 17.082 0 0 1-.683 2.024c-.202.49-.392.919-.573 1.29a20.395 20.395 0 0 0 5.306-3.455z"></path></symbol><symbol viewbox="0 0 48 48" id="i-compare-cards" xmlns="http://www.w3.org/2000/svg"><path d="M17.949 32.855c.39.383.861.683 1.393.87l-.945.253a2.385 2.385 0 0 1-2.92-1.686l-3.395-12.668a2.385 2.385 0 0 1 1.686-2.92l5.297-1.42-.247 1.42-4.575 1.199a1.192 1.192 0 0 0-.843 1.46l3.41 12.52c.158.59.55.77 1.139.686v.286zm-1.795-11.854a1.192 1.192 0 1 1-.617-2.303A1.192 1.192 0 0 1 16.154 21zm7.337-6.021a2.26 2.26 0 0 0-2.552 1.923L19.21 29.21a2.26 2.26 0 0 0 1.924 2.552l8.95 1.258a2.26 2.26 0 0 0 2.553-1.923l1.73-12.307a2.26 2.26 0 0 0-1.924-2.552l-8.95-1.258zm-.016-1.68l9.446 1.328a3.577 3.577 0 0 1 3.044 4.04l-1.826 12.987A3.577 3.577 0 0 1 30.1 34.7l-9.445-1.328a3.577 3.577 0 0 1-3.044-4.04l1.825-12.987a3.577 3.577 0 0 1 4.04-3.045zm.185 7.25a1.192 1.192 0 1 1 .332-2.36 1.192 1.192 0 0 1-.332 2.36zm3.542.498a1.192 1.192 0 1 1 .332-2.361 1.192 1.192 0 0 1-.332 2.361zm3.542.498a1.192 1.192 0 1 1 .332-2.361 1.192 1.192 0 0 1-.332 2.361z"></path></symbol><symbol viewbox="0 0 48 48" id="i-compress" xmlns="http://www.w3.org/2000/svg"><path d="M12.084 38.037l-2.121-2.121 7.908-7.908h-6.848v-3.002h11.97v11.97h-3V30.13l-7.909 7.908zM35.879 10L38 12.121l-7.908 7.909h6.847v3.001H24.97v-11.97h3.001v6.847L35.88 10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-control-bars" xmlns="http://www.w3.org/2000/svg"><path d="M12 30.667v2.666h8v-2.666h-8zm0-16v2.666h13.333v-2.666H12zM25.333 36v-2.667H36v-2.666H25.333V28h-2.666v8h2.666zm-8-16v2.667H12v2.666h5.333V28H20v-8h-2.667zM36 25.333v-2.666H22.667v2.666H36zM28 20h2.667v-2.667H36v-2.666h-5.333V12H28v8z"></path></symbol><symbol viewbox="0 0 48 48" id="i-copy" xmlns="http://www.w3.org/2000/svg"><path d="M6 10H2v32c0 2.21 1.79 4 4 4h32v-4H6V10zm36-8H14c-2.21 0-4 1.79-4 4v28c0 2.21 1.79 4 4 4h28c2.21 0 4-1.79 4-4V6c0-2.21-1.79-4-4-4zm0 32H14V6h28v28zm-8-8h-8v-4h4c2.21 0 4-1.79 4-4v-4c0-2.21-1.79-4-4-4h-8v4h8v4h-4c-2.21 0-4 1.79-4 4v8h12v-4z"></path></symbol><symbol viewbox="0 0 48 48" id="i-crown" xmlns="http://www.w3.org/2000/svg"><path d="M35.395 11C37.386 11 39 12.68 39 14.75c0 1.69-1.074 3.118-2.55 3.588l-2.724 13.157V37H14.492v-5.505l-2.706-13.092C10.19 18.018 9 16.53 9 14.75 9 12.68 10.614 11 12.605 11c.077.003.154 0 .232 0 1.991 0 3.605 1.68 3.605 3.75a3.803 3.803 0 0 1-1.318 2.9l3.346 2.976 3.399-3.044a3.807 3.807 0 0 1-1.241-2.832c0-2.07 1.614-3.75 3.605-3.75 1.99 0 3.604 1.68 3.604 3.75a3.8 3.8 0 0 1-1.372 2.945l3.283 2.931 3.358-2.979a3.803 3.803 0 0 1-1.315-2.897c0-2.07 1.614-3.75 3.604-3.75z"></path></symbol><symbol viewbox="0 0 48 48" id="i-ellipsis" xmlns="http://www.w3.org/2000/svg"><path d="M12 20c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4zm24 0c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4zm-12 0c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4z"></path></symbol><symbol viewbox="0 0 17 13" id="i-envelope" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M16.824 1.866c0-.825-.745-1.5-1.655-1.5H1.93c-.91 0-1.655.675-1.655 1.5v9c0 .825.745 1.5 1.655 1.5H15.17c.91 0 1.655-.675 1.655-1.5v-9zm-1.655 0l-6.62 3.75-6.619-3.75H15.17zm-6.62 5.25L1.93 3.366v7.5H15.17v-7.5l-6.62 3.75z"></path></symbol><symbol viewbox="0 0 16 16" id="i-exclamation-triangle" xmlns="http://www.w3.org/2000/svg"><path d="M0 14.91h16L8 1.09zm8.727-2.183H7.273v-1.454h1.454zm0-2.909H7.273V6.91h1.454z"></path></symbol><symbol viewbox="0 0 48 48" id="i-expand" xmlns="http://www.w3.org/2000/svg"><path d="M20.891 24.987l2.122 2.122-7.909 7.908h6.848v3.002H9.982v-11.97h3.001v6.847l7.908-7.909zm6.218-1.974l-2.122-2.122 7.909-7.908h-6.848V9.981h11.97v11.97h-3.001v-6.847l-7.908 7.909z"></path></symbol><symbol viewbox="0 0 48 48" id="i-eye" xmlns="http://www.w3.org/2000/svg"><path d="M24 9C14 9 5.46 15.22 2 24c3.46 8.78 12 15 22 15 10.01 0 18.54-6.22 22-15-3.46-8.78-11.99-15-22-15zm0 25c-5.52 0-10-4.48-10-10s4.48-10 10-10 10 4.48 10 10-4.48 10-10 10zm0-16c-3.31 0-6 2.69-6 6s2.69 6 6 6 6-2.69 6-6-2.69-6-6-6z"></path></symbol><symbol viewbox="0 0 128 128" id="i-facebook" xmlns="http://www.w3.org/2000/svg"><path d="M55.488 19.152c3.927-3.713 9.512-4.967 14.78-5.124 5.573-.05 11.143-.02 16.715-.017.022 5.838.024 11.677-.002 17.515-3.601-.007-7.205.009-10.806-.007-2.283-.14-4.628 1.578-5.043 3.826-.055 3.906-.02 7.815-.018 11.72 5.282.022 10.564-.006 15.845.014-.387 5.65-1.093 11.276-1.92 16.879-4.666.043-9.334-.005-13.999.024-.041 16.666.022 33.332-.032 49.999-6.93.028-13.863-.014-20.792.019-.132-16.668.01-33.345-.072-50.016-3.381-.035-6.764.024-10.144-.028.013-5.603.004-11.206.006-16.807 3.379-.041 6.76.008 10.138-.024.102-5.447-.103-10.9.107-16.343.338-4.31 1.992-8.653 5.237-11.63z"></path></symbol><symbol viewbox="0 0 48 48" id="i-feedback" xmlns="http://www.w3.org/2000/svg"><path d="M14.4 12h19.2a2.39 2.39 0 0 1 2.388 2.4L36 36l-4.8-4.8H14.4a2.4 2.4 0 0 1-2.4-2.4V14.4a2.4 2.4 0 0 1 2.4-2.4zm2.4 5.733v2.4h14.4v-2.4H16.8zm9.6 6v-2.4h-9.6v2.4h9.6z"></path></symbol><symbol viewbox="0 0 128 128" id="i-fire" xmlns="http://www.w3.org/2000/svg"><path d="M103.335 32.065a4.02 4.02 0 0 0-1.466-3.88 3.953 3.953 0 0 0-4.106-.504c-.346.15-8.475 3.908-11.593 14.926-.798 2.777-1.305 5.63-1.65 8.33-1.174-1.96-2.24-3.922-3.04-5.606-8.555-18.563-4.504-40.343-4.477-40.566a4.024 4.024 0 0 0-1.226-3.71 4.006 4.006 0 0 0-3.81-.898c-1.04.303-25.48 7.75-31.263 38.86-2.106 11.338-.827 22.38.88 29.727-2.506-1.7-4.718-4.147-6.93-7.606-3.252-5.144-5.73-14.408-5.757-14.5a3.967 3.967 0 0 0-3.33-2.952c-1.654-.178-3.2.592-4 2.013-.4.69-9.567 17.195-9.567 32.506C12 107.057 33.374 128 63.517 128c30.383 0 52.424-20.943 52.424-49.796 0-11.926-1.678-18.152-7.408-27.75-6.37-10.628-5.25-18.117-5.197-18.39z"></path></symbol><symbol viewbox="0 0 48 48" id="i-flag" xmlns="http://www.w3.org/2000/svg"><path d="M27.8 11L27 7H9v34h4V27h11.2l.8 4h14V11z"></path></symbol><symbol viewbox="0 0 48 48" id="i-globe" xmlns="http://www.w3.org/2000/svg"><path d="M24 4C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm-2 35.86C14.11 38.88 8 32.16 8 24c0-1.23.15-2.43.42-3.58L18 30v2c0 2.21 1.79 4 4 4v3.86zm13.79-5.07A3.974 3.974 0 0 0 32 32h-2v-6c0-1.1-.9-2-2-2H16v-4h4c1.1 0 2-.9 2-2v-4h4c2.21 0 4-1.79 4-4v-.83c5.86 2.37 10 8.11 10 14.83 0 4.16-1.6 7.94-4.21 10.79z"></path></symbol><symbol viewbox="0 0 128 128" id="i-google" xmlns="http://www.w3.org/2000/svg"><path d="M64.816 58.143V72.2h23.149c-.933 6.033-6.997 17.689-23.149 17.689C50.88 89.889 39.51 78.29 39.51 64c0-14.291 11.37-25.889 25.306-25.889 7.93 0 13.236 3.398 16.269 6.326L92.163 33.72C85.05 27.04 75.837 23 64.816 23 42.251 23 24 41.333 24 64s18.25 41 40.816 41C88.373 105 104 88.366 104 64.937c0-2.694-.292-4.744-.641-6.794H64.816z" fill-rule="evenodd"></path></symbol><symbol viewbox="0 0 48 48" id="i-happy-face" xmlns="http://www.w3.org/2000/svg"><path d="M23.982 6C33.936 6 42 14.064 42 24s-8.064 18-18.018 18C14.046 42 6 33.936 6 24S14.046 6 23.982 6zM24 31.2c-2.664 0-4.95-1.458-6.21-3.6h-3.006c1.44 3.69 5.022 6.3 9.216 6.3 4.194 0 7.776-2.61 9.216-6.3H30.21c-1.26 2.142-3.546 3.6-6.21 3.6zm6.3-9a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4zm-12.6 0a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4z"></path></symbol><symbol viewbox="0 0 21 19" id="i-heart" xmlns="http://www.w3.org/2000/svg"><path d="M19.615 6.433c0 5.31-9 11-9 11s-9-5.69-9-11c0-3.465 2-5 4.5-5s4.5 3 4.5 3 2-3 4.5-3 4.5 1.535 4.5 5z"></path></symbol><symbol viewbox="0 0 48 48" id="i-image" xmlns="http://www.w3.org/2000/svg"><path d="M15 19.857l6.429 7.727 9-11.584L42 31.429H6z"></path></symbol><symbol viewbox="0 0 48 48" id="i-image-solid" xmlns="http://www.w3.org/2000/svg"><path d="M42 38V10c0-2.21-1.79-4-4-4H10c-2.21 0-4 1.79-4 4v28c0 2.21 1.79 4 4 4h28c2.21 0 4-1.79 4-4zM17 27l5 6.01L29 24l9 12H10l7-9z"></path></symbol><symbol viewbox="0 0 48 48" id="i-info-circle" xmlns="http://www.w3.org/2000/svg"><path d="M22 34h4V22h-4v12zm2-30C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm0 36c-8.82 0-16-7.18-16-16S15.18 8 24 8s16 7.18 16 16-7.18 16-16 16zm-2-22h4v-4h-4v4z"></path></symbol><symbol viewbox="0 0 48 48" id="i-info-circle-solid" xmlns="http://www.w3.org/2000/svg"><path d="M24 4C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm2 30h-4V22h4v12zm0-16h-4v-4h4v4z"></path></symbol><symbol viewbox="0 0 48 48" id="i-link" xmlns="http://www.w3.org/2000/svg"><path d="M7.8 24c0-3.42 2.78-6.2 6.2-6.2h8V14h-8C8.48 14 4 18.48 4 24s4.48 10 10 10h8v-3.8h-8c-3.42 0-6.2-2.78-6.2-6.2zm8.2 2h16v-4H16v4zm18-12h-8v3.8h8c3.42 0 6.2 2.78 6.2 6.2 0 3.42-2.78 6.2-6.2 6.2h-8V34h8c5.52 0 10-4.48 10-10s-4.48-10-10-10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-neutral-face" xmlns="http://www.w3.org/2000/svg"><path d="M23.982 6C33.936 6 42 14.064 42 24s-8.064 18-18.018 18C14.046 42 6 33.936 6 24S14.046 6 23.982 6zM30.3 22.2a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4zm-12.6 0a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4zm.9 5.4v2.7h10.8v-2.7H18.6z"></path></symbol><symbol viewbox="0 0 48 48" id="i-pencil" xmlns="http://www.w3.org/2000/svg"><path d="M6 34.5V42h7.5l22.13-22.13-7.5-7.5L6 34.5zm35.41-20.41c.78-.78.78-2.05 0-2.83l-4.67-4.67c-.78-.78-2.05-.78-2.83 0l-3.66 3.66 7.5 7.5 3.66-3.66z"></path></symbol><symbol viewbox="0 0 48 48" id="i-plus" xmlns="http://www.w3.org/2000/svg"><path d="M38 26H26v12h-4V26H10v-4h12V10h4v12h12z"></path></symbol><symbol viewbox="0 0 36 36" id="i-plus-circle" xmlns="http://www.w3.org/2000/svg"><path d="M18 35C8.611 35 1 27.389 1 18S8.611 1 18 1s17 7.611 17 17-7.611 17-17 17zm0-1.889c8.346 0 15.111-6.765 15.111-15.111S26.346 2.889 18 2.889 2.889 9.654 2.889 18 9.654 33.111 18 33.111zm1.133-20.778v4.534h4.534v2.266h-4.534v4.534h-2.266v-4.534h-4.534v-2.266h4.534v-4.534h2.266z"></path></symbol><symbol viewbox="0 0 48 48" id="i-price-drop" xmlns="http://www.w3.org/2000/svg"><title>price drop](http://www.slant.co/topics/900/compare/~lastpass_vs_1password_vs_keepass)
    
    - https://itunes.apple.com/en/app/minikeepass-secure-password/id451661808?mt=8
    
    - http://keepass.info/plugins.html
    
    ## **USB 3 Drive Troubleshooting**
    
    Issues appear to be w/ the USB port itself…
    
    - If experiencing hangs while transferring files, this may be due to bugs with the UAS (USB Attached SCSI) system
    
    - debug (see hangups/resets) w/ journalctl -f 
    
    - Disable the UAS module
    
    - sudo echo ‘blacklist uas’ > /etc/modprobe.d/usb3-drives.conf 
    
    - See also:
    
    - http://forum.siduction.org/index.php?topic=5400.0
    
    - [uas problem in linux 3.15.1, need advice on the problem [SOLVED] / Kernel &amp; Hardware / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=183190)
    
    - [Arch Linux ARM &bull; View topic - [solved]system hang after attached USB hard disk](http://archlinuxarm.org/forum/viewtopic.php?f=53&t=7854) 
    
    - http://electronicdesign.com/embedded/whats-difference-between-usb-uasp-and-bot
    
    http://blog.goodstuff.im/1password
    
    [GitHub - asianmack/1password-anywhere: Chrome Extension for 1Password Anywhere use on Chromebooks—requires Dropbox authentication](https://github.com/asianmack/1password-anywhere)
    
    [GitHub - Gyran/chrome-1passwordanywhere-extension: use 1Passwordanywhere to use your 1Passwords on any platform](https://github.com/Gyran/chrome-1passwordanywhere-extension)
    
    [1Password Support](https://learn2.agilebits.com/1Password4/Security/keychain-design.html)
    
    [GitHub - openpassword/blimey](https://github.com/openpassword/blimey)
    
    [GitHub - robbiev/multipass-chrome: Unofficial 1Password Chrome extension](https://github.com/robbiev/multipass-chrome)
    
    http://www.lucianofiandesio.com/1password-in-linux
    
    **Network Sharing**
    
    [NetworkManager - ArchWiki](https://wiki.archlinux.org/index.php/NetworkManager)
    
    dnsmasq
    
    [Advanced traffic control - ArchWiki](https://wiki.archlinux.org/index.php/Advanced_traffic_control)
    
    [Arch Linux - netbrake 0.2-7 (x86_64)](https://www.archlinux.org/packages/community/x86_64/netbrake/)
    
    http://freecode.com/projects/pyshaper/
    
    **Wunderlist**
    
    **Evernote**
    
    - pacaur -S nixnote-beta 
    
    [http://www.geeknote.me/](http://www.geeknote.me/)
    
    geeknote-improved-git
    
    - pacaur -S lib32-gnutls samba 
    
    - Notes:
    
    - [Missing or broken libgnutls library | Knowledge Base | CodeWeavers](https://www.codeweavers.com/support/wiki/diag/missinglibgnutls)
    
    - [[SOLVED] ntlm_auth errors / Networking, Server, and Protection / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=164320)
    
    **SSB**
    
    https://aur.archlinux.org/packages/fogger-bzr/
    
    [GitHub - rubiojr/bottles: Turn Your Web Apps into Real Linux Apps :)](https://github.com/rubiojr/bottles)
    
    Übersicht for Linux
    
    [Übersicht](http://tracesof.net/uebersicht/)
    
    [Conky-like Desktop Info Application With Html Support (gtk-desktop-info) [Ubuntu / Linux] ~ Web Upd8: Ubuntu / Linux blog](http://www.webupd8.org/2009/04/conky-like-desktop-info-application.html)
    
    https://launchpad.net/~m-buck/+archive/ubuntu/gtk-desktop-info
    
    https://code.launchpad.net/~m-buck/+junk/gtk-desktop-info
    
    http://ubuntuforums.org/showthread.php?t=1010808
    
    http://bloc.eurion.net/archives/2009/standalone-pygtk-desktop-widgets/
    
    Almost works...
    
    Dead project.
    
    https://launchpad.net/screenlets
    
    [Screenlets - Wikipedia](https://en.wikipedia.org/wiki/Screenlets)
    
    - screenlets
    
    - pacaur -S python2-feedparser python2-pillow python2-pytz python2-numpy screenlets screenlets-pack-basic 
    
    - sudo gdk-pixbuf-query-loaders --update-cache 
    
    - sudo gtk-update-icon-cache -t -f /usr/share/icons/hicolor 
    
    byobu++ 
    
    automated terminal management and history
    
    Power Management
    
    [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Power_management_with_systemd)
    
    [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Sleep_hooks)
    
    See also:
    
    https://github.com/uncon/wiki/blob/master/arch_linux/xps13.md
    
    Figure out
    
    [Openbox - ArchWiki](https://wiki.archlinux.org/index.php/Openbox#obm-xdg)
    
    LemonBar
    
    https://www.linux.org.ru/gallery/11843658.png 
    
    ![](http://i.imgur.com/cVPylyx.png)
    
    http://i.imgur.com/cVPylyx.png 
    
    [Lemonbar - ArchWiki](https://wiki.archlinux.org/index.php/Lemonbar)
    
    Aliases
    
    https://www.reddit.com/r/archlinux/comments/3sh9q4/what_aliasesbash_functions_do_you_use_to_that/
    
    Fixing Tearing
    
    this seems to work: [[SOLVED] Tearless compositing. / Applications &amp; Desktop Environments / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=161403)
    
    see also:
    
    [[SOLVED] Nvidia tearing / Applications &amp; Desktop Environments / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=173890)
    
    [[SOLVED] Nvidia Geforce GTX 970 Screen Tearing / Applications &amp; Desktop Environments / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=199445)
    
    [graphics - Why is video tearing such a problem in Linux? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/182801/why-is-video-tearing-such-a-problem-in-linux)
    
    Evernote w/ Wine
    
    // 
    
    // winetricks wininet
    
    // [Evernote Cannot Connect To Internet - WineHQ Forums](https://forum.winehq.org/viewtopic.php?p=74609)
    
    pacaur -S lib32-openssl098
    
    pacaur -S openssl098
    
    // http://comments.gmane.org/gmane.comp.emulators.wine.bugs/396702
    
    Time Zone switching
    
    [Time - ArchWiki](https://wiki.archlinux.org/index.php/time)
    
    `timedatectl set-timezone America/Los_Angeles`
    
    ## Suspend on Idle
    
    `pacaur -S xautolock`
    
    `   `
    
    `Add to .xinitrc`
    
    `xautolock -time 15 -locker 'systemctl suspend' -notify [margin] -notifier [notifier] &`
    
    `   `
    
    [Allow users to shutdown - ArchWiki](https://wiki.archlinux.org/index.php/Allow_users_to_shutdown)
    
    Don’t Lock if watching video:
    
    - locker calls script
    
    - script checks for video playing or app whitelist
    
    - fullscreen
    
    - [x11 - How do I find out the window name of fullscreen internet content (eg Flash)? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/251318/how-do-i-find-out-the-window-name-of-fullscreen-internet-content-eg-flash)
    
    - or just when sound is active
    
    `cat /proc/asound/card*/pcm*/sub*/status | grep RUNNING`
    
    `pacmd list-sink-inputs`
    
    - [bash - How to detect that the sound is currently playing in Linux? - Stack Overflow](http://stackoverflow.com/questions/17404443/how-to-detect-that-the-sound-is-currently-playing-in-linux)
    
    - http://superuser.com/questions/393448/detecting-audio-playing-in-a-bash-script
    
    - [linux - Testing if audio devices / sound cards are currently playing? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/61337/testing-from-a-script-if-audio-devices-are-in-silent)
    
    - file operation
    
    - dstat? - raw amount
    
    - atop or iotop for process
    
    - Another option is to use: sudo iotop -aoP 
    
    `-a    Will show accumulated output`
    
    `-o    Will only output` 
    
    `-P    Will only show processes instead of threads`
    
    - This program will tell you how much a process has written to disk and read from disk since iotop was started.
    
    - http://serverfault.com/questions/169676/howto-check-disk-i-o-utilisation-per-process
    
    - [Zeitgeist - ArchWiki](https://wiki.archlinux.org/index.php/Zeitgeist)
    
    - [How to check progress of running cp? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/66795/how-to-check-progress-of-running-cp)
    
    - [bash - How, in a script, can I determine if a file is currently being written to by another process? - Ask Ubuntu](http://askubuntu.com/questions/14252/how-in-a-script-can-i-determine-if-a-file-is-currently-being-written-to-by-ano)
    
    - [linux - Determine if file is in the process of being written upon? - Server Fault](http://serverfault.com/questions/415596/determine-if-file-is-in-the-process-of-being-written-upon)
    
    - [process - How can I pause/resume rsync - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/5959/how-can-i-pause-resume-rsync)
    
    - [linux - Move file but only if it&#39;s closed - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/176387/move-file-but-only-if-its-closed)
    
    [html - How can I determine if HTML5 player is running in browser? - Stack Overflow](http://stackoverflow.com/questions/17020031/how-can-i-determine-if-html5-player-is-running-in-browser)
    
    Adapt [lightsOn/lightsOn.sh at master · iye/lightsOn · GitHub](https://github.com/iye/lightsOn/blob/master/lightsOn.sh)
    
    https://aur.archlinux.org/packages/caffeine-ng
    
    https://gist.github.com/boarpig/8118854
    
    suspend/hibernate
    
    [Archlinux enabling hibernation - Programmable Production](http://blog.programmableproduction.com/2016/02/22/ArchLinux-Powermanagement-Setting-Hibernate/)
    
    [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Hybrid_sleep)
    
    [Laptop - ArchWiki](https://wiki.archlinux.org/index.php/Laptop#Power_management)
    
    [ArchWiki:Archive - ArchWiki](https://wiki.archlinux.org/index.php/hibernate-script)
    
    https://feeding.cloud.geek.nz/posts/creating-a-modern-tiling-desktop-environment-using-i3/
    
    [Hibernate when i press power button / Newbie Corner / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=150867)
    
    [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Delayed_hibernation_service_file)
    
    Notifications
    
    [GitHub - sboli/twmn: A notification system for tiling window managers](https://github.com/sboli/twmn)
    
    notify-send
    
    [11.04 - The notify-send bubble looks ugly with openbox. (yellow, black and non transparent) - Ask Ubuntu](http://askubuntu.com/questions/65184/the-notify-send-bubble-looks-ugly-with-openbox-yellow-black-and-non-transpare)
    
    http://www.knopwob.org/dunst/screenshots.html
    
    [GitHub - halhen/statnot: Status / Notification system for lightweight Window Managers](https://github.com/halhen/statnot)
    
    Moom/Resizer
    
    - easy commands / help/kb shortcut to resize windows, smaller, left half etc
    
    Styling Notifications
    
    [Themes/Stendhal at master · tatou-tatou/Themes · GitHub](https://github.com/tatou-tatou/Themes/tree/master/Stendhal)
    
    https://www.reddit.com/r/unixporn/comments/3eqxba/i3gaps_gruvbox_inspired/
    
    http://dotshare.it/dots/1013/
    
    [GitHub - zachbwh/bspwm_rice: My configs that I use for my bspwm environment](https://github.com/zachbwh/bspwm_rice)
    
    [GitHub - atweiden/dotfiles: Dotfiles](https://github.com/atweiden/dotfiles)
    
    https://github.com/knopwob/dunst/issues/114  
    
    [knopwob/dunst#114](https://github.com/knopwob/dunst/issues/114)
    
    https://nildeala.fr/2013/02/16/dunst-notifications-minimalistes-et-elegantes.html
    
    https://www.reddit.com/r/unixporn/comments/3otrjh/i3gaps_got_bored_of_using_the_gruvbox_setup_for/
    
    [GitHub - TomboFry/dotfiles: [WIP] XTerm/urxvt/st, Oh-my-Zsh, Vim](https://github.com/TomboFry/dotfiles)
    
    https://plus.google.com/106152149097741431219/posts/f48dhBiRtpg
    
    https://m.reddit.com/r/unixporn/comments/46g091
    
    http://www.gulfweb.net/rlwalker/astronomy/calendar/GoogleCalendarSearchCommandLine.htm
    
    [GitHub - magdeoz/dotfiles: dotfiles, bspwm, lemobar, ranger, X](https://github.com/magdeoz/i3-Arch-config)
    
    [dotbot-user-study/jubnzv-dotfiles_install.conf.yaml at master · casey/dotbot-user-study · GitHub](https://github.com/casey/dotbot-user-study/blob/master/configs/jubnzv-dotfiles_install.conf.yaml)
    
    ## sudoers.d
    
    - Can’t have a ‘.’ in the filename
    
    - Need to be chmod a+x along path
    
    - need to be own by rootArch Linux Install
      Personal Install Guide/Notes. May be useful for you if you are experienced w/ Linux
      
      Create a USB Boot Stick
      
      - Download ISO
        
        - From: https://www.archlinux.org/download/
        - Directly: https://mirrors.kernel.org/archlinux/iso/latest/
      
      - Check Signature
        
        - `gpg --verify archlinux-xxx.iso.sig archlinux-xxx.iso` 
      
      - Write to USB stick
        
        - `lsblk -l` 
        
        - `dd bs=4M if=archlinux.iso of=/dev/sdb && sync` 
          
          - run as root
          
          - `/dev/sdb` should be USB drive
          
          - you can double check device w/ `fdisk -l` 
          
          - Docs: https://wiki.archlinux.org/index.php/USB_flash_installation_media#In_GNU.2FLinux
      
      ----------
      
      Initial Boot and Getting into New System
      
      - See Reference
        
        - https://wiki.archlinux.org/index.php/Installation_guide
          - High level, bare bones
        - https://wiki.archlinux.org/index.php/Beginners'_guide
          - More detailed, but lots of links
        - http://www.cdavis.us/wiki/index.php/Arch_Linux_Install_Guide
          - A complete personal guide
      
      - Get a network connection
        
        - `ip link` to get device
        - `systemctl restart dhcpcd.service` for hardline
        - WiFi (uses `iwctl`)
          - `device list`
          - `station [wlan0] scan`
          - `station [wlan0] get-networks`
          - `station [wlan0] connect [SSID]`
        - See: https://wiki.archlinux.org/title/installation_guide#Connect_to_the_internet
      
      - Make sure your clock is OK
        
        - `timedatectl set-ntp true` 
        - `timedatectl status` 
      
      - Figure out your storage devices
        
        - Blah blah blah: https://wiki.archlinux.org/index.php/Beginners'_guide#Prepare_the_storage_devices
        - `lsblk -f` 
        - `fdisk -l` 
        - `cfdisk` 
      
      - Make File Systems and Mount
        
        - Traditional swap + ext4 + swap
          
          - `mkfs.ext4 /dev/sda2` 
          - `mkswap /dev/sda3` 
          - `swapon /dev/sda3` 
          - `mount /dev/sda2 /mnt` 
          - `mkdir -p /mnt/boot` 
          - `mkfs.fat -F32 /dev/sda1` (make sure partition type is set to EFI System in cfdisk)
          - `mount /dev/sda1 /mnt/boot` 
            - EFI partition
        
        - Encrypted BTRFS + encrypted swap
          
          - `cfdisk` to gpt and make volumes
          - `mkfs.vfat -F32 -n "EFI" /dev/nvme0n1p1`
          - `mkswap -L swap /dev/nvem0n1p2`
          - `cryptsetup luksFormat /dev/nvme0n1p3`
            cryptsetup open /dev/nme0n1p3 btrfs
            mkfs.btrfs -L "arch" /dev/mapper/btrfs
            mount /dev/mapper/btrfs /mnt
            mount /dev/mapper/btrfs /mnt
            cd /mnt
        
        - See: 
          
          - https://www.bassamsaeed.ca/posts/encrypted-btrfs-archlinux/
          - https://wiki.archlinux.org/title/Dm-crypt/Device_encryption
          - https://gist.github.com/gutoandreollo/e12455886149a6c85a70
        
        - Make sure your arch key ring is up to date
          
          - `pacman -S`
          - `pacman -S archlinux-keyring` 
      
      - Install the base system
        
        - `pacstrap -i /mnt base base-devel` linux linux-firmware linux-headers amd-ucode Intel-ucode 
      
      - Generate fstab (w/ UUID)
        
        - `genfstab -U /mnt > /mnt/etc/fstab` 
        - `cat /mnt/etc/fstab` 
      
      - chroot
        
        - `arch-chroot /mnt /bin/bash` 
      
      In New System (chroot)
      
      - Select a mirror
        
        - `pacman -S reflector rsync` 
          - https://wiki.archlinux.org/index.php/Reflector
          - `reflector --verbose --country 'United States' -l 200 -p http --sort rate --save /etc/pacman.d/mirrorlist` 
      
      - Update
        
        - `pacman -Syu` 
        - `pacman -Sy fish vim` 
        - `cd /usr/bin; rm vi; ln -s vim vi` 
      
      - Locale
        
        - `vi /etc/locale.gen` and uncomment `en_US.UTF-8 UTF-8` 
        - `locale-gen` 
        - `echo LANG=en_US.UTF-8 > /etc/locale.conf` 
      
      - Time
        
        - `ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime` 
        - `hwclock --systohc --utc` 
      
      - Hostname
        
        - `echo '{$hostname}' > /etc/hostname`  
      
      - Root
        
        - `passwd` 
      
      - Boot Loader
        
        - systemd-boot (gummiboot)
          
          - `bootctl —path=/boot install` 
          
          - `vi /boot/loader/entries/arch.conf` 
            
                  - title          Arch Linux
                  - linux          /vmlinuz-linux
                  - initrd         /initramfs-linux.img
                  - options        root=/dev/sda2 rw
          
          - `vi /boot/loader/loader.conf` 
            
                  - timeout 3
                  - default arch
        
        - Notes
          
          - $esp = /boot if you’ve mounted things as I have (should be where the EFI folder is)
          - you need to boot from the boot stick as UEFI I order for UEFI to work
          - See also: https://wiki.archlinux.org/index.php/Archboot
          - You could use grub but it’s more of a PITA
            - GRUB UEFI - refuses to boot properly…
              - `pacman -S dosfstools grub os-prober efibootmgr` 
              - `grub-install —target=x86_64-efi —efi-directory=/boot —bootloader-id=grub —recheck` 
              - `grub-mkconfig -o /boot/grub/grub.cfg` 
              - `efibootmgr -v` 
      
      - Network Setup
        
        - Here’s a basic thing you could do:
          - Wired on startup
            - `systemctl enable dhcpcd` 
          - Wireless
            - `pacman -S dialog` 
            - `wifi-menu` 
        - To simply start up the network once
          - `ip link`  to get your network devices
          - `ip link set {$interface_name} up`  to bring it up
          - `dhcpcd {$interface_name}`  to get a dhcp lease
        - Lets save ourselves some trouble and set up NetworkManager now though (otherwise you will need to `systemctl --type=service` and `systemctl disable` other network services)
        - `pacman -S networkmanager` 
        - `sudo systemctl enable NetworkManager` 
        - `sudo systemctl start NetworkManager` 
      
      - Network Accessibility
        
        - `pacman -S openssh`
        - `systemctl enable sshd`
        - `systemctl start sshd`
        - `pacman -S avahi nss-mdns` 
        - `vi /etc/nsswitch.conf` and append mdns to the `hosts:` line
        - `sudo systemctl enable avahi-daemon.service` 
        - `sudo systemctl start avahi-daemon.service` 
        - Reference: https://wiki.archlinux.org/index.php/Avahi
      
      - Install optional Packages
        
        - Honestly, we can do most of the stuff we know we want or need now, or we can just reboot and do w/ it once we’re not in chroot (make a user of course)
      
      - Reboot
        
        - `exit` 
        - `umount -R /mnt` 
        - `reboot` 
      
      ----------
      
      Create a Local User
      
      - Reference
        - https://wiki.archlinux.org/index.php/Users_and_groups
      - `useradd -m -G wheel -s /usr/bin/fish lhl` 
      - `passwd lhl` 
      - `visudo` 
        - uncomment `%``wheel` `ALL=(ALL) ALL` 
      
      Install pacaur for Package Management
      
      - `makepkg` won’t run as root so you need to make a local user first
      - Reference
        - See: http://www.cdavis.us/wiki/index.php/Arch_Linux_Install_Guide#Installing_from_AUR
        - https://aur.archlinux.org/packages/cower/
        - https://aur.archlinux.org/packages/pacaur/
      - Set up keys so packages will build
        - `gpg —list-keys` 
          - makes sure your current user has a gpg database
        - `echo ‘keyring /etc/pacman.d/gnupg/pubring.gpg’ >> ~/.gnupg/gpg.conf` 
        - Reference
          - https://bbs.archlinux.org/viewtopic.php?pid=1188316#p1188316
      - Get Packages (as user)
        - `sudo pacman -S git wget curl perl yajl expac bash-completion` 
        - cower
          wget https://aur.archlinux.org/cgit/aur.git/snapshot/cower.tar.gz
          tar xvfz cower.tar.gz
          cd cower
          makepkg
          sudo pacman -U cower-{$version}.pkg.tar.xz 
          - No longer needed but if you need to add keys…
            - $ gpg --recv-key 1EB2638FF56C0C53
            - gpg: key F56C0C53: public key "Dave Reisner <d@falconindy.com>" imported
            - gpg: no ultimately trusted keys found
            - gpg: Total number processed: 1
            - gpg:               imported: 1
            - makepkg requires `/usr/bin/core_perl` in the path
              - bash `export PATH=/usr/bin:/usr/local/bin:/usr/bin/core_perl` 
              - fish `set PATH /usr/bin /usr/local/bin /usr/bin/core_perl` 
        - pacaur
          wget https://aur.archlinux.org/cgit/aur.git/snapshot/pacaur.tar.gz
          tar xvfz pacaur.tar.gz
          cd pacaur
          makepkg
          sudo pacman -U pacaur-{$version}.pkg.tar.xz 
      - We can now use `pacaur` instead of pacman to install both official arch and unofficial AUR packages.
      
      NTFS Drive Mounting
      
      NTFS is the best choice for data drives as it is the only modern FS that has support on Linux, OSX, and Windows.
      
      - `pacaur -S ntfs-3g` 
      - NTFS doesn’t support POSIX permissions well for cross-platform mounts
      - Will fail to mount rw if there’s leftover metadata or other issues, usually fixable by `ntfsfix` 
        - Rather than adding to fstab, better to use a custom script for mounting which will try to run ntfsfix (called via rc.local systemd oneshot - see rc.local section)
        - See also: https://sudopacman.wordpress.com/2015/01/09/dont-use-ntfsfix-in-linux-just-turn-off-fast-boot-in-windows/
      - Reference: https://wiki.archlinux.org/index.php/NTFS-3G
      
      Other File Systems
      
      - `pacaur -S btrfs-progs dosfstools exfat-utils f2fs-tools fuse-exfat gdisk gpart gparted ms-sys mtools nilfs-utils` 
      - Note Linux can only mount journaled HFS+ partitions as read-only
      
      rc.local w/ systemd
      
      - Use: http://notes.ponderworthy.com/rclocal-in-arch-linux-systemd
        - `/etc/systemd/system/rc-local.service` can't be symlink, doesn’t work, don't know why
      - `sudo systemctl enable rc-local.service` 
      - Make sure `/etc/rc.local` is an executable script (this can be a symlink)
      - Alternatively: https://aur.archlinux.org/packages/rc-local/
      
      NTP
      
      systemd-timesyncd might not work w/o systemd-networkd - this doesn’t necessarily play well with networkmanager 
      
      - `sudo timedatectl set-ntp true` 
      - `sudo timedatectl status` 
      - Uncomment NTP in `/etc/systemd/timesyncd.conf`  if necessary
      - Reference
        - https://wiki.archlinux.org/index.php/Systemd-timesyncd
        - https://github.com/systemd/systemd/issues/798
        - http://xmodulo.com/switch-from-networkmanager-to-systemd-networkd.html
        - https://wiki.archlinux.org/index.php/systemd-networkd
      
      Alternative
      
      - `pacaur -S ntpdate`
      - `sudo ntpdate -s time.nist.gov`
      
      CPU Drivers
      
      - Intel
        
        - `pacaur -S intel-ucode` 
      
      - AMD
        
        - `pacaur -S amd-ucode`
      
      - Grub
        
        # grub-mkconfig -o /boot/grub/grub.cfg
      
      - gummiboot
        
        - Add `initrd  /intel-ucode.img` before other initrd in `/boot/loader/entries/arch.conf` 
      
      Power Management
      
      If laptop:
      
      - `pacaur -S ethtool lm_sensors lsb-release smartmontools tlp tp_smapi x86_energy_perf_policy` 
      - `pacaur -S powertop` 
      - `sudo systemctl enable tlp.service` 
      - `sudo systemctl enable tlp-sleep.service` 
      - `sudo tlp start` 
      - Stats
        - 4.6W idle w/ Lenovo X250 (i7-5600 2.6GHz, 8GB RAM, 512GB SSD) @ 30% backlight, 5GHz Wifi (70/70 quality, -22dB)
          - https://mjg59.dreamwidth.org/34868.html
            - Wait for v4.2 kernel for better power? currently when idle, state is in pc6, 0% pc7
          - `powertune --auto-tune` increases discharge rate for some reason, but worth testing
      - Reference
        - https://wiki.archlinux.org/index.php/TLP
        - https://wiki.archlinux.org/index.php/Power_management
        - https://www.reddit.com/r/thinkpad/comments/3gpmqc/tlppowertop_optimizations_and_suspend_to_ram_linux/
      
      Wifi Drivers
      
      If you have weird hardware, this may be an issue…
      
      - Reference
        - https://wiki.archlinux.org/index.php/Wireless_network_configuration
        - https://wiki.archlinux.org/index.php/Broadcom_wireless
      - Find out what HW you have
        - `lspci -k` for PCI, or for USB `lsusb -v` 
      - Broadcom
        - While there are open source drives, `broadcom-wl` (restricted) is supposedly the most stable. You will need to wait until setting up pacaur to install those (dkms version makes kernel upgrades less likely to break things) 
        - `pacaur -S broadcom-wl-dkms` 
          - If you don’t have wired ethernet or a USB wireless interface you will need to use the offline installation instructions:
            - https://wiki.archlinux.org/index.php/Broadcom_wireless
        - `modprobe wl` 
      - Realtek
        - Some Realtek drivers should be in the mainline kernel. If not
        - `pacaur -S dkms linux-headers` 
        - Search for appropriate drivers https://aur.archlinux.org/packages/?O=0&SeB=nd&K=realtek&outdated=&SB=n&SO=a&PP=50&do_Search=Go
      - Kernel Upgrades
        - Regular
          - `pacaur -S broadcom-wl` 
          - `sudo modprobe wl` 
        - DKMS
          - While dkms is listed as less likely to break things, this hasn’t been the case for me. If you upgrade the kernel, you will probably want to `pacuar -R broadcom-wl-dkms` and `pacaur -S broadcom-wl-dkms` to reinstall before rebooting
          - If not you probably can do the following:
            - `dkms status` 
            - `sudo dkms remove broadcom-wl/6.30.233.271 --all` 
              - this should be whatever version is listed
            - `sudo dkms build broadcom-wl/6.30.233.271` 
            - `sudo dkms install broadcom-wl/6.30.233.271` 
            - `sudo systemctl restart dkms.service` 
            - `modprobe wl` 
              - If this doesn’t work a reboot might help
        - If that doesn’t work, you’re going to need to want to either remove/install `broadcom-wl-dkms` from a hard line or copy the package over sneakernet. Terrible I know. 
      
      Video Card Drivers
      
      - `lspci | grep VGA` 
      - Intel
        - `pacaur -S xf86-video-intel` 
      - Nvidia
        - `pacaur -S nvidia nvidia-libgl nvidia-settings nvidia-utils cuda`  
        - Reference: https://wiki.archlinux.org/index.php/NVIDIA
      - AMD
        - `pacaur -S amdgpu-pro` 
        - `yay -S xf86-video-amdgpu`
        - OpenCL stuff
          - `pacaur -S opencl-headers ocl-icd opencl-amd amdapp-sdk` 
            - You may need to `pacaur -Se amdapp-sdk` and fix a dangling symlink: https://github.com/cviebig/arch-aur-amdapp-sdk/commit/97fde4b432ff2bdda186da4d81bc24a2241111a9
        - Reference
          - https://wiki.archlinux.org/index.php/AMDGPU
      
      Basic Apps
      
      - `pacaur -Syu` 
      - `pacaur -S cpio lbzip2 links lsof lzop mlocate net-tools openssh p7zip rsync sift the_silver_searcher time unace unrar unzip wireless_tools xz zip` 
      - `pacaur -S bind-tools` 
      - `pacaur -S python2 python2-setuptools` 
      - `sudo easy_install-2.7 pip` 
      - `pacaur -S python python-setuptools` 
      - `sudo easy_install pip` 
      - CLI niceness
        - `pacaur -S fish` 
        - `chsh -s /usr/bin/fish` 
        - `pacaur -S byobu` 
        - `sudo pip install powerline-status psutil` 
        - `pacaur -S python-pygit2` 
      - mdns
        - `pacaur -S avahi nss-mdns` 
        - `vi /etc/nsswitch.conf` and append mdns to the `hosts:` line
        - `sudo systemctl enable avahi-daemon.service` 
        - `sudo systemctl start avahi-daemon.service` 
        - Reference: https://wiki.archlinux.org/index.php/Avahi
      - Arch feedback
        - `pacaur -S pkgstats` 
      
      Monitoring Tools
      
      - `pacaur -S dstat htop nmon` 
      - `pacaur -S bmon iftop nbwmon nethogs nload slurm vnstat wavemon` 
        - https://wiki.archlinux.org/index.php/VnStat
      - `pacaur -S baobab` 
      - `sudo pip install glances` 
      
      XWindows
      
      - `pacaur -S xorg xorg-server xorg-server-utils xorg-server-xephyr` 
      - `sudo nvidia-xconfig` 
      - Be sure to add     `Option         "NoLogo"` to the `/etc/X11/xorg.conf` if you don't want the logo to flash w/ an Nvidia card
        - https://wiki.archlinux.org/index.php/NVIDIA#Minimal_configuration
      
      LightDM
      
      - `pacaur -S lightdm lightdm-gtk-greeter accountsservice` 
      - `systemctl enable lightdm.service` 
      
      GUI
      
      - WM & Friends
        
        - `pacaur -S compton gnome-keyring gsimplecal hsetroot openbox network-manager-applet scrot tint2` 
      
      - Fonts (infinality-bundle)
        
        - infanility is dead. here’s how to remove it:
          
          - https://gist.github.com/cryzed/e002e7057435f02cc7894b9e748c5671
            pacaur -S cairo
            pacaur -S fontconfig
            pacaur -S pkgbrowser
            pacaur -Rns ibfonts-meta-extended
            pacaur -S gsfonts
            pacaur -S ttf-dejavu
            pacaur -S cantarell-fonts
            pacaur -S tt-droid
            pacaur -S ttf-liberation
            
            # Remove/replace rest of the fonts
            
            pacaur -S fonts-meta-extended-lt
            ln -s /etc/fonts/conf.avail/11-lcdfilter-default.conf /etc/fonts/conf.d
            ln -s /etc/fonts/conf.avail/10-sub-pixel-rgb.conf /etc/fonts/conf.d
      
      - Powerline Fonts
        
        - `git clone https://github.com/powerline/fonts.git` 
        - `cd fonts; ./install.sh; cd ..; rm -rf fonts` 
      
      - Terminal
        
        - `pacaur -S rxvt-unicode termite` 
        - See also: https://randomfoo.net/2018/06/30/switching-from-urxvt-to-termite
      
      - File Manager (including iOS + Android support)
        
        - `pacaur -S gvfs gvfs-afc gvfs-gphoto2 gvfs-mtp mtpfs thunar thunar-volman thunar-archive-plugin thunar-media-tags-plugin tumbler usbmuxd xarchiver` 
      
      - Clipboard Manager
        
        - `pacaur -S copyq clipit` 
      
      - Notifications
        
        - `pacaur -S dunst` 
      
      - Launcher
        
        - `pacaur -S bc pastebinit albert` 
      
      - Search (recoll may be better, will test if it ever becomes a need/problem)
        
        - `pacaur -S tracker` 
        - `tracker daemon -s` 
        - `tracker status` 
        - `tracker-needle` for search gui
        - `pacaur -S ripgrep`
      
      - Sound
        
        - `pacaur -S alsa-utils pulseaudio pulseaudio-alsa pavucontrol pnmixer` 
      
      Browsers
      
      - Chromium
        - `pacuar -S chromium` 
      - Google Chrome
        - `pacaur -S google-chrome` 
        - `pacaur -S google-chrome-beta` 
      - Firefox
        - `pacaur -S firefox` 
      - Firefox Developer (use Firefox dependencies)
        - the AUR is broken and we want regular updates anyway
        - wget https://download.mozilla.org/?product=firefox-devedition-latest-ssl&os=linux64&lang=en-US
          - see also: https://download-installer.cdn.mozilla.net/pub/firefox/nightly/latest-mozilla-aurora/
        - `tar xvfj firefox-{$version}.en-US.linux-x86_64.tar.bz2` 
        - `sudo mv firefox /opt/firefox-developer` 
        - `sudo ln -s /opt/firefox-developer/firefox /usr/bin/firefox-developer` 
      - Flash for Firefox
        - `pacaur -S freshplayerplugin-git` 
        - Chek version: http://www.adobe.com/software/flash/about/
      - H.264 for Firefox
        - `pacaur -S gstreamer gst-libav gst-plugins-base gst-plugins-good gst-plugins-ugly` 
        - about:config
          - media.gstreamer.enabled=true
          - media.mediasource.enabled=true
          - media.mediasource.mp4.enabled=true
          - media.mediasource.webm.enabled=true
        - Check support: https://www.youtube.com/html5
        - Firefox Developer Edition has issues w/ H.264
      - Google Talk
        - `pacuar -S google-talkplugin` 
      - Set Default Browser
        - `xdg-settings set default-web-browser google-chrome-beta.desktop` 
        - Settings are in `~/.config/mimeapps.list` 
        - You can debug via:
          - `bash -x xdg-open http://www.google.com` 
          - See https://wiki.archlinux.org/index.php/Default_applications
      
      Development
      
      - General
        - `pacaur -S gvim` 
          - make sure .vimrc is installed (see config)
          - `git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim` 
          - `vim +PluginInstall +qall` 
        - `pacaur -S npm` 
        - `sudo npm install http-server -g` 
        - `pacaur -S racket` 
        - `sudo pip install httpie` 
        - `sudo pip install ipython[notebook]` 
      - Lensley
        - `sudo easy_install-2.7 pip` 
        - `sudo pip2 install envoy ll-xist==3.25 pycurl pyserial python-memcached` 
        - `pacaur -S imagemagick openjpeg2` 
        - `pacaur -S mysql-workbench` 
      - VR
        - `pacaur -S unity-editor` 
        - `pacaur -S osvr-core-git osvr-libfunctionality-git osvr-oculus-rift-git osvr-steamvr-git osvr-tracker-viewer-git` 
      - ARM
        - `pacaur -S debootstrap qemu-user-static binfmt-support` 
      
      WINE/1Password
      
      - uncomment [multilib] in /etc/pacman.conf
      - `pacaur -Syu` 
      - `pacaur -S wine winetricks lib32-alsa-lib lib32-alsa-plugins lib32-mpg123 lib32-libpulse lib32-gnutls samba` 
      - `winetricks allfonts` 
      - `wine 1Password-4.6.0.585.exe` 
        - where 1Password... is the installer
      - To run 1Password
        - `wine 'C:\Program Files (x86)\1Password 4\1Password.exe'` 
        - see `~/.local/share/applications/wine/Programs/1Password/1Password 4.desktop` 
      - Browser plugin
        - Disable signature validation in 1Password > Help > Advanced
          - https://support.1password.com/invalid-code-signature-win/
        - Install as Normal (ie via Extension Stores)
      - To autostart 1Password Helper
        - Add to `.config/openbox/autostart` 
          - `wine 'C:\Program Files (x86)\1Password 4\Agile1pAgent.exe'` 
      - See also:
        - https://gist.github.com/matchy2/7c3c3eb82c5056d0fd59 
        - Protocol
          - https://discussions.agilebits.com/discussion/2936/chrome-extension-on-linux/p2
          - https://discussions.agilebits.com/discussion/38328/1password-and-wine-safety
          - https://blog.agilebits.com/2015/06/17/1password-inter-process-communication-discussion/
        - http://niels.kobschaetzki.net/blog/2014/07/10/1password-4-in-linux/
        - https://discussions.agilebits.com/discussion/2846/new-product-request-1password-for-linux/p9
      
      Multimedia
      
      - Images
        - `pacaur -S eog gthumb qiv` 
        - `pacaur -S evince mcomix` 
        - `pacaur -S gimp`
        - `pacaur` `` `-S okular`
      - Music
        - `pacaur -S clamz moc-svn mopidy mopidy-spotify spotify` 
        - Spotify may have issues w/ the AUR (2017-04-25)
          gpg --recv-keys --keyserver hkp://pgp.mit.edu D9C4D26D0E604491
          gpg --recv-keys --keyserver hkp://pgp.mit.edu 5CC908FDB71E12C2
          pacaur -S libopenssl-1.0-compat libcurl-openssl-1.0
          cd ~/.cache/pacaur/spotify
          git clean -fdx
          git pull origin # cheers agm28011997
          git checkout 226c803
        - Reference:
          - https://aur.archlinux.org/packages/spotify/
      - Video
        - `pacaur -S atomicparsley ffmpeg rtmpdump gnome-vfs gst-libav gst-plugins-bad gst-plugins-good libva-vdpau-driver libmtp lua-socket mpv vlc youtube-dl` 
          - new versions of vlc may segfault w/o intel-ucode update
      
      Slack
      
      - `pacaur -S slack-desktop` 
        Dropbox
      - `pacaur -S dropbox dropbox-cli thunar-dropbox` 
      - Reference: https://wiki.archlinux.org/index.php/Dropbox
      - MAX file watches
        - `echo fs.inotify.max_user_watches=100000 | sudo tee -a /etc/sysctl.conf; sudo sysctl -p` 
      
      Android Development
      
      - Install
        - `vi /etc/pacman.conf` and enable `[multilib]` and `[multilib-testing]` 
        - `pacaur -S android-sdk android-sdk-platform-tools android-sdk-build-tools android-studio android-udev` 
        - infinality bundles preferred but maybe not available?
      - Permissions for sdk manager updates
        - `sudo chown -R :lhl /opt/android-sdk` 
        - `sudo chmod -R g+w /opt/android-sdk` 
      - Fix Fonts
        - `sudo vi /opt/android-studio/bin/studio64.vmoptions` 
          - `-Dawt.useSystemAAFontSettings=on` 
      - Reference: https://wiki.archlinux.org/index.php/Android
      
      Steam
      
      - `pacaur -S steam` 
      - requires `multilib`
      
      Bluetooth
      
      - `pacaur -S bluez bluez-firmware bluez-libs bluez-utils pulseaudio-alsa pulseaudio-bluetooth` 
      - `pacaur -S blueman` 
      - Notes
        - depending on your tlp settings, you may need to `rfkill list` and `rfkill unblock bluetooth` to enable Bluetooth. You can change settings in `/etc/default/tlp` 
        - Once bluetooth is enabled, `blueman-applet` works great for searching, pairing, and setting up devices as an audio sink.
        - See: http://askubuntu.com/questions/180744/how-to-enable-hard-blocked-bluetooth-in-thinkpad-edge-320
      - Reference
        - https://wiki.archlinux.org/index.php/Bluetooth
        - https://wiki.archlinux.org/index.php/Bluetooth_headset
        - https://wiki.archlinux.org/index.php/Blueman
        - http://vlsd.blogspot.com/2013/11/bluetooth-headphones-and-arch-linux.html
      - Autostart (on boot)
        - https://wiki.archlinux.org/index.php/Bluetooth#Auto_power-on_after_boot
      - For advanced BT audio support use `pulseaudio-modules-bt-git`
        - https://aur.archlinux.org/packages/pulseaudio-modules-bt-git/
        - https://github.com/EHfive/pulseaudio-modules-bt
        - https://bytee.net/blog/sony-mdr-1000x-on-linux
        - https://eischmann.wordpress.com/2019/02/11/better-bluetooth-sound-quality-on-linux/
      
      Sony MDR-1000XM3 Setup
      
          ## Requires pulseaudio-modules-bt-git (w/ libldac)
          # echo 'load-module module-bluetooth-discover a2dp_config="ldac_eqmid=hq"' >> /etc/pulse/default.pa
          # echo 'load-module module-bluez5-discover a2dp_config="ldac_eqmid=sq"' >> /etc/pulse/default.pa
          $ pulseaudio -k; pulseaudio --start
          
          # Reconnect w/ blueman or bluetoothctl
          
          $ pactl list sinks | grep -e bluez -e a2dp_codec
                  Name: bluez_sink.XX_XX_XX_XX_XX_XX.a2dp_sink
                  Driver: module-bluez5-device.c
                  Monitor Source: bluez_sink.XX_XX_XX_XX_XX_XX.a2dp_sink.monitor
                          bluetooth.a2dp_codec = "LDAC"
                          device.api = "bluez"
                          bluez.path = "/org/bluez/hci0/dev_XX_XX_XX_XX_XX_XX"
                          bluez.class = "0x240404"
                          bluez.alias = "WH-1000XM3"
      
      Fonts
      
          pacaur -S all-repository-fonts
          pacaur -S nerd-fonts-git
      
      See also: https://aur.archlinux.org/packages/ttf-google-fonts-git/
      (updated too often to install)
      
      https://github.com/ryanoasis/nerd-fonts
      
      Printing
      
          pacaur -S cups cups-pdf
          systemctl enable org.cups.cupsd
          systemctl start org.cups.cupsd
          
          ### Add user to sys to be able to lpinfo as user (vigr, vigr -s)
          
          # https://willhaley.com/blog/printing-in-arch-linux/
          # https://wiki.archlinux.org/index.php/CUPS/Troubleshooting#Bad_permissions
          /etc/udev/rules.d/10-dymo.rules
          SUBSYSTEMS=="usb", ATTRS{idVendor}=="0922", ATTRS{idProduct}=="1001", MODE="0664", GROUP="lp", OWNER="lhl"
          udevadm control --reload-rules
          # replug device
          # to check lsusb to get device bus etc, the ls -l /dev/bus/usb/[bus] to make sure permissions are correct
      
      Electron Apps
      
      Dropbox Paper
      Papyrus
      
      Wunderlist
      Wunderlistux
      https://github.com/edipox/wunderlistux
      
      - Run installer script (be sure to review it yourself)
          cd /usr/local/bin
          sudo ln -s /opt/wunderlistux/Wunderlistux
      
      Facebook Messenger
      Messenger for Desktop
      https://github.com/aluxian/Messenger-for-Desktop
      
      Caprine
      https://github.com/sindresorhus/caprine
      
      Evernote
      Whatever
      https://github.com/CellarD0-0r/whatever
      
      Config
      
      - Setup .ssh keys
      - Clone private dotfiles repo
        - Checkout onto home/local volume in case /data doesn’t mount
      - Symlink config
        - `mv .config .config.local` 
        - `ln -s dotfiles/common/config .config` 
      
      Maintenance
      
      wifi
      
      breaks w/ every kernel update
      
          pacaur -S broadcom-wl 
          sudo modprobe wl
      
      ncurses5-compat-libs
      
      if you have verification issues
      https://aur.archlinux.org/packages/ncurses5-compat-libs/
      
          gpg --keyserver pgp.mit.edu --recv-keys F7E48EDB
      
      Compton not working
      
      - glx issue, check w/ `glxinfo | grep OpenGL` to see what’s up
      - no glx, bwaa, is it the nvidia drivers?
      - try `nvidia-beta nvidia-libgl-beta` 
      - yep, that fixed it, isn’t that a bitch?
      
      ----------
      
      TODO
      
      - Clipboard Manager - function like ClipMenu
        - Clipit is not as nice as ClipMenu for OS X. GPaste looks good but requires a bajillion packages (and then the AUR fails to build).
          - gpaste
            - `pacaur -S gobject-introspection` 
            - `pacaur -S gpaste-git` 
      - SSB
        - Make it easy to launch executables
        - Better work on the favicon.ico
      - Sound
        - Smartly adjust volume and output (headphone, speaker, bluetooth speaker)
      
      ----------
      
      ​
      
      Extra Ref/WIP
      
      ip link set enp0s25 up
      ip addr add 192.168.2.2/24 broadcast 192.168.2.255 dev enp0s25
      ip route add default via 192.168.2.1
      
      DNS
      https://wiki.archlinux.org/index.php/Resolv.conf
      echo 'nameserver 8.8.8.8' >> /etc/resolve.conf
      
      1Password
      
      - 1Password Anywhere
        - put into `rc.local`:
          - `/usr/bin/http-server -p 8000 /data/Dropbox/1Password.agilekeychain &` 
      - vs keepass http://www.slant.co/topics/900/compare/~lastpass_vs_1password_vs_keepass
        - https://itunes.apple.com/en/app/minikeepass-secure-password/id451661808?mt=8
        - http://keepass.info/plugins.html
      
      USB 3 Drive Troubleshooting
      
      Issues appear to be w/ the USB port itself…
      
      - If experiencing hangs while transferring files, this may be due to bugs with the UAS (USB Attached SCSI) system
      - debug (see hangups/resets) w/ `journalctl -f` 
      - Disable the UAS module
        - `sudo echo ‘blacklist uas’ > /etc/modprobe.d/usb3-drives.conf` 
      - See also:
        - http://forum.siduction.org/index.php?topic=5400.0
        - https://bbs.archlinux.org/viewtopic.php?id=183190
        - http://archlinuxarm.org/forum/viewtopic.php?f=53&t=7854 
        - http://electronicdesign.com/embedded/whats-difference-between-usb-uasp-and-bot
      
      http://blog.goodstuff.im/1password
      https://github.com/asianmack/1password-anywhere
      https://github.com/Gyran/chrome-1passwordanywhere-extension
      https://learn2.agilebits.com/1Password4/Security/keychain-design.html
      https://github.com/openpassword/blimey
      https://github.com/robbiev/multipass-chrome
      http://www.lucianofiandesio.com/1password-in-linux
      
      Network Sharing
      https://wiki.archlinux.org/index.php/NetworkManager
      dnsmasq
      https://wiki.archlinux.org/index.php/Advanced_traffic_control
      https://www.archlinux.org/packages/community/x86_64/netbrake/
      http://freecode.com/projects/pyshaper/
      
      Wunderlist
      
      Evernote
      
      - `pacaur -S nixnote-beta` 
      
      http://www.geeknote.me/
      geeknote-improved-git
      
      - `pacaur -S lib32-gnutls samba` 
      - Notes:
        - https://www.codeweavers.com/support/wiki/diag/missinglibgnutls
        - https://bbs.archlinux.org/viewtopic.php?id=164320
      
      SSB
      https://aur.archlinux.org/packages/fogger-bzr/
      https://github.com/rubiojr/bottles
      
      Übersicht for Linux
      http://tracesof.net/uebersicht/
      
      http://www.webupd8.org/2009/04/conky-like-desktop-info-application.html
      https://launchpad.net/~m-buck/+archive/ubuntu/gtk-desktop-info
      https://code.launchpad.net/~m-buck/+junk/gtk-desktop-info
      http://ubuntuforums.org/showthread.php?t=1010808
      http://bloc.eurion.net/archives/2009/standalone-pygtk-desktop-widgets/
      
      Almost works...
      Dead project.
      https://launchpad.net/screenlets
      https://en.wikipedia.org/wiki/Screenlets
      
      - screenlets
        - `pacaur -S python2-feedparser python2-pillow python2-pytz python2-numpy screenlets screenlets-pack-basic` 
        - `sudo gdk-pixbuf-query-loaders --update-cache` 
        - `sudo gtk-update-icon-cache -t -f /usr/share/icons/hicolor` 
      
      byobu++ 
      automated terminal management and history
      
      Power Management
      https://wiki.archlinux.org/index.php/Power_management#Power_management_with_systemd
      https://wiki.archlinux.org/index.php/Power_management#Sleep_hooks
      
      See also:
      https://github.com/uncon/wiki/blob/master/arch_linux/xps13.md
      
      Figure out
      https://wiki.archlinux.org/index.php/Openbox#obm-xdg
      
      LemonBar
      https://www.linux.org.ru/gallery/11843658.png 
      
      ![](http://i.imgur.com/cVPylyx.png)
      
      http://i.imgur.com/cVPylyx.png 
      https://wiki.archlinux.org/index.php/Lemonbar
      
      Aliases
      https://www.reddit.com/r/archlinux/comments/3sh9q4/what_aliasesbash_functions_do_you_use_to_that/
      
      Fixing Tearing
      this seems to work: https://bbs.archlinux.org/viewtopic.php?id=161403
      see also:
      https://bbs.archlinux.org/viewtopic.php?id=173890
      https://bbs.archlinux.org/viewtopic.php?id=199445
      http://unix.stackexchange.com/questions/182801/why-is-video-tearing-such-a-problem-in-linux
      
      Evernote w/ Wine
      // 
      // winetricks wininet
      // https://forum.winehq.org/viewtopic.php?p=74609
      pacaur -S lib32-openssl098
      pacaur -S openssl098
      // http://comments.gmane.org/gmane.comp.emulators.wine.bugs/396702
      
      Time Zone switching
      https://wiki.archlinux.org/index.php/time
      
          timedatectl set-timezone America/Los_Angeles
      
      Suspend on Idle
      
          pacaur -S xautolock
          
          Add to .xinitrc
          xautolock -time 15 -locker 'systemctl suspend' -notify [margin] -notifier [notifier] &
      
      https://wiki.archlinux.org/index.php/Allow_users_to_shutdown
      
      Don’t Lock if watching video:
      
      - locker calls script
      
      - script checks for video playing or app whitelist
      
      - fullscreen
        
        - http://unix.stackexchange.com/questions/251318/how-do-i-find-out-the-window-name-of-fullscreen-internet-content-eg-flash
      
      - or just when sound is active
          cat /proc/asound/card*/pcm*/sub*/status | grep RUNNING
          pacmd list-sink-inputs
        
              - http://stackoverflow.com/questions/17404443/how-to-detect-that-the-sound-is-currently-playing-in-linux
              - http://superuser.com/questions/393448/detecting-audio-playing-in-a-bash-script
              - http://unix.stackexchange.com/questions/61337/testing-from-a-script-if-audio-devices-are-in-silent
      
      - file operation
        
        - dstat? - raw amount
        - atop or iotop for process
          - Another option is to use: `sudo iotop -aoP` 
            -a    Will show accumulated output
            -o    Will only output 
            -P    Will only show processes instead of threads
          - This program will tell you how much a process has written to disk and read from disk since iotop was started.
          - http://serverfault.com/questions/169676/howto-check-disk-i-o-utilisation-per-process
        - https://wiki.archlinux.org/index.php/Zeitgeist
        - http://unix.stackexchange.com/questions/66795/how-to-check-progress-of-running-cp
        - http://askubuntu.com/questions/14252/how-in-a-script-can-i-determine-if-a-file-is-currently-being-written-to-by-ano
        - http://serverfault.com/questions/415596/determine-if-file-is-in-the-process-of-being-written-upon
        - http://unix.stackexchange.com/questions/5959/how-can-i-pause-resume-rsync
        - http://unix.stackexchange.com/questions/176387/move-file-but-only-if-its-closed
      
      http://stackoverflow.com/questions/17020031/how-can-i-determine-if-html5-player-is-running-in-browser
      
      Adapt https://github.com/iye/lightsOn/blob/master/lightsOn.sh
      
      https://aur.archlinux.org/packages/caffeine-ng
      https://gist.github.com/boarpig/8118854
      
      suspend/hibernate
      http://blog.programmableproduction.com/2016/02/22/ArchLinux-Powermanagement-Setting-Hibernate/
      https://wiki.archlinux.org/index.php/Power_management#Hybrid_sleep
      https://wiki.archlinux.org/index.php/Laptop#Power_management
      https://wiki.archlinux.org/index.php/hibernate-script
      https://feeding.cloud.geek.nz/posts/creating-a-modern-tiling-desktop-environment-using-i3/
      https://bbs.archlinux.org/viewtopic.php?id=150867
      https://wiki.archlinux.org/index.php/Power_management#Delayed_hibernation_service_file
      
      Notifications
      https://github.com/sboli/twmn
      notify-send
      http://askubuntu.com/questions/65184/the-notify-send-bubble-looks-ugly-with-openbox-yellow-black-and-non-transpare
      http://www.knopwob.org/dunst/screenshots.html
      https://github.com/halhen/statnot
      
      Moom/Resizer
      
      - easy commands / help/kb shortcut to resize windows, smaller, left half etc
      
      Styling Notifications
      https://github.com/tatou-tatou/Themes/tree/master/Stendhal
      https://www.reddit.com/r/unixporn/comments/3eqxba/i3gaps_gruvbox_inspired/
      http://dotshare.it/dots/1013/
      https://github.com/zachbwh/bspwm_rice
      https://github.com/atweiden/dotfiles
      
      https://github.com/knopwob/dunst/issues/114
      
      knopwob/dunst#114
      https://nildeala.fr/2013/02/16/dunst-notifications-minimalistes-et-elegantes.html
      https://www.reddit.com/r/unixporn/comments/3otrjh/i3gaps_got_bored_of_using_the_gruvbox_setup_for/
      https://github.com/TomboFry/dotfiles
      https://plus.google.com/106152149097741431219/posts/f48dhBiRtpg
      https://m.reddit.com/r/unixporn/comments/46g091
      http://www.gulfweb.net/rlwalker/astronomy/calendar/GoogleCalendarSearchCommandLine.htm
      https://github.com/magdeoz/i3-Arch-config
      https://github.com/casey/dotbot-user-study/blob/master/configs/jubnzv-dotfiles_install.conf.yaml
      
      sudoers.d
      
      - Can’t have a ‘.’ in the filename
      
      - Need to be chmod a+x along path
      
      - need to be own by root# Arch Linux Install
        
        Personal Install Guide/Notes. May be useful for you if you are experienced w/ Linux
        
        # **Create a USB Boot Stick**
        
        - Download ISO
        
        - From: [Arch Linux - Downloads](https://www.archlinux.org/download/)
        
        - Directly: [Index of /archlinux/iso/latest/](https://mirrors.kernel.org/archlinux/iso/latest/)
        
        - Check Signature
        
        - gpg --verify archlinux-xxx.iso.sig archlinux-xxx.iso 
        
        - Write to USB stick
        
        - lsblk -l 
        
        - dd bs=4M if=archlinux.iso of=/dev/sdb && sync 
        
        - run as root
        
        - /dev/sdb should be USB drive
        
        - you can double check device w/ fdisk -l 
        
        - Docs: [USB flash installation medium - ArchWiki](https://wiki.archlinux.org/index.php/USB_flash_installation_media#In_GNU.2FLinux)
        
        ---
        
        # **Initial Boot and Getting into New System**
        
        - See Reference
        
        - [Installation guide - ArchWiki](https://wiki.archlinux.org/index.php/Installation_guide)
        
        - High level, bare bones
        
        - [Installation guide - ArchWiki](https://wiki.archlinux.org/index.php/Beginners'_guide)
        
        - More detailed, but lots of links
        
        - [Arch Linux Install Guide - My Big Bad Wiki](http://www.cdavis.us/wiki/index.php/Arch_Linux_Install_Guide)
        
        - A complete personal guide
        
        - Get a network connection
        
        - ip link to get device
        
        - systemctl restart dhcpcd.service for hardline
        
        - WiFi (uses iwctl)
        
        - device list
        
        - station [wlan0] scan
        
        - station [wlan0] get-networks
        
        - station [wlan0] connect [SSID]
        
        - See: [Installation guide - ArchWiki](https://wiki.archlinux.org/title/installation_guide#Connect_to_the_internet)
        
        - Make sure your clock is OK
        
        - timedatectl set-ntp true 
        
        - timedatectl status 
        
        - Figure out your storage devices
        
        - Blah blah blah: [Installation guide - ArchWiki](https://wiki.archlinux.org/index.php/Beginners'_guide#Prepare_the_storage_devices)
        
        - lsblk -f 
        
        - fdisk -l 
        
        - cfdisk 
        
        - Make File Systems and Mount
        
        - Traditional swap + ext4 + swap
        
        - mkfs.ext4 /dev/sda2 
        
        - mkswap /dev/sda3 
        
        - swapon /dev/sda3 
        
        - mount /dev/sda2 /mnt 
        
        - mkdir -p /mnt/boot 
        
        - mkfs.fat -F32 /dev/sda1 (make sure partition type is set to EFI System in cfdisk)
        
        - mount /dev/sda1 /mnt/boot 
        
        - EFI partition
        
        - Encrypted BTRFS + encrypted swap
        
        - cfdisk to gpt and make volumes
        
        - mkfs.vfat -F32 -n "EFI" /dev/nvme0n1p1
        
        - mkswap -L swap /dev/nvem0n1p2
        
        - cryptsetup luksFormat /dev/nvme0n1p3
        
        `cryptsetup open /dev/nme0n1p3 btrfs`
        
        `mkfs.btrfs -L "arch" /dev/mapper/btrfs`
        
        `mount /dev/mapper/btrfs /mnt`
        
        `mount /dev/mapper/btrfs /mnt`
        
        `cd /mnt`
        
        `   `
        
        - See: 
        
        - [How-To: Encrypted Btrfs install on Arch Linux](https://www.bassamsaeed.ca/posts/encrypted-btrfs-archlinux/)
        
        - [dm-crypt/Device encryption - ArchWiki](https://wiki.archlinux.org/title/Dm-crypt/Device_encryption)
        
        - [Installing Arch Linux with an encrypted btrfs root, with GPT and UEFI support · GitHub](https://gist.github.com/gutoandreollo/e12455886149a6c85a70)
        
        - Make sure your arch key ring is up to date
        
        - pacman -S
        
        - pacman -S archlinux-keyring 
        
        - Install the base system
        
        - pacstrap -i /mnt base base-devel linux linux-firmware linux-headers amd-ucode Intel-ucode 
        
        - Generate fstab (w/ UUID)
        
        - genfstab -U /mnt > /mnt/etc/fstab 
        
        - cat /mnt/etc/fstab 
        
        - chroot
        
        - arch-chroot /mnt /bin/bash 
        
        # **In New System** **(chroot)**
        
        - Select a mirror
        
        - pacman -S reflector rsync 
        
        - [Reflector - ArchWiki](https://wiki.archlinux.org/index.php/Reflector)
        
        - reflector --verbose --country 'United States' -l 200 -p http --sort rate --save /etc/pacman.d/mirrorlist 
        
        - Update
        
        - pacman -Syu 
        
        - pacman -Sy fish vim 
        
        - cd /usr/bin; rm vi; ln -s vim vi 
        
        - Locale
        
        - vi /etc/locale.gen and uncomment en_US.UTF-8 UTF-8 
        
        - locale-gen 
        
        - echo LANG=en_US.UTF-8 > /etc/locale.conf 
        
        - Time
        
        - ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime 
        
        - hwclock --systohc --utc 
        
        - Hostname
        
        - echo '{$hostname}' > /etc/hostname  
        
        - Root
        
        - passwd 
        
        - Boot Loader
        
        - systemd-boot (gummiboot)
        
        - bootctl —path=/boot install 
        
        - vi /boot/loader/entries/arch.conf 
        
        - title          Arch Linux
        
        - linux          /vmlinuz-linux
        
        - initrd         /initramfs-linux.img
        
        - options        root=/dev/sda2 rw
        
        - vi /boot/loader/loader.conf 
        
        - timeout 3
        
        - default arch
        
        - Notes
        
        - $esp = /boot if you’ve mounted things as I have (should be where the EFI folder is)
        
        - you need to boot from the boot stick as UEFI I order for UEFI to work
        
        - See also: [ArchWiki:Archive - ArchWiki](https://wiki.archlinux.org/index.php/Archboot)
        
        - You could use grub but it’s more of a PITA
        
        - GRUB UEFI - refuses to boot properly…
        
        -  pacman -S dosfstools grub os-prober efibootmgr 
        
        - grub-install —target=x86_64-efi —efi-directory=/boot —bootloader-id=grub —recheck 
        
        -  grub-mkconfig -o /boot/grub/grub.cfg 
        
        - efibootmgr -v 
        
        - Network Setup
        
        - Here’s a basic thing you *could* do:
        
        - Wired on startup
        
        - systemctl enable dhcpcd 
        
        - Wireless
        
        - pacman -S dialog 
        
        - wifi-menu 
        
        - To simply start up the network once
        
        - ip link  to get your network devices
        
        - ip link set {$interface_name} up  to bring it up
        
        - dhcpcd {$interface_name}  to get a dhcp lease
        
        - Lets save ourselves some trouble and set up NetworkManager now though (otherwise you will need to systemctl --type=service and systemctl disable other network services)
        
        - pacman -S networkmanager 
        
        - sudo systemctl enable NetworkManager 
        
        - sudo systemctl start NetworkManager 
        
        - Network Accessibility
        
        - pacman -S openssh
        
        - systemctl enable sshd
        
        - systemctl start sshd
        
        - pacman -S avahi nss-mdns 
        
        - vi /etc/nsswitch.conf and append mdns to the hosts: line
        
        - sudo systemctl enable avahi-daemon.service 
        
        - sudo systemctl start avahi-daemon.service 
        
        - Reference: [Avahi - ArchWiki](https://wiki.archlinux.org/index.php/Avahi)
        
        - Install optional Packages
        
        - Honestly, we can do most of the stuff we know we want or need now, or we can just reboot and do w/ it once we’re not in chroot (make a user of course)
        
        - Reboot
        
        - exit 
        
        - umount -R /mnt 
        
        - reboot 
        
        ---
        
        ## **Create a Local User**
        
        - Reference
        
        - [Users and groups - ArchWiki](https://wiki.archlinux.org/index.php/Users_and_groups)
        
        - useradd -m -G wheel -s /usr/bin/fish lhl 
        
        - passwd lhl 
        
        - visudo 
        
        - uncomment %[wheel](https://notes.dropbox.com/?q=%23wheel) ALL=(ALL) ALL 
        
        ## **Install pacaur for Package Management**
        
        - makepkg won’t run as root so you need to make a local user first
        
        - Reference
        
        - See: [Arch Linux Install Guide - My Big Bad Wiki](http://www.cdavis.us/wiki/index.php/Arch_Linux_Install_Guide#Installing_from_AUR)
        
        - https://aur.archlinux.org/packages/cower/
        
        - [AUR (en) - pacaur](https://aur.archlinux.org/packages/pacaur/)
        
        - Set up keys so packages will build
        
        - gpg —list-keys 
        
        - makes sure your current user has a gpg database
        
        - echo ‘keyring /etc/pacman.d/gnupg/pubring.gpg’ >> ~/.gnupg/gpg.conf 
        
        - Reference
        
        - [[Solved] makepkg warning about unknown key / AUR Issues, Discussion &amp; PKGBUILD Requests / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?pid=1188316#p1188316)
        
        - Get Packages (as user)
        
        - sudo pacman -S git wget curl perl yajl expac bash-completion 
        
        - cower
        
        `wget https://aur.archlinux.org/cgit/aur.git/snapshot/cower.tar.gz`
        
        `tar xvfz cower.tar.gz`
        
        `cd cower`
        
        `makepkg`
        
        `sudo pacman -U cower-{$version}.pkg.tar.xz` 
        
        - No longer needed but if you need to add keys…
        
        - $ gpg --recv-key 1EB2638FF56C0C53
        
        - gpg: key F56C0C53: public key "Dave Reisner <d@falconindy.com>" imported
        
        - gpg: no ultimately trusted keys found
        
        - gpg: Total number processed: 1
        
        - gpg:               imported: 1
        
        - makepkg requires /usr/bin/core_perl in the path
        
        - bash export PATH=/usr/bin:/usr/local/bin:/usr/bin/core_perl 
        
        - fish set PATH /usr/bin /usr/local/bin /usr/bin/core_perl 
        
        - pacaur
        
        `wget https://aur.archlinux.org/cgit/aur.git/snapshot/pacaur.tar.gz`
        
        `tar xvfz pacaur.tar.gz`
        
        `cd pacaur`
        
        `makepkg`
        
        `sudo pacman -U pacaur-{$version}.pkg.tar.xz` 
        
        - We can now use pacaur instead of pacman to install both official arch and unofficial AUR packages.
        
        ## **NTFS Drive Mounting**
        
        NTFS is the best choice for data drives as it is the only modern FS that has support on Linux, OSX, and Windows.
        
        - pacaur -S ntfs-3g 
        
        - NTFS doesn’t support POSIX permissions well for cross-platform mounts
        
        - Will fail to mount rw if there’s leftover metadata or other issues, usually fixable by ntfsfix 
        
        - Rather than adding to fstab, better to use a custom script for mounting which will try to run ntfsfix (called via rc.local systemd oneshot - see rc.local section)
        
        - See also: [Don&#8217;t use ntfsfix in Linux, just turn off Fast Boot in Windows &laquo; Arch Linux](https://sudopacman.wordpress.com/2015/01/09/dont-use-ntfsfix-in-linux-just-turn-off-fast-boot-in-windows/)
        
        - Reference: [NTFS-3G - ArchWiki](https://wiki.archlinux.org/index.php/NTFS-3G)
        
        ## **Other File Systems**
        
        - pacaur -S btrfs-progs dosfstools exfat-utils f2fs-tools fuse-exfat gdisk gpart gparted ms-sys mtools nilfs-utils 
        - Note Linux can only mount journaled HFS+ partitions as read-only
        
        ## **rc.local w/ systemd**
        
        - Use: [rc.local in Arch Linux (systemd) | Some Notes on the Machines](http://notes.ponderworthy.com/rclocal-in-arch-linux-systemd)
        
        - /etc/systemd/system/rc-local.service can't be symlink, doesn’t work, don't know why
        
        - sudo systemctl enable rc-local.service 
        
        - Make sure /etc/rc.local is an executable script (this can be a symlink)
        
        - Alternatively: [AUR (en) - rc-local](https://aur.archlinux.org/packages/rc-local/)
        
        ## **NTP**
        
        systemd-timesyncd might not work w/o systemd-networkd - this doesn’t necessarily play well with networkmanager 
        
        - sudo timedatectl set-ntp true 
        
        - sudo timedatectl status 
        
        - Uncomment NTP in /etc/systemd/timesyncd.conf  if necessary
        
        - Reference
        
        - [systemd-timesyncd - ArchWiki](https://wiki.archlinux.org/index.php/Systemd-timesyncd)
        
        - [Document that timedatectl set-ntp == systemctl {enable/disable} systemd-timesyncd.service · Issue #798 · systemd/systemd · GitHub](https://github.com/systemd/systemd/issues/798)
        
        - http://xmodulo.com/switch-from-networkmanager-to-systemd-networkd.html
        
        - [systemd-networkd - ArchWiki](https://wiki.archlinux.org/index.php/systemd-networkd)
        
        Alternative
        
        - pacaur -S ntpdate
        - sudo ntpdate -s time.nist.gov
        
        ## **CPU Drivers**
        
        - Intel
        
        - pacaur -S intel-ucode 
        
        - AMD
        
        - pacaur -S amd-ucode
        
        - Grub
        
        `# grub-mkconfig -o /boot/grub/grub.cfg`
        
        - gummiboot
        
        - Add initrd  /intel-ucode.img before other initrd in /boot/loader/entries/arch.conf 
        
        ## **Power Management**
        
        If laptop:
        
        - pacaur -S ethtool lm_sensors lsb-release smartmontools tlp tp_smapi x86_energy_perf_policy 
        
        - pacaur -S powertop 
        
        - sudo systemctl enable tlp.service 
        
        - sudo systemctl enable tlp-sleep.service 
        
        - sudo tlp start 
        
        - Stats
        
        - 4.6W idle w/ Lenovo X250 (i7-5600 2.6GHz, 8GB RAM, 512GB SSD) @ 30% backlight, 5GHz Wifi (70/70 quality, -22dB)
        
        - https://mjg59.dreamwidth.org/34868.html
        
        - Wait for v4.2 kernel for better power? currently when idle, state is in pc6, 0% pc7
        
        - powertune --auto-tune increases discharge rate for some reason, but worth testing
        
        - Reference
        
        - [TLP - ArchWiki](https://wiki.archlinux.org/index.php/TLP)
        
        - [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management)
        
        - https://www.reddit.com/r/thinkpad/comments/3gpmqc/tlppowertop_optimizations_and_suspend_to_ram_linux/
        
        ## **Wifi Drivers**
        
        If you have weird hardware, this may be an issue…
        
        - Reference
        
        - [Network configuration/Wireless - ArchWiki](https://wiki.archlinux.org/index.php/Wireless_network_configuration)
        
        - [Broadcom wireless - ArchWiki](https://wiki.archlinux.org/index.php/Broadcom_wireless)
        
        - Find out what HW you have
        
        - lspci -k for PCI, or for USB lsusb -v 
        
        - Broadcom
        
        - While there are open source drives, broadcom-wl (restricted) is supposedly the most stable. You will need to wait until setting up pacaur to install those (dkms version makes kernel upgrades less likely to break things) 
        
        - pacaur -S broadcom-wl-dkms 
        
        - If you don’t have wired ethernet or a USB wireless interface you will need to use the offline installation instructions:
        
        - [Broadcom wireless - ArchWiki](https://wiki.archlinux.org/index.php/Broadcom_wireless)
        
        - modprobe wl 
        
        - Realtek
        
        - Some Realtek drivers should be in the mainline kernel. If not
        
        - pacaur -S dkms linux-headers 
        
        - Search for appropriate drivers [AUR (en) - Packages](https://aur.archlinux.org/packages/?O=0&SeB=nd&K=realtek&outdated=&SB=n&SO=a&PP=50&do_Search=Go)
        
        - Kernel Upgrades
        
        - Regular
        
        - pacaur -S broadcom-wl 
        
        - sudo modprobe wl 
        
        - DKMS
        
        - While dkms is listed as less likely to break things, this hasn’t been the case for me. If you upgrade the kernel, you will probably want to pacuar -R broadcom-wl-dkms and pacaur -S broadcom-wl-dkms to reinstall before rebooting
        
        - If not you probably can do the following:
        
        -  dkms status 
        
        - sudo dkms remove broadcom-wl/6.30.233.271 --all 
        
        - this should be whatever version is listed
        
        -  sudo dkms build broadcom-wl/6.30.233.271 
        
        -  sudo dkms install broadcom-wl/6.30.233.271 
        
        - sudo systemctl restart dkms.service 
        
        - modprobe wl 
        
        - If this doesn’t work a reboot might help
        
        - If that doesn’t work, you’re going to need to want to either remove/install broadcom-wl-dkms from a hard line or copy the package over sneakernet. Terrible I know. 
        
        ## **Video Card Drivers**
        
        -  lspci | grep VGA 
        
        - Intel
        
        - pacaur -S xf86-video-intel 
        
        - Nvidia
        
        - pacaur -S nvidia nvidia-libgl nvidia-settings nvidia-utils cuda  
        
        - Reference: [NVIDIA - ArchWiki](https://wiki.archlinux.org/index.php/NVIDIA)
        
        - AMD
        
        - pacaur -S amdgpu-pro 
        
        - yay -S xf86-video-amdgpu
        
        - OpenCL stuff
        
        - pacaur -S opencl-headers ocl-icd opencl-amd amdapp-sdk 
        
        - You may need to pacaur -Se amdapp-sdk and fix a dangling symlink: [Remove dangling symlink before operating on it · cviebig/arch-aur-amdapp-sdk@97fde4b · GitHub](https://github.com/cviebig/arch-aur-amdapp-sdk/commit/97fde4b432ff2bdda186da4d81bc24a2241111a9)
        
        - Reference
        
        - [AMDGPU - ArchWiki](https://wiki.archlinux.org/index.php/AMDGPU)
        
        ## **Basic Apps**
        
        - pacaur -Syu 
        
        - pacaur -S cpio lbzip2 links lsof lzop mlocate net-tools openssh p7zip rsync sift the_silver_searcher time unace unrar unzip wireless_tools xz zip 
        
        - pacaur -S bind-tools 
        
        - pacaur -S python2 python2-setuptools 
        
        - sudo easy_install-2.7 pip 
        
        - pacaur -S python python-setuptools 
        
        - sudo easy_install pip 
        
        - CLI niceness
        
        - pacaur -S fish 
        
        - chsh -s /usr/bin/fish 
        
        - pacaur -S byobu 
        
        - sudo pip install powerline-status psutil 
        
        - pacaur -S python-pygit2 
        
        - mdns
        
        - pacaur -S avahi nss-mdns 
        
        - vi /etc/nsswitch.conf and append mdns to the hosts: line
        
        - sudo systemctl enable avahi-daemon.service 
        
        - sudo systemctl start avahi-daemon.service 
        
        - Reference: [Avahi - ArchWiki](https://wiki.archlinux.org/index.php/Avahi)
        
        - Arch feedback
        
        - pacaur -S pkgstats 
        
        ## **Monitoring Tools**
        
        - pacaur -S dstat htop nmon 
        
        - pacaur -S bmon iftop nbwmon nethogs nload slurm vnstat wavemon 
        
        - [vnStat - ArchWiki](https://wiki.archlinux.org/index.php/VnStat)
        
        - pacaur -S baobab 
        
        - sudo pip install glances 
        
        ## **XWindows**
        
        - pacaur -S xorg xorg-server xorg-server-utils xorg-server-xephyr 
        
        - sudo nvidia-xconfig 
        
        - Be sure to add     Option         "NoLogo" to the /etc/X11/xorg.conf if you don't want the logo to flash w/ an Nvidia card
        
        - [NVIDIA - ArchWiki](https://wiki.archlinux.org/index.php/NVIDIA#Minimal_configuration)
        
        ## **LightDM**
        
        - pacaur -S lightdm lightdm-gtk-greeter accountsservice 
        - systemctl enable lightdm.service 
        
        ## **GUI**
        
        - WM & Friends
        
        - pacaur -S compton gnome-keyring gsimplecal hsetroot openbox network-manager-applet scrot tint2 
        
        - Fonts (infinality-bundle)
        
        - infanility is dead. here’s how to remove it:
        
        - [A set of instructions on how to fix the harfbuzz + Infinality issue and restoring good-looking, Infinality-like font rendering. · GitHub](https://gist.github.com/cryzed/e002e7057435f02cc7894b9e748c5671)
        
        `pacaur -S cairo`
        
        `pacaur -S fontconfig`
        
        `pacaur -S pkgbrowser`
        
        `pacaur -Rns ibfonts-meta-extended`
        
        `pacaur -S gsfonts`
        
        `pacaur -S ttf-dejavu`
        
        `pacaur -S cantarell-fonts`
        
        `pacaur -S tt-droid`
        
        `pacaur -S ttf-liberation`
        
        `# Remove/replace rest of the fonts`
        
        `pacaur -S fonts-meta-extended-lt`
        
        `ln -s /etc/fonts/conf.avail/11-lcdfilter-default.conf /etc/fonts/conf.d`
        
        `ln -s /etc/fonts/conf.avail/10-sub-pixel-rgb.conf /etc/fonts/conf.d`
        
        - Powerline Fonts
        
        - git clone https://github.com/powerline/fonts.git 
        
        - cd fonts; ./install.sh; cd ..; rm -rf fonts 
        
        - Terminal
        
        - pacaur -S rxvt-unicode termite 
        
        - See also: [Switching from urxvt to termite &#8211; random($foo)](https://randomfoo.net/2018/06/30/switching-from-urxvt-to-termite)
        
        - File Manager (including iOS + Android support)
        
        - pacaur -S gvfs gvfs-afc gvfs-gphoto2 gvfs-mtp mtpfs thunar thunar-volman thunar-archive-plugin thunar-media-tags-plugin tumbler usbmuxd xarchiver 
        
        - Clipboard Manager
        
        - pacaur -S copyq clipit 
        
        - Notifications
        
        - pacaur -S dunst 
        
        - Launcher
        
        - pacaur -S bc pastebinit albert 
        
        -  Search (recoll may be better, will test if it ever becomes a need/problem)
        
        - pacaur -S tracker 
        
        - tracker daemon -s 
        
        - tracker status 
        
        - tracker-needle for search gui
        
        - pacaur -S ripgrep
        
        - Sound
        
        - pacaur -S alsa-utils pulseaudio pulseaudio-alsa pavucontrol pnmixer 
        
        ## **Browsers**
        
        - Chromium
        
        - pacuar -S chromium 
        
        - Google Chrome
        
        - pacaur -S google-chrome 
        
        - pacaur -S google-chrome-beta 
        
        - Firefox
        
        - pacaur -S firefox 
        
        - Firefox Developer (use Firefox dependencies)
        
        - the AUR is broken and we want regular updates anyway
        
        `wget https://download.mozilla.org/?product=firefox-devedition-latest-ssl&os=linux64&lang=en-US`
        
        - see also: https://download-installer.cdn.mozilla.net/pub/firefox/nightly/latest-mozilla-aurora/
        
        - tar xvfj firefox-{$version}.en-US.linux-x86_64.tar.bz2 
        
        - sudo mv firefox /opt/firefox-developer 
        
        -  sudo ln -s /opt/firefox-developer/firefox /usr/bin/firefox-developer 
        
        - Flash for Firefox
        
        - pacaur -S freshplayerplugin-git 
        
        - Chek version: http://www.adobe.com/software/flash/about/
        
        - H.264 for Firefox
        
        - pacaur -S gstreamer gst-libav gst-plugins-base gst-plugins-good gst-plugins-ugly 
        
        - about:config
        
        - media.gstreamer.enabled=true
        
        - media.mediasource.enabled=true
        
        - media.mediasource.mp4.enabled=true
        
        - media.mediasource.webm.enabled=true
        
        - Check support: https://www.youtube.com/html5
        
        - Firefox Developer Edition has issues w/ H.264
        
        - Google Talk
        
        - pacuar -S google-talkplugin 
        
        - Set Default Browser
        
        - xdg-settings set default-web-browser google-chrome-beta.desktop 
        
        - Settings are in ~/.config/mimeapps.list 
        
        - You can debug via:
        
        -  bash -x xdg-open http://www.google.com 
        
        - See [Default applications - ArchWiki](https://wiki.archlinux.org/index.php/Default_applications)
        
        ## **Development**
        
        - General
        
        - pacaur -S gvim 
        
        - make sure .vimrc is installed (see config)
        
        - git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim 
        
        - vim +PluginInstall +qall 
        
        - pacaur -S npm 
        
        - sudo npm install http-server -g 
        
        - pacaur -S racket 
        
        - sudo pip install httpie 
        
        - sudo pip install ipython[notebook] 
        
        - Lensley
        
        - sudo easy_install-2.7 pip 
        
        - sudo pip2 install envoy ll-xist==3.25 pycurl pyserial python-memcached 
        
        - pacaur -S imagemagick openjpeg2 
        
        - pacaur -S mysql-workbench 
        
        - VR
        
        - pacaur -S unity-editor 
        
        - pacaur -S osvr-core-git osvr-libfunctionality-git osvr-oculus-rift-git osvr-steamvr-git osvr-tracker-viewer-git 
        
        - ARM
        
        - pacaur -S debootstrap qemu-user-static binfmt-support 
        
        ## **WINE/1Password**
        
        - uncomment [multilib] in /etc/pacman.conf
        
        - pacaur -Syu 
        
        - pacaur -S wine winetricks lib32-alsa-lib lib32-alsa-plugins lib32-mpg123 lib32-libpulse lib32-gnutls samba 
        
        - winetricks allfonts 
        
        - wine 1Password-4.6.0.585.exe 
        
        - where 1Password... is the installer
        
        - To run 1Password
        
        - wine 'C:\Program Files (x86)\1Password 4\1Password.exe' 
        
        - see ~/.local/share/applications/wine/Programs/1Password/1Password 4.desktop 
        
        - Browser plugin
        
        - Disable signature validation in 1Password > Help > Advanced
        
        - [https://support.1password.com/code-signature/](https://support.1password.com/invalid-code-signature-win/)
        
        - Install as Normal (ie via Extension Stores)
        
        - To autostart 1Password Helper
        
        - Add to .config/openbox/autostart 
        
        - wine 'C:\Program Files (x86)\1Password 4\Agile1pAgent.exe' 
        
        - See also:
        
        - https://gist.github.com/matchy2/7c3c3eb82c5056d0fd59 
        
        - Protocol
        
        - https://discussions.agilebits.com/discussion/2936/chrome-extension-on-linux/p2
        
        - [1Password and Wine, safety? — 1Password Support Community](https://discussions.agilebits.com/discussion/38328/1password-and-wine-safety)
        
        - [Blog | 1Password](https://blog.agilebits.com/2015/06/17/1password-inter-process-communication-discussion/)
        
        - http://niels.kobschaetzki.net/blog/2014/07/10/1password-4-in-linux/
        
        - [New Product Request: 1Password for Linux [In Progress] - Page 9 — 1Password Support Community](https://discussions.agilebits.com/discussion/2846/new-product-request-1password-for-linux/p9)
        
        ## **Multimedia**
        
        - Images
        
        - pacaur -S eog gthumb qiv 
        
        - pacaur -S evince mcomix 
        
        - pacaur -S gimp
        
        - pacaur  -S okular
        
        - Music
        
        - pacaur -S clamz moc-svn mopidy mopidy-spotify spotify 
        
        - Spotify may have issues w/ the AUR (2017-04-25)
        
        `gpg --recv-keys --keyserver hkp://pgp.mit.edu D9C4D26D0E604491`
        
        `gpg --recv-keys --keyserver hkp://pgp.mit.edu 5CC908FDB71E12C2`
        
        `pacaur -S libopenssl-1.0-compat libcurl-openssl-1.0`
        
        `cd ~/.cache/pacaur/spotify`
        
        `git clean -fdx`
        
        `git pull origin # cheers agm28011997`
        
        `git checkout 226c803`
        
        - Reference:
        
        - https://aur.archlinux.org/packages/spotify/
        
        - Video
        
        - pacaur -S atomicparsley ffmpeg rtmpdump gnome-vfs gst-libav gst-plugins-bad gst-plugins-good libva-vdpau-driver libmtp lua-socket mpv vlc youtube-dl 
        
        - new versions of vlc may segfault w/o intel-ucode update
        
        ## **Slack**
        
        - pacaur -S slack-desktop 
        
        ## **Dropbox**
        
        - pacaur -S dropbox dropbox-cli thunar-dropbox 
        
        - Reference[:](https://wiki.archlinux.org/index.php/Dropbox) [Dropbox - ArchWiki](https://wiki.archlinux.org/index.php/Dropbox)
        
        - MAX file watches
        
        - echo fs.inotify.max_user_watches=100000 | sudo tee -a /etc/sysctl.conf; sudo sysctl -p 
        
        ## **Android Development**
        
        - Install
        
        - vi /etc/pacman.conf and enable [multilib] and [multilib-testing] 
        
        - pacaur -S android-sdk android-sdk-platform-tools android-sdk-build-tools android-studio android-udev 
        
        - infinality bundles preferred but maybe not available?
        
        - Permissions for sdk manager updates
        
        - sudo chown -R :lhl /opt/android-sdk 
        
        - sudo chmod -R g+w /opt/android-sdk 
        
        - Fix Fonts
        
        - sudo vi /opt/android-studio/bin/studio64.vmoptions 
        
        - -Dawt.useSystemAAFontSettings=on 
        
        - Reference: [Android - ArchWiki](https://wiki.archlinux.org/index.php/Android)
        
        ## **Steam**
        
        - pacaur -S steam 
        - requires multilib
        
        ## **Bluetooth**
        
        - pacaur -S bluez bluez-firmware bluez-libs bluez-utils pulseaudio-alsa pulseaudio-bluetooth 
        
        - pacaur -S blueman 
        
        - Notes
        
        - depending on your tlp settings, you may need to rfkill list and rfkill unblock bluetooth to enable Bluetooth. You can change settings in /etc/default/tlp 
        
        - Once bluetooth is enabled, blueman-applet works great for searching, pairing, and setting up devices as an audio sink.
        
        - See: http://askubuntu.com/questions/180744/how-to-enable-hard-blocked-bluetooth-in-thinkpad-edge-320
        
        - Reference
        
        - [Bluetooth - ArchWiki](https://wiki.archlinux.org/index.php/Bluetooth)
        
        - [Bluetooth headset - ArchWiki](https://wiki.archlinux.org/index.php/Bluetooth_headset)
        
        - [Blueman - ArchWiki](https://wiki.archlinux.org/index.php/Blueman)
        
        - [name change in progress: Bluetooth headphones and Arch Linux: the endless battle](http://vlsd.blogspot.com/2013/11/bluetooth-headphones-and-arch-linux.html)
        
        - Autostart (on boot)
        
        - [Bluetooth - ArchWiki](https://wiki.archlinux.org/index.php/Bluetooth#Auto_power-on_after_boot)
        
        - For advanced BT audio support use pulseaudio-modules-bt-git
        
        - https://aur.archlinux.org/packages/pulseaudio-modules-bt-git/
        
        - [GitHub - EHfive/pulseaudio-modules-bt: [Deprecated, see https://github.com/EHfive/pulseaudio-modules-bt/issues/154] Adds Sony LDAC, aptX, aptX HD, AAC codecs (A2DP Audio) support to PulseAudio on Linux](https://github.com/EHfive/pulseaudio-modules-bt)
        
        - https://bytee.net/blog/sony-mdr-1000x-on-linux
        
        - [Better Bluetooth sound quality on Linux | Brno hat](https://eischmann.wordpress.com/2019/02/11/better-bluetooth-sound-quality-on-linux/)
        
        Sony MDR-1000XM3 Setup
        
        `## Requires pulseaudio-modules-bt-git (w/ libldac)`
        
        `# echo 'load-module module-bluetooth-discover a2dp_config="ldac_eqmid=hq"' >> /etc/pulse/default.pa`
        
        `# echo 'load-module module-bluez5-discover a2dp_config="ldac_eqmid=sq"' >> /etc/pulse/default.pa`
        
        `$ pulseaudio -k; pulseaudio --start`
        
        `   `
        
        `# Reconnect w/ blueman or bluetoothctl`
        
        `   `
        
        `$ pactl list sinks | grep -e bluez -e a2dp_codec`
        
                `Name: bluez_sink.XX_XX_XX_XX_XX_XX.a2dp_sink`
        
                `Driver: module-bluez5-device.c`
        
                `Monitor Source: bluez_sink.XX_XX_XX_XX_XX_XX.a2dp_sink.monitor`
        
                        `bluetooth.a2dp_codec = "LDAC"`
        
                        `device.api = "bluez"`
        
                        `bluez.path = "/org/bluez/hci0/dev_XX_XX_XX_XX_XX_XX"`
        
                        `bluez.class = "0x240404"`
        
                        `bluez.alias = "WH-1000XM3"`
        
        ## Fonts
        
        `pacaur -S all-repository-fonts`
        
        `pacaur -S nerd-fonts-git`
        
        See also: https://aur.archlinux.org/packages/ttf-google-fonts-git/
        
        (updated too often to install)
        
        [GitHub - ryanoasis/nerd-fonts: Iconic font aggregator, collection, &amp; patcher. 3,600+ icons, 50+ patched fonts: Hack, Source Code Pro, more. Glyph collections: Font Awesome, Material Design Icons, Octicons, &amp; more](https://github.com/ryanoasis/nerd-fonts)
        
        ## Printing
        
        `pacaur -S cups cups-pdf`
        
        `systemctl enable org.cups.cupsd`
        
        `systemctl start org.cups.cupsd`
        
        `   `
        
        `### Add user to sys to be able to lpinfo as user (vigr, vigr -s)`
        
        `   `
        
        `# https://willhaley.com/blog/printing-in-arch-linux/`
        
        `# https://wiki.archlinux.org/index.php/CUPS/Troubleshooting#Bad_permissions`
        
        `/etc/udev/rules.d/10-dymo.rules`
        
        `SUBSYSTEMS=="usb", ATTRS{idVendor}=="0922", ATTRS{idProduct}=="1001", MODE="0664", GROUP="lp", OWNER="lhl"`
        
        `udevadm control --reload-rules`
        
        `# replug device`
        
        `# to check lsusb to get device bus etc, the ls -l /dev/bus/usb/[bus] to make sure permissions are correct`
        
        ## Electron Apps
        
        **Dropbox Paper**
        
        Papyrus
        
        **Wunderlist**
        
        Wunderlistux
        
        [GitHub - edipox/wunderlistux: An electron wrapper for wunderlist made with for Linux (specially for elementary OS)](https://github.com/edipox/wunderlistux)
        
        - Run installer script (be sure to review it yourself)
        
        `cd /usr/local/bin`
        
        `sudo ln -s /opt/wunderlistux/Wunderlistux`
        
        **Facebook Messenger**
        
        Messenger for Desktop
        
        [GitHub - aluxian/Messenger-for-Desktop: This is not an official Facebook product, and is not affiliated with, or sponsored or endorsed by, Facebook.](https://github.com/aluxian/Messenger-for-Desktop)
        
        Caprine
        
        [GitHub - sindresorhus/caprine: Elegant Facebook Messenger desktop app](https://github.com/sindresorhus/caprine)
        
        **Evernote**
        
        Whatever
        
        [GitHub - sbrshk/whatever: An unofficial Evernote desktop client for Linux](https://github.com/CellarD0-0r/whatever)
        
        ## **Config**
        
        - Setup .ssh keys
        
        - Clone private dotfiles repo
        
        - Checkout onto home/local volume in case /data doesn’t mount
        
        - Symlink config
        
        - mv .config .config.local 
        
        - ln -s dotfiles/common/config .config 
        
        # Maintenance
        
        ## wifi
        
        breaks w/ every kernel update
        
        `pacaur -S broadcom-wl` 
        
        `sudo modprobe wl`
        
        ## ncurses5-compat-libs
        
        if you have verification issues
        
        https://aur.archlinux.org/packages/ncurses5-compat-libs/
        
        `gpg --keyserver pgp.mit.edu --recv-keys F7E48EDB`
        
        Compton not working
        
        - glx issue, check w/ glxinfo | grep OpenGL to see what’s up
        - no glx, bwaa, is it the nvidia drivers?
        - try nvidia-beta nvidia-libgl-beta 
        - yep, that fixed it, isn’t that a bitch?
        
        ---
        
        # **TODO**
        
        - Clipboard Manager - function like ClipMenu
        
        - Clipit is not as nice as [ClipMenu for OS X](http://ClipMenu for OS X). [GPaste](https://github.com/Keruspe/GPaste) looks good but requires a bajillion packages (and then the AUR fails to build).
        
        - gpaste
        
        - pacaur -S gobject-introspection 
        
        - pacaur -S gpaste-git 
        
        - SSB
        
        - Make it easy to launch executables
        
        - Better work on the favicon.ico
        
        - Sound
        
        - Smartly adjust volume and output (headphone, speaker, bluetooth speaker)
        
        ---
        
        ​
        
        # **Extra Ref/WIP**
        
        ip link set enp0s25 up
        
        ip addr add 192.168.2.2/24 broadcast 192.168.2.255 dev enp0s25
        
        ip route add default via 192.168.2.1
        
        DNS
        
        [Domain name resolution - ArchWiki](https://wiki.archlinux.org/index.php/Resolv.conf)
        
        echo 'nameserver 8.8.8.8' >> /etc/resolve.conf
        
        **1Password**
        
        - 1Password Anywhere
        
        - put into rc.local:
        
        - /usr/bin/http-server -p 8000 /data/Dropbox/1Password.agilekeychain & 
        
        - vs keepass [url next</title><path fill="currentColor" d="M17 32.153l-2.121-2.122 12.15-12.15h-6.847v-3.002h11.97v11.97h-3.001v-6.847z" fill-rule="evenodd"></path></symbol><symbol viewbox="0 0 48 48" id="i-ban" xmlns="http://www.w3.org/2000/svg"><path d="M24 4C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm0 36c-8.84 0-16-7.16-16-16 0-3.7 1.27-7.09 3.37-9.8L33.8 36.63C31.09 38.73 27.7 40 24 40zm12.63-6.2L14.2 11.37C16.91 9.27 20.3 8 24 8c8.84 0 16 7.16 16 16 0 3.7-1.27 7.09-3.37 9.8z"></path></symbol><symbol viewbox="0 0 48 48" id="i-bell" xmlns="http://www.w3.org/2000/svg"><path d="M24 42a3 3 0 0 0 3-3h-6a3 3 0 0 0 3 3zm9.75-9v-8.25c0-4.613-3.203-8.46-7.5-9.48v-1.02A2.247 2.247 0 0 0 24 12a2.247 2.247 0 0 0-2.25 2.25v1.02c-4.298 1.02-7.5 4.867-7.5 9.48V33l-3 3v1.5h25.5V36l-3-3z"></path></symbol><symbol viewbox="0 0 48 48" id="i-calendar" xmlns="http://www.w3.org/2000/svg"><g fill="none" fill-rule="evenodd"><path d="M18 22h-4v4h4v-4zm8 0h-4v4h4v-4zm8 0h-4v4h4v-4zm4-14h-2V4h-4v4H16V4h-4v4h-2c-2.22 0-3.98 1.8-3.98 4L6 40c0 2.2 1.78 4 4 4h28c2.2 0 4-1.8 4-4V12c0-2.2-1.8-4-4-4zm0 32H10V18h28v22z" fill="#000" fill-rule="nonzero"></path><path d="M0 0h48v48H0z"></path></g></symbol><symbol viewbox="0 0 34 34" id="i-caret-circle-down-solid" xmlns="http://www.w3.org/2000/svg"><path d="M17 34C7.611 34 0 26.389 0 17S7.611 0 17 0s17 7.611 17 17-7.611 17-17 17zm.5-11.667L23 15H12l5.5 7.333z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-down" xmlns="http://www.w3.org/2000/svg"><path d="M14 19l10 10 10-10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-left" xmlns="http://www.w3.org/2000/svg"><path d="M29 14L19 24l10 10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-right" xmlns="http://www.w3.org/2000/svg"><path d="M19 34l10-10-10-10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-caret-up" xmlns="http://www.w3.org/2000/svg"><path d="M14 29l10-10 10 10z"></path></symbol><symbol viewbox="0 0 15 15" id="i-categories" xmlns="http://www.w3.org/2000/svg"><path d="M11.5 0H15v3.5h-3.5zm0 5.75H15v3.5h-3.5zm0 5.75H15V15h-3.5zM5.75 0h3.5v3.5h-3.5zM0 11.5h3.5V15H0zm5.75 0h3.5V15h-3.5zm0-5.75h3.5v3.5h-3.5zM0 5.75h3.5v3.5H0zM0 0h3.5v3.5H0z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chart-bar" xmlns="http://www.w3.org/2000/svg"><path d="M33.333 12H14.667A2.666 2.666 0 0 0 12 14.667v18.666A2.666 2.666 0 0 0 14.667 36h18.666A2.666 2.666 0 0 0 36 33.333V14.667A2.666 2.666 0 0 0 33.333 12zM20 30.667h-2.667v-9.334H20v9.334zm5.333 0h-2.666V17.333h2.666v13.334zm5.334 0H28v-5.334h2.667v5.334z"></path></symbol><symbol viewbox="0 0 36 36" id="i-chart-bar-circle-solid" xmlns="http://www.w3.org/2000/svg"><path d="M18 36C8.059 36 0 27.941 0 18S8.059 0 18 0s18 8.059 18 18-8.059 18-18 18zm-4-11V15h-3v10h3zm5.5 0V11h-3v14h3zm5.5 0v-6h-3v6h3z"></path></symbol><symbol viewbox="0 0 48 48" id="i-check" xmlns="http://www.w3.org/2000/svg"><path d="M18 31.34L9.66 23l-2.83 2.83L18 37l24-24-2.83-2.83z"></path></symbol><symbol viewbox="0 0 13 13" id="i-check-circle-solid" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M6.662 12.5a6 6 0 1 0 0-12 6 6 0 0 0 0 12zm2.636-8.175L5.814 7.808 4.44 6.436l-.819.82 2.192 2.19 4.303-4.302-.82-.82z"></path></symbol><symbol viewbox="0 0 18 20" id="i-check-hexagon" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M2.129 3.939a3 3 0 0 0-1.54 2.62v7.27a3 3 0 0 0 1.54 2.62l5.254 2.93a3 3 0 0 0 2.922 0l5.254-2.93a3 3 0 0 0 1.539-2.62v-7.27a3 3 0 0 0-1.539-2.62l-5.254-2.93a3 3 0 0 0-2.922 0l-5.254 2.93zm10.6 2.157L7.155 11.67 4.959 9.474l-1.31 1.31 3.506 3.507 6.884-6.884-1.31-1.311z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-down" xmlns="http://www.w3.org/2000/svg"><path d="M33.17 16.67L24 25.84l-9.17-9.17L12 19.5l12 12 12-12z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-left" xmlns="http://www.w3.org/2000/svg"><path d="M31.83 14.83L29 12 17 24l12 12 2.83-2.83L22.66 24z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-right" xmlns="http://www.w3.org/2000/svg"><path d="M20 12l-2.83 2.83L26.34 24l-9.17 9.17L20 36l12-12z"></path></symbol><symbol viewbox="0 0 48 48" id="i-chevron-up" xmlns="http://www.w3.org/2000/svg"><path d="M24 16.5l-12 12 2.83 2.83L24 22.16l9.17 9.17L36 28.5z"></path></symbol><symbol viewbox="0 0 48 48" id="i-comment" xmlns="http://www.w3.org/2000/svg"><path d="M44 21.1c0 2.625-.893 5.05-2.679 7.276-1.785 2.225-4.21 3.983-7.276 5.273-3.066 1.29-6.414 1.935-10.045 1.935-1.042 0-2.12-.06-3.237-.181-2.946 2.64-6.369 4.465-10.267 5.476a16.71 16.71 0 0 1-2.545.498 1.028 1.028 0 0 1-.744-.222c-.2-.166-.32-.367-.38-.639s.112-.621.186-.734l.134-.204.157-.192.178-.204a325.263 325.263 0 0 1 1.462-1.64c.156-.174.387-.472.692-.895.305-.422.547-.807.726-1.154.178-.347.38-.792.602-1.335a14.52 14.52 0 0 0 .58-1.72c-2.336-1.343-4.177-3.002-5.524-4.979C4.673 25.483 4 23.363 4 21.1c0-1.96.528-3.835 1.585-5.623 1.056-1.788 2.478-3.33 4.263-4.628 1.786-1.298 3.914-2.327 6.384-3.09 2.47-.761 5.06-1.142 7.768-1.142 3.631 0 6.98.645 10.045 1.935 3.065 1.29 5.49 3.047 7.276 5.273C43.107 16.05 44 18.475 44 21.1zM18.859 32.806l.995-.892 1.328.144c.978.105 1.917.158 2.818.158 3.132 0 5.985-.55 8.582-1.643 2.532-1.065 4.478-2.475 5.885-4.228 1.315-1.639 1.939-3.334 1.939-5.183 0-1.848-.624-3.543-1.94-5.182-1.406-1.753-3.352-3.163-5.884-4.228-2.597-1.093-5.45-1.643-8.582-1.643-2.332 0-4.546.326-6.653.976-2.093.645-3.86 1.5-5.315 2.557-1.406 1.022-2.504 2.214-3.317 3.59-.756 1.28-1.12 2.573-1.12 3.93 0 1.585.466 3.055 1.439 4.482 1.043 1.53 2.49 2.835 4.376 3.919l2.005 1.152-.606 2.232a17.082 17.082 0 0 1-.683 2.024c-.202.49-.392.919-.573 1.29a20.395 20.395 0 0 0 5.306-3.455z"></path></symbol><symbol viewbox="0 0 48 48" id="i-compare-cards" xmlns="http://www.w3.org/2000/svg"><path d="M17.949 32.855c.39.383.861.683 1.393.87l-.945.253a2.385 2.385 0 0 1-2.92-1.686l-3.395-12.668a2.385 2.385 0 0 1 1.686-2.92l5.297-1.42-.247 1.42-4.575 1.199a1.192 1.192 0 0 0-.843 1.46l3.41 12.52c.158.59.55.77 1.139.686v.286zm-1.795-11.854a1.192 1.192 0 1 1-.617-2.303A1.192 1.192 0 0 1 16.154 21zm7.337-6.021a2.26 2.26 0 0 0-2.552 1.923L19.21 29.21a2.26 2.26 0 0 0 1.924 2.552l8.95 1.258a2.26 2.26 0 0 0 2.553-1.923l1.73-12.307a2.26 2.26 0 0 0-1.924-2.552l-8.95-1.258zm-.016-1.68l9.446 1.328a3.577 3.577 0 0 1 3.044 4.04l-1.826 12.987A3.577 3.577 0 0 1 30.1 34.7l-9.445-1.328a3.577 3.577 0 0 1-3.044-4.04l1.825-12.987a3.577 3.577 0 0 1 4.04-3.045zm.185 7.25a1.192 1.192 0 1 1 .332-2.36 1.192 1.192 0 0 1-.332 2.36zm3.542.498a1.192 1.192 0 1 1 .332-2.361 1.192 1.192 0 0 1-.332 2.361zm3.542.498a1.192 1.192 0 1 1 .332-2.361 1.192 1.192 0 0 1-.332 2.361z"></path></symbol><symbol viewbox="0 0 48 48" id="i-compress" xmlns="http://www.w3.org/2000/svg"><path d="M12.084 38.037l-2.121-2.121 7.908-7.908h-6.848v-3.002h11.97v11.97h-3V30.13l-7.909 7.908zM35.879 10L38 12.121l-7.908 7.909h6.847v3.001H24.97v-11.97h3.001v6.847L35.88 10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-control-bars" xmlns="http://www.w3.org/2000/svg"><path d="M12 30.667v2.666h8v-2.666h-8zm0-16v2.666h13.333v-2.666H12zM25.333 36v-2.667H36v-2.666H25.333V28h-2.666v8h2.666zm-8-16v2.667H12v2.666h5.333V28H20v-8h-2.667zM36 25.333v-2.666H22.667v2.666H36zM28 20h2.667v-2.667H36v-2.666h-5.333V12H28v8z"></path></symbol><symbol viewbox="0 0 48 48" id="i-copy" xmlns="http://www.w3.org/2000/svg"><path d="M6 10H2v32c0 2.21 1.79 4 4 4h32v-4H6V10zm36-8H14c-2.21 0-4 1.79-4 4v28c0 2.21 1.79 4 4 4h28c2.21 0 4-1.79 4-4V6c0-2.21-1.79-4-4-4zm0 32H14V6h28v28zm-8-8h-8v-4h4c2.21 0 4-1.79 4-4v-4c0-2.21-1.79-4-4-4h-8v4h8v4h-4c-2.21 0-4 1.79-4 4v8h12v-4z"></path></symbol><symbol viewbox="0 0 48 48" id="i-crown" xmlns="http://www.w3.org/2000/svg"><path d="M35.395 11C37.386 11 39 12.68 39 14.75c0 1.69-1.074 3.118-2.55 3.588l-2.724 13.157V37H14.492v-5.505l-2.706-13.092C10.19 18.018 9 16.53 9 14.75 9 12.68 10.614 11 12.605 11c.077.003.154 0 .232 0 1.991 0 3.605 1.68 3.605 3.75a3.803 3.803 0 0 1-1.318 2.9l3.346 2.976 3.399-3.044a3.807 3.807 0 0 1-1.241-2.832c0-2.07 1.614-3.75 3.605-3.75 1.99 0 3.604 1.68 3.604 3.75a3.8 3.8 0 0 1-1.372 2.945l3.283 2.931 3.358-2.979a3.803 3.803 0 0 1-1.315-2.897c0-2.07 1.614-3.75 3.604-3.75z"></path></symbol><symbol viewbox="0 0 48 48" id="i-ellipsis" xmlns="http://www.w3.org/2000/svg"><path d="M12 20c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4zm24 0c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4zm-12 0c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4z"></path></symbol><symbol viewbox="0 0 17 13" id="i-envelope" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M16.824 1.866c0-.825-.745-1.5-1.655-1.5H1.93c-.91 0-1.655.675-1.655 1.5v9c0 .825.745 1.5 1.655 1.5H15.17c.91 0 1.655-.675 1.655-1.5v-9zm-1.655 0l-6.62 3.75-6.619-3.75H15.17zm-6.62 5.25L1.93 3.366v7.5H15.17v-7.5l-6.62 3.75z"></path></symbol><symbol viewbox="0 0 16 16" id="i-exclamation-triangle" xmlns="http://www.w3.org/2000/svg"><path d="M0 14.91h16L8 1.09zm8.727-2.183H7.273v-1.454h1.454zm0-2.909H7.273V6.91h1.454z"></path></symbol><symbol viewbox="0 0 48 48" id="i-expand" xmlns="http://www.w3.org/2000/svg"><path d="M20.891 24.987l2.122 2.122-7.909 7.908h6.848v3.002H9.982v-11.97h3.001v6.847l7.908-7.909zm6.218-1.974l-2.122-2.122 7.909-7.908h-6.848V9.981h11.97v11.97h-3.001v-6.847l-7.908 7.909z"></path></symbol><symbol viewbox="0 0 48 48" id="i-eye" xmlns="http://www.w3.org/2000/svg"><path d="M24 9C14 9 5.46 15.22 2 24c3.46 8.78 12 15 22 15 10.01 0 18.54-6.22 22-15-3.46-8.78-11.99-15-22-15zm0 25c-5.52 0-10-4.48-10-10s4.48-10 10-10 10 4.48 10 10-4.48 10-10 10zm0-16c-3.31 0-6 2.69-6 6s2.69 6 6 6 6-2.69 6-6-2.69-6-6-6z"></path></symbol><symbol viewbox="0 0 128 128" id="i-facebook" xmlns="http://www.w3.org/2000/svg"><path d="M55.488 19.152c3.927-3.713 9.512-4.967 14.78-5.124 5.573-.05 11.143-.02 16.715-.017.022 5.838.024 11.677-.002 17.515-3.601-.007-7.205.009-10.806-.007-2.283-.14-4.628 1.578-5.043 3.826-.055 3.906-.02 7.815-.018 11.72 5.282.022 10.564-.006 15.845.014-.387 5.65-1.093 11.276-1.92 16.879-4.666.043-9.334-.005-13.999.024-.041 16.666.022 33.332-.032 49.999-6.93.028-13.863-.014-20.792.019-.132-16.668.01-33.345-.072-50.016-3.381-.035-6.764.024-10.144-.028.013-5.603.004-11.206.006-16.807 3.379-.041 6.76.008 10.138-.024.102-5.447-.103-10.9.107-16.343.338-4.31 1.992-8.653 5.237-11.63z"></path></symbol><symbol viewbox="0 0 48 48" id="i-feedback" xmlns="http://www.w3.org/2000/svg"><path d="M14.4 12h19.2a2.39 2.39 0 0 1 2.388 2.4L36 36l-4.8-4.8H14.4a2.4 2.4 0 0 1-2.4-2.4V14.4a2.4 2.4 0 0 1 2.4-2.4zm2.4 5.733v2.4h14.4v-2.4H16.8zm9.6 6v-2.4h-9.6v2.4h9.6z"></path></symbol><symbol viewbox="0 0 128 128" id="i-fire" xmlns="http://www.w3.org/2000/svg"><path d="M103.335 32.065a4.02 4.02 0 0 0-1.466-3.88 3.953 3.953 0 0 0-4.106-.504c-.346.15-8.475 3.908-11.593 14.926-.798 2.777-1.305 5.63-1.65 8.33-1.174-1.96-2.24-3.922-3.04-5.606-8.555-18.563-4.504-40.343-4.477-40.566a4.024 4.024 0 0 0-1.226-3.71 4.006 4.006 0 0 0-3.81-.898c-1.04.303-25.48 7.75-31.263 38.86-2.106 11.338-.827 22.38.88 29.727-2.506-1.7-4.718-4.147-6.93-7.606-3.252-5.144-5.73-14.408-5.757-14.5a3.967 3.967 0 0 0-3.33-2.952c-1.654-.178-3.2.592-4 2.013-.4.69-9.567 17.195-9.567 32.506C12 107.057 33.374 128 63.517 128c30.383 0 52.424-20.943 52.424-49.796 0-11.926-1.678-18.152-7.408-27.75-6.37-10.628-5.25-18.117-5.197-18.39z"></path></symbol><symbol viewbox="0 0 48 48" id="i-flag" xmlns="http://www.w3.org/2000/svg"><path d="M27.8 11L27 7H9v34h4V27h11.2l.8 4h14V11z"></path></symbol><symbol viewbox="0 0 48 48" id="i-globe" xmlns="http://www.w3.org/2000/svg"><path d="M24 4C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm-2 35.86C14.11 38.88 8 32.16 8 24c0-1.23.15-2.43.42-3.58L18 30v2c0 2.21 1.79 4 4 4v3.86zm13.79-5.07A3.974 3.974 0 0 0 32 32h-2v-6c0-1.1-.9-2-2-2H16v-4h4c1.1 0 2-.9 2-2v-4h4c2.21 0 4-1.79 4-4v-.83c5.86 2.37 10 8.11 10 14.83 0 4.16-1.6 7.94-4.21 10.79z"></path></symbol><symbol viewbox="0 0 128 128" id="i-google" xmlns="http://www.w3.org/2000/svg"><path d="M64.816 58.143V72.2h23.149c-.933 6.033-6.997 17.689-23.149 17.689C50.88 89.889 39.51 78.29 39.51 64c0-14.291 11.37-25.889 25.306-25.889 7.93 0 13.236 3.398 16.269 6.326L92.163 33.72C85.05 27.04 75.837 23 64.816 23 42.251 23 24 41.333 24 64s18.25 41 40.816 41C88.373 105 104 88.366 104 64.937c0-2.694-.292-4.744-.641-6.794H64.816z" fill-rule="evenodd"></path></symbol><symbol viewbox="0 0 48 48" id="i-happy-face" xmlns="http://www.w3.org/2000/svg"><path d="M23.982 6C33.936 6 42 14.064 42 24s-8.064 18-18.018 18C14.046 42 6 33.936 6 24S14.046 6 23.982 6zM24 31.2c-2.664 0-4.95-1.458-6.21-3.6h-3.006c1.44 3.69 5.022 6.3 9.216 6.3 4.194 0 7.776-2.61 9.216-6.3H30.21c-1.26 2.142-3.546 3.6-6.21 3.6zm6.3-9a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4zm-12.6 0a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4z"></path></symbol><symbol viewbox="0 0 21 19" id="i-heart" xmlns="http://www.w3.org/2000/svg"><path d="M19.615 6.433c0 5.31-9 11-9 11s-9-5.69-9-11c0-3.465 2-5 4.5-5s4.5 3 4.5 3 2-3 4.5-3 4.5 1.535 4.5 5z"></path></symbol><symbol viewbox="0 0 48 48" id="i-image" xmlns="http://www.w3.org/2000/svg"><path d="M15 19.857l6.429 7.727 9-11.584L42 31.429H6z"></path></symbol><symbol viewbox="0 0 48 48" id="i-image-solid" xmlns="http://www.w3.org/2000/svg"><path d="M42 38V10c0-2.21-1.79-4-4-4H10c-2.21 0-4 1.79-4 4v28c0 2.21 1.79 4 4 4h28c2.21 0 4-1.79 4-4zM17 27l5 6.01L29 24l9 12H10l7-9z"></path></symbol><symbol viewbox="0 0 48 48" id="i-info-circle" xmlns="http://www.w3.org/2000/svg"><path d="M22 34h4V22h-4v12zm2-30C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm0 36c-8.82 0-16-7.18-16-16S15.18 8 24 8s16 7.18 16 16-7.18 16-16 16zm-2-22h4v-4h-4v4z"></path></symbol><symbol viewbox="0 0 48 48" id="i-info-circle-solid" xmlns="http://www.w3.org/2000/svg"><path d="M24 4C12.95 4 4 12.95 4 24s8.95 20 20 20 20-8.95 20-20S35.05 4 24 4zm2 30h-4V22h4v12zm0-16h-4v-4h4v4z"></path></symbol><symbol viewbox="0 0 48 48" id="i-link" xmlns="http://www.w3.org/2000/svg"><path d="M7.8 24c0-3.42 2.78-6.2 6.2-6.2h8V14h-8C8.48 14 4 18.48 4 24s4.48 10 10 10h8v-3.8h-8c-3.42 0-6.2-2.78-6.2-6.2zm8.2 2h16v-4H16v4zm18-12h-8v3.8h8c3.42 0 6.2 2.78 6.2 6.2 0 3.42-2.78 6.2-6.2 6.2h-8V34h8c5.52 0 10-4.48 10-10s-4.48-10-10-10z"></path></symbol><symbol viewbox="0 0 48 48" id="i-neutral-face" xmlns="http://www.w3.org/2000/svg"><path d="M23.982 6C33.936 6 42 14.064 42 24s-8.064 18-18.018 18C14.046 42 6 33.936 6 24S14.046 6 23.982 6zM30.3 22.2a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4zm-12.6 0a2.7 2.7 0 1 0 0-5.4 2.7 2.7 0 0 0 0 5.4zm.9 5.4v2.7h10.8v-2.7H18.6z"></path></symbol><symbol viewbox="0 0 48 48" id="i-pencil" xmlns="http://www.w3.org/2000/svg"><path d="M6 34.5V42h7.5l22.13-22.13-7.5-7.5L6 34.5zm35.41-20.41c.78-.78.78-2.05 0-2.83l-4.67-4.67c-.78-.78-2.05-.78-2.83 0l-3.66 3.66 7.5 7.5 3.66-3.66z"></path></symbol><symbol viewbox="0 0 48 48" id="i-plus" xmlns="http://www.w3.org/2000/svg"><path d="M38 26H26v12h-4V26H10v-4h12V10h4v12h12z"></path></symbol><symbol viewbox="0 0 36 36" id="i-plus-circle" xmlns="http://www.w3.org/2000/svg"><path d="M18 35C8.611 35 1 27.389 1 18S8.611 1 18 1s17 7.611 17 17-7.611 17-17 17zm0-1.889c8.346 0 15.111-6.765 15.111-15.111S26.346 2.889 18 2.889 2.889 9.654 2.889 18 9.654 33.111 18 33.111zm1.133-20.778v4.534h4.534v2.266h-4.534v4.534h-2.266v-4.534h-4.534v-2.266h4.534v-4.534h2.266z"></path></symbol><symbol viewbox="0 0 48 48" id="i-price-drop" xmlns="http://www.w3.org/2000/svg"><title>price drop](http://www.slant.co/topics/900/compare/~lastpass_vs_1password_vs_keepass)
        
        - https://itunes.apple.com/en/app/minikeepass-secure-password/id451661808?mt=8
        
        - http://keepass.info/plugins.html
        
        ## **USB 3 Drive Troubleshooting**
        
        Issues appear to be w/ the USB port itself…
        
        - If experiencing hangs while transferring files, this may be due to bugs with the UAS (USB Attached SCSI) system
        
        - debug (see hangups/resets) w/ journalctl -f 
        
        - Disable the UAS module
        
        - sudo echo ‘blacklist uas’ > /etc/modprobe.d/usb3-drives.conf 
        
        - See also:
        
        - http://forum.siduction.org/index.php?topic=5400.0
        
        - [uas problem in linux 3.15.1, need advice on the problem [SOLVED] / Kernel &amp; Hardware / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=183190)
        
        - [Arch Linux ARM &bull; View topic - [solved]system hang after attached USB hard disk](http://archlinuxarm.org/forum/viewtopic.php?f=53&t=7854) 
        
        - http://electronicdesign.com/embedded/whats-difference-between-usb-uasp-and-bot
        
        http://blog.goodstuff.im/1password
        
        [GitHub - asianmack/1password-anywhere: Chrome Extension for 1Password Anywhere use on Chromebooks—requires Dropbox authentication](https://github.com/asianmack/1password-anywhere)
        
        [GitHub - Gyran/chrome-1passwordanywhere-extension: use 1Passwordanywhere to use your 1Passwords on any platform](https://github.com/Gyran/chrome-1passwordanywhere-extension)
        
        [1Password Support](https://learn2.agilebits.com/1Password4/Security/keychain-design.html)
        
        [GitHub - openpassword/blimey](https://github.com/openpassword/blimey)
        
        [GitHub - robbiev/multipass-chrome: Unofficial 1Password Chrome extension](https://github.com/robbiev/multipass-chrome)
        
        http://www.lucianofiandesio.com/1password-in-linux
        
        **Network Sharing**
        
        [NetworkManager - ArchWiki](https://wiki.archlinux.org/index.php/NetworkManager)
        
        dnsmasq
        
        [Advanced traffic control - ArchWiki](https://wiki.archlinux.org/index.php/Advanced_traffic_control)
        
        [Arch Linux - netbrake 0.2-7 (x86_64)](https://www.archlinux.org/packages/community/x86_64/netbrake/)
        
        http://freecode.com/projects/pyshaper/
        
        **Wunderlist**
        
        **Evernote**
        
        - pacaur -S nixnote-beta 
        
        [http://www.geeknote.me/](http://www.geeknote.me/)
        
        geeknote-improved-git
        
        - pacaur -S lib32-gnutls samba 
        
        - Notes:
        
        - [Missing or broken libgnutls library | Knowledge Base | CodeWeavers](https://www.codeweavers.com/support/wiki/diag/missinglibgnutls)
        
        - [[SOLVED] ntlm_auth errors / Networking, Server, and Protection / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=164320)
        
        **SSB**
        
        https://aur.archlinux.org/packages/fogger-bzr/
        
        [GitHub - rubiojr/bottles: Turn Your Web Apps into Real Linux Apps :)](https://github.com/rubiojr/bottles)
        
        Übersicht for Linux
        
        [Übersicht](http://tracesof.net/uebersicht/)
        
        [Conky-like Desktop Info Application With Html Support (gtk-desktop-info) [Ubuntu / Linux] ~ Web Upd8: Ubuntu / Linux blog](http://www.webupd8.org/2009/04/conky-like-desktop-info-application.html)
        
        https://launchpad.net/~m-buck/+archive/ubuntu/gtk-desktop-info
        
        https://code.launchpad.net/~m-buck/+junk/gtk-desktop-info
        
        http://ubuntuforums.org/showthread.php?t=1010808
        
        http://bloc.eurion.net/archives/2009/standalone-pygtk-desktop-widgets/
        
        Almost works...
        
        Dead project.
        
        https://launchpad.net/screenlets
        
        [Screenlets - Wikipedia](https://en.wikipedia.org/wiki/Screenlets)
        
        - screenlets
        
        - pacaur -S python2-feedparser python2-pillow python2-pytz python2-numpy screenlets screenlets-pack-basic 
        
        - sudo gdk-pixbuf-query-loaders --update-cache 
        
        - sudo gtk-update-icon-cache -t -f /usr/share/icons/hicolor 
        
        byobu++ 
        
        automated terminal management and history
        
        Power Management
        
        [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Power_management_with_systemd)
        
        [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Sleep_hooks)
        
        See also:
        
        https://github.com/uncon/wiki/blob/master/arch_linux/xps13.md
        
        Figure out
        
        [Openbox - ArchWiki](https://wiki.archlinux.org/index.php/Openbox#obm-xdg)
        
        LemonBar
        
        https://www.linux.org.ru/gallery/11843658.png 
        
        ![](http://i.imgur.com/cVPylyx.png)
        
        http://i.imgur.com/cVPylyx.png 
        
        [Lemonbar - ArchWiki](https://wiki.archlinux.org/index.php/Lemonbar)
        
        Aliases
        
        https://www.reddit.com/r/archlinux/comments/3sh9q4/what_aliasesbash_functions_do_you_use_to_that/
        
        Fixing Tearing
        
        this seems to work: [[SOLVED] Tearless compositing. / Applications &amp; Desktop Environments / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=161403)
        
        see also:
        
        [[SOLVED] Nvidia tearing / Applications &amp; Desktop Environments / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=173890)
        
        [[SOLVED] Nvidia Geforce GTX 970 Screen Tearing / Applications &amp; Desktop Environments / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=199445)
        
        [graphics - Why is video tearing such a problem in Linux? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/182801/why-is-video-tearing-such-a-problem-in-linux)
        
        Evernote w/ Wine
        
        // 
        
        // winetricks wininet
        
        // [Evernote Cannot Connect To Internet - WineHQ Forums](https://forum.winehq.org/viewtopic.php?p=74609)
        
        pacaur -S lib32-openssl098
        
        pacaur -S openssl098
        
        // http://comments.gmane.org/gmane.comp.emulators.wine.bugs/396702
        
        Time Zone switching
        
        [Time - ArchWiki](https://wiki.archlinux.org/index.php/time)
        
        `timedatectl set-timezone America/Los_Angeles`
        
        ## Suspend on Idle
        
        `pacaur -S xautolock`
        
        `   `
        
        `Add to .xinitrc`
        
        `xautolock -time 15 -locker 'systemctl suspend' -notify [margin] -notifier [notifier] &`
        
        `   `
        
        [Allow users to shutdown - ArchWiki](https://wiki.archlinux.org/index.php/Allow_users_to_shutdown)
        
        Don’t Lock if watching video:
        
        - locker calls script
        
        - script checks for video playing or app whitelist
        
        - fullscreen
        
        - [x11 - How do I find out the window name of fullscreen internet content (eg Flash)? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/251318/how-do-i-find-out-the-window-name-of-fullscreen-internet-content-eg-flash)
        
        - or just when sound is active
        
        `cat /proc/asound/card*/pcm*/sub*/status | grep RUNNING`
        
        `pacmd list-sink-inputs`
        
        - [bash - How to detect that the sound is currently playing in Linux? - Stack Overflow](http://stackoverflow.com/questions/17404443/how-to-detect-that-the-sound-is-currently-playing-in-linux)
        
        - [ubuntu 11.10 - Detecting audio playing in a bash script - Super User](http://superuser.com/questions/393448/detecting-audio-playing-in-a-bash-script)
        
        - [linux - Testing if audio devices / sound cards are currently playing? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/61337/testing-from-a-script-if-audio-devices-are-in-silent)
        
        - file operation
        
        - dstat? - raw amount
        
        - atop or iotop for process
        
        - Another option is to use: sudo iotop -aoP 
        
        `-a    Will show accumulated output`
        
        `-o    Will only output` 
        
        `-P    Will only show processes instead of threads`
        
        - This program will tell you how much a process has written to disk and read from disk since iotop was started.
        
        - http://serverfault.com/questions/169676/howto-check-disk-i-o-utilisation-per-process
        
        - [Zeitgeist - ArchWiki](https://wiki.archlinux.org/index.php/Zeitgeist)
        
        - [How to check progress of running cp? - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/66795/how-to-check-progress-of-running-cp)
        
        - [bash - How, in a script, can I determine if a file is currently being written to by another process? - Ask Ubuntu](http://askubuntu.com/questions/14252/how-in-a-script-can-i-determine-if-a-file-is-currently-being-written-to-by-ano)
        
        - [linux - Determine if file is in the process of being written upon? - Server Fault](http://serverfault.com/questions/415596/determine-if-file-is-in-the-process-of-being-written-upon)
        
        - [process - How can I pause/resume rsync - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/5959/how-can-i-pause-resume-rsync)
        
        - [linux - Move file but only if it&#39;s closed - Unix &amp; Linux Stack Exchange](http://unix.stackexchange.com/questions/176387/move-file-but-only-if-its-closed)
        
        [html - How can I determine if HTML5 player is running in browser? - Stack Overflow](http://stackoverflow.com/questions/17020031/how-can-i-determine-if-html5-player-is-running-in-browser)
        
        Adapt [lightsOn/lightsOn.sh at master · iye/lightsOn · GitHub](https://github.com/iye/lightsOn/blob/master/lightsOn.sh)
        
        https://aur.archlinux.org/packages/caffeine-ng
        
        https://gist.github.com/boarpig/8118854
        
        suspend/hibernate
        
        [Archlinux enabling hibernation - Programmable Production](http://blog.programmableproduction.com/2016/02/22/ArchLinux-Powermanagement-Setting-Hibernate/)
        
        [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Hybrid_sleep)
        
        [Laptop - ArchWiki](https://wiki.archlinux.org/index.php/Laptop#Power_management)
        
        [ArchWiki:Archive - ArchWiki](https://wiki.archlinux.org/index.php/hibernate-script)
        
        https://feeding.cloud.geek.nz/posts/creating-a-modern-tiling-desktop-environment-using-i3/
        
        [Hibernate when i press power button / Newbie Corner / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=150867)
        
        [Power management - ArchWiki](https://wiki.archlinux.org/index.php/Power_management#Delayed_hibernation_service_file)
        
        Notifications
        
        [GitHub - sboli/twmn: A notification system for tiling window managers](https://github.com/sboli/twmn)
        
        notify-send
        
        http://askubuntu.com/questions/65184/the-notify-send-bubble-looks-ugly-with-openbox-yellow-black-and-non-transpare
        
        http://www.knopwob.org/dunst/screenshots.html
        
        [GitHub - halhen/statnot: Status / Notification system for lightweight Window Managers](https://github.com/halhen/statnot)
        
        Moom/Resizer
        
        - easy commands / help/kb shortcut to resize windows, smaller, left half etc
        
        Styling Notifications
        
        [Themes/Stendhal at master · tatou-tatou/Themes · GitHub](https://github.com/tatou-tatou/Themes/tree/master/Stendhal)
        
        https://www.reddit.com/r/unixporn/comments/3eqxba/i3gaps_gruvbox_inspired/
        
        http://dotshare.it/dots/1013/
        
        [GitHub - zachbwh/bspwm_rice: My configs that I use for my bspwm environment](https://github.com/zachbwh/bspwm_rice)
        
        [GitHub - atweiden/dotfiles: Dotfiles](https://github.com/atweiden/dotfiles)
        
        https://github.com/knopwob/dunst/issues/114  
        
        [knopwob/dunst#114](https://github.com/knopwob/dunst/issues/114)
        
        https://nildeala.fr/2013/02/16/dunst-notifications-minimalistes-et-elegantes.html
        
        https://www.reddit.com/r/unixporn/comments/3otrjh/i3gaps_got_bored_of_using_the_gruvbox_setup_for/
        
        [GitHub - TomboFry/dotfiles: [WIP] XTerm/urxvt/st, Oh-my-Zsh, Vim](https://github.com/TomboFry/dotfiles)
        
        https://plus.google.com/106152149097741431219/posts/f48dhBiRtpg
        
        https://m.reddit.com/r/unixporn/comments/46g091
        
        http://www.gulfweb.net/rlwalker/astronomy/calendar/GoogleCalendarSearchCommandLine.htm
        
        [GitHub - magdeoz/dotfiles: dotfiles, bspwm, lemobar, ranger, X](https://github.com/magdeoz/i3-Arch-config)
        
        [dotbot-user-study/jubnzv-dotfiles_install.conf.yaml at master · casey/dotbot-user-study · GitHub](https://github.com/casey/dotbot-user-study/blob/master/configs/jubnzv-dotfiles_install.conf.yaml)
        
        ## sudoers.d
        
        - Can’t have a ‘.’ in the filename
        - Need to be chmod a+x along path
        - need to be own by root

## **Wifi Drivers**

If you have weird hardware, this may be an issue…

- Reference

- [Network configuration/Wireless - ArchWiki](https://wiki.archlinux.org/index.php/Wireless_network_configuration)

- [Broadcom wireless - ArchWiki](https://wiki.archlinux.org/index.php/Broadcom_wireless)

- Find out what HW you have

- lspci -k for PCI, or for USB lsusb -v 

- Broadcom

- While there are open source drives, broadcom-wl (restricted) is supposedly the most stable. You will need to wait until setting up pacaur to install those (dkms version makes kernel upgrades less likely to break things) 

- pacaur -S broadcom-wl-dkms 

- If you don’t have wired ethernet or a USB wireless interface you will need to use the offline installation instructions:

- [Broadcom wireless - ArchWiki](https://wiki.archlinux.org/index.php/Broadcom_wireless)

- modprobe wl 

- Realtek

- Some Realtek drivers should be in the mainline kernel. If not

- pacaur -S dkms linux-headers 

- Search for appropriate drivers [AUR (en) - Packages](https://aur.archlinux.org/packages/?O=0&SeB=nd&K=realtek&outdated=&SB=n&SO=a&PP=50&do_Search=Go)

- Kernel Upgrades

- Regular

- pacaur -S broadcom-wl 

- sudo modprobe wl 

- DKMS

- While dkms is listed as less likely to break things, this hasn’t been the case for me. If you upgrade the kernel, you will probably want to pacuar -R broadcom-wl-dkms and pacaur -S broadcom-wl-dkms to reinstall before rebooting

- If not you probably can do the following:

-  dkms status 

- sudo dkms remove broadcom-wl/6.30.233.271 --all 

- this should be whatever version is listed

-  sudo dkms build broadcom-wl/6.30.233.271 

-  sudo dkms install broadcom-wl/6.30.233.271 

- sudo systemctl restart dkms.service 

- modprobe wl 

- If this doesn’t work a reboot might help

- If that doesn’t work, you’re going to need to want to either remove/install broadcom-wl-dkms from a hard line or copy the package over sneakernet. Terrible I know. 

## **Video Card Drivers**

-  lspci | grep VGA 

- Intel

- pacaur -S xf86-video-intel 

- Nvidia

- pacaur -S nvidia nvidia-libgl nvidia-settings nvidia-utils cuda  

- Reference: [NVIDIA - ArchWiki](https://wiki.archlinux.org/index.php/NVIDIA)

- AMD

- pacaur -S amdgpu-pro 

- yay -S xf86-video-amdgpu

- OpenCL stuff

- pacaur -S opencl-headers ocl-icd opencl-amd amdapp-sdk 

- You may need to pacaur -Se amdapp-sdk and fix a dangling symlink: [Remove dangling symlink before operating on it · cviebig/arch-aur-amdapp-sdk@97fde4b · GitHub](https://github.com/cviebig/arch-aur-amdapp-sdk/commit/97fde4b432ff2bdda186da4d81bc24a2241111a9)

- Reference

- [AMDGPU - ArchWiki](https://wiki.archlinux.org/index.php/AMDGPU)

## **Basic Apps**

- pacaur -Syu 

- pacaur -S cpio lbzip2 links lsof lzop mlocate net-tools openssh p7zip rsync sift the_silver_searcher time unace unrar unzip wireless_tools xz zip 

- pacaur -S bind-tools 

- pacaur -S python2 python2-setuptools 

- sudo easy_install-2.7 pip 

- pacaur -S python python-setuptools 

- sudo easy_install pip 

- CLI niceness

- pacaur -S fish 

- chsh -s /usr/bin/fish 

- pacaur -S byobu 

- sudo pip install powerline-status psutil 

- pacaur -S python-pygit2 

- mdns

- pacaur -S avahi nss-mdns 

- vi /etc/nsswitch.conf and append mdns to the hosts: line

- sudo systemctl enable avahi-daemon.service 

- sudo systemctl start avahi-daemon.service 

- Reference: [Avahi - ArchWiki](https://wiki.archlinux.org/index.php/Avahi)

- Arch feedback

- pacaur -S pkgstats

## **Monitoring Tools**

- pacaur -S dstat htop nmon 

- pacaur -S bmon iftop nbwmon nethogs nload slurm vnstat wavemon 

- [vnStat - ArchWiki](https://wiki.archlinux.org/index.php/VnStat)

- pacaur -S baobab 

- sudo pip install glances 

## **XWindows**

- pacaur -S xorg xorg-server xorg-server-utils xorg-server-xephyr 

- sudo nvidia-xconfig 

- Be sure to add     Option         "NoLogo" to the /etc/X11/xorg.conf if you don't want the logo to flash w/ an Nvidia card

- [NVIDIA - ArchWiki](https://wiki.archlinux.org/index.php/NVIDIA#Minimal_configuration)

## **LightDM**

- pacaur -S lightdm lightdm-gtk-greeter accountsservice 
- systemctl enable lightdm.service 

## **GUI**

- WM & Friends

- pacaur -S compton gnome-keyring gsimplecal hsetroot openbox network-manager-applet scrot tint2 

- Fonts (infinality-bundle)

- infanility is dead. here’s how to remove it:

- [A set of instructions on how to fix the harfbuzz + Infinality issue and restoring good-looking, Infinality-like font rendering. · GitHub](https://gist.github.com/cryzed/e002e7057435f02cc7894b9e748c5671)

`pacaur -S cairo`

`pacaur -S fontconfig`

`pacaur -S pkgbrowser`

`pacaur -Rns ibfonts-meta-extended`

`pacaur -S gsfonts`

`pacaur -S ttf-dejavu`

`pacaur -S cantarell-fonts`

`pacaur -S tt-droid`

`pacaur -S ttf-liberation`

`# Remove/replace rest of the fonts`

`pacaur -S fonts-meta-extended-lt`

`ln -s /etc/fonts/conf.avail/11-lcdfilter-default.conf /etc/fonts/conf.d`

`ln -s /etc/fonts/conf.avail/10-sub-pixel-rgb.conf /etc/fonts/conf.d`

- Powerline Fonts

- git clone https://github.com/powerline/fonts.git 

- cd fonts; ./install.sh; cd ..; rm -rf fonts 

- Terminal

- pacaur -S rxvt-unicode termite 

- See also: [Switching from urxvt to termite &#8211; random($foo)](https://randomfoo.net/2018/06/30/switching-from-urxvt-to-termite)

- File Manager (including iOS + Android support)

- pacaur -S gvfs gvfs-afc gvfs-gphoto2 gvfs-mtp mtpfs thunar thunar-volman thunar-archive-plugin thunar-media-tags-plugin tumbler usbmuxd xarchiver 

- Clipboard Manager

- pacaur -S copyq clipit 

- Notifications

- pacaur -S dunst 

- Launcher

- pacaur -S bc pastebinit albert 

-  Search (recoll may be better, will test if it ever becomes a need/problem)

- pacaur -S tracker 

- tracker daemon -s 

- tracker status 

- tracker-needle for search gui

- pacaur -S ripgrep

- Sound

- pacaur -S alsa-utils pulseaudio pulseaudio-alsa pavucontrol pnmixer

## **Browsers**

- Chromium

- pacuar -S chromium 

- Google Chrome

- pacaur -S google-chrome 

- pacaur -S google-chrome-beta 

- Firefox

- pacaur -S firefox 

- Firefox Developer (use Firefox dependencies)

- the AUR is broken and we want regular updates anyway

`wget https://download.mozilla.org/?product=firefox-devedition-latest-ssl&os=linux64&lang=en-US`

- see also: https://download-installer.cdn.mozilla.net/pub/firefox/nightly/latest-mozilla-aurora/

- tar xvfj firefox-{$version}.en-US.linux-x86_64.tar.bz2 

- sudo mv firefox /opt/firefox-developer 

-  sudo ln -s /opt/firefox-developer/firefox /usr/bin/firefox-developer 

- Flash for Firefox

- pacaur -S freshplayerplugin-git 

- Chek version: [Adobe - Download Adobe Acrobat Reader DC](http://www.adobe.com/software/flash/about/)

- H.264 for Firefox

- pacaur -S gstreamer gst-libav gst-plugins-base gst-plugins-good gst-plugins-ugly 

- about:config

- media.gstreamer.enabled=true

- media.mediasource.enabled=true

- media.mediasource.mp4.enabled=true

- media.mediasource.webm.enabled=true

- Check support: https://www.youtube.com/html5

- Firefox Developer Edition has issues w/ H.264

- Google Talk

- pacuar -S google-talkplugin 

- Set Default Browser

- xdg-settings set default-web-browser google-chrome-beta.desktop 

- Settings are in ~/.config/mimeapps.list 

- You can debug via:

-  bash -x xdg-open http://www.google.com 

- See [Default applications - ArchWiki](https://wiki.archlinux.org/index.php/Default_applications)

## **Development**

- General

- pacaur -S gvim 

- make sure .vimrc is installed (see config)

- git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim 

- vim +PluginInstall +qall 

- pacaur -S npm 

- sudo npm install http-server -g 

- pacaur -S racket 

- sudo pip install httpie 

- sudo pip install ipython[notebook] 

- Lensley

- sudo easy_install-2.7 pip 

- sudo pip2 install envoy ll-xist==3.25 pycurl pyserial python-memcached 

- pacaur -S imagemagick openjpeg2 

- pacaur -S mysql-workbench 

- VR

- pacaur -S unity-editor 

- pacaur -S osvr-core-git osvr-libfunctionality-git osvr-oculus-rift-git osvr-steamvr-git osvr-tracker-viewer-git 

- ARM

- pacaur -S debootstrap qemu-user-static binfmt-support 

## **WINE/1Password**

- uncomment [multilib] in /etc/pacman.conf

- pacaur -Syu 

- pacaur -S wine winetricks lib32-alsa-lib lib32-alsa-plugins lib32-mpg123 lib32-libpulse lib32-gnutls samba 

- winetricks allfonts 

- wine 1Password-4.6.0.585.exe 

- where 1Password... is the installer

- To run 1Password

- wine 'C:\Program Files (x86)\1Password 4\1Password.exe' 

- see ~/.local/share/applications/wine/Programs/1Password/1Password 4.desktop 

- Browser plugin

- Disable signature validation in 1Password > Help > Advanced

- [https://support.1password.com/code-signature/](https://support.1password.com/invalid-code-signature-win/)

- Install as Normal (ie via Extension Stores)

- To autostart 1Password Helper

- Add to .config/openbox/autostart 

- wine 'C:\Program Files (x86)\1Password 4\Agile1pAgent.exe' 

- See also:

- https://gist.github.com/matchy2/7c3c3eb82c5056d0fd59 

- Protocol

- [Chrome Extension on Linux - Page 2 — 1Password Support Community](https://discussions.agilebits.com/discussion/2936/chrome-extension-on-linux/p2)

- [1Password and Wine, safety? — 1Password Support Community](https://discussions.agilebits.com/discussion/38328/1password-and-wine-safety)

- [Blog | 1Password](https://blog.agilebits.com/2015/06/17/1password-inter-process-communication-discussion/)

- http://niels.kobschaetzki.net/blog/2014/07/10/1password-4-in-linux/

- [New Product Request: 1Password for Linux [In Progress] - Page 9 — 1Password Support Community](https://discussions.agilebits.com/discussion/2846/new-product-request-1password-for-linux/p9)

## **Multimedia**

- Images

- pacaur -S eog gthumb qiv 

- pacaur -S evince mcomix 

- pacaur -S gimp

- pacaur  -S okular

- Music

- pacaur -S clamz moc-svn mopidy mopidy-spotify spotify 

- Spotify may have issues w/ the AUR (2017-04-25)

`gpg --recv-keys --keyserver hkp://pgp.mit.edu D9C4D26D0E604491`

`gpg --recv-keys --keyserver hkp://pgp.mit.edu 5CC908FDB71E12C2`

`pacaur -S libopenssl-1.0-compat libcurl-openssl-1.0`

`cd ~/.cache/pacaur/spotify`

`git clean -fdx`

`git pull origin # cheers agm28011997`

`git checkout 226c803`

- Reference:

- https://aur.archlinux.org/packages/spotify/

- Video

- pacaur -S atomicparsley ffmpeg rtmpdump gnome-vfs gst-libav gst-plugins-bad gst-plugins-good libva-vdpau-driver libmtp lua-socket mpv vlc youtube-dl 

- new versions of vlc may segfault w/o intel-ucode update

## **Slack**

- pacaur -S slack-desktop 

## **Dropbox**

- pacaur -S dropbox dropbox-cli thunar-dropbox 

- Reference[:](https://wiki.archlinux.org/index.php/Dropbox) [Dropbox - ArchWiki](https://wiki.archlinux.org/index.php/Dropbox)

- MAX file watches

- echo fs.inotify.max_user_watches=100000 | sudo tee -a /etc/sysctl.conf; sudo sysctl -p 

## **Android Development**

- Install

- vi /etc/pacman.conf and enable [multilib] and [multilib-testing] 

- pacaur -S android-sdk android-sdk-platform-tools android-sdk-build-tools android-studio android-udev 

- infinality bundles preferred but maybe not available?

- Permissions for sdk manager updates

- sudo chown -R :lhl /opt/android-sdk 

- sudo chmod -R g+w /opt/android-sdk 

- Fix Fonts

- sudo vi /opt/android-studio/bin/studio64.vmoptions 

- -Dawt.useSystemAAFontSettings=on 

- Reference: [Android - ArchWiki](https://wiki.archlinux.org/index.php/Android)

## **Steam**

- pacaur -S steam 
- requires multilib

## **Bluetooth**

- pacaur -S bluez bluez-firmware bluez-libs bluez-utils pulseaudio-alsa pulseaudio-bluetooth 

- pacaur -S blueman 

- Notes

- depending on your tlp settings, you may need to rfkill list and rfkill unblock bluetooth to enable Bluetooth. You can change settings in /etc/default/tlp 

- Once bluetooth is enabled, blueman-applet works great for searching, pairing, and setting up devices as an audio sink.

- See: [12.04 - How to enable hard-blocked bluetooth in Thinkpad Edge 320 - Ask Ubuntu](http://askubuntu.com/questions/180744/how-to-enable-hard-blocked-bluetooth-in-thinkpad-edge-320)

- Reference

- [Bluetooth - ArchWiki](https://wiki.archlinux.org/index.php/Bluetooth)

- [Bluetooth headset - ArchWiki](https://wiki.archlinux.org/index.php/Bluetooth_headset)

- [Blueman - ArchWiki](https://wiki.archlinux.org/index.php/Blueman)

- [name change in progress: Bluetooth headphones and Arch Linux: the endless battle](http://vlsd.blogspot.com/2013/11/bluetooth-headphones-and-arch-linux.html)

- Autostart (on boot)

- [Bluetooth - ArchWiki](https://wiki.archlinux.org/index.php/Bluetooth#Auto_power-on_after_boot)

- For advanced BT audio support use pulseaudio-modules-bt-git

- https://aur.archlinux.org/packages/pulseaudio-modules-bt-git/

- [GitHub - EHfive/pulseaudio-modules-bt: [Deprecated, see https://github.com/EHfive/pulseaudio-modules-bt/issues/154] Adds Sony LDAC, aptX, aptX HD, AAC codecs (A2DP Audio) support to PulseAudio on Linux](https://github.com/EHfive/pulseaudio-modules-bt)

- [Sony MDR-1000X on Linux | bytee.net](https://bytee.net/blog/sony-mdr-1000x-on-linux)

- [Better Bluetooth sound quality on Linux | Brno hat](https://eischmann.wordpress.com/2019/02/11/better-bluetooth-sound-quality-on-linux/)

Sony MDR-1000XM3 Setup

`## Requires pulseaudio-modules-bt-git (w/ libldac)`

`# echo 'load-module module-bluetooth-discover a2dp_config="ldac_eqmid=hq"' >> /etc/pulse/default.pa`

`# echo 'load-module module-bluez5-discover a2dp_config="ldac_eqmid=sq"' >> /etc/pulse/default.pa`

`$ pulseaudio -k; pulseaudio --start`

`   `

`# Reconnect w/ blueman or bluetoothctl`

`   `

`$ pactl list sinks | grep -e bluez -e a2dp_codec`

        `Name: bluez_sink.XX_XX_XX_XX_XX_XX.a2dp_sink`

        `Driver: module-bluez5-device.c`

        `Monitor Source: bluez_sink.XX_XX_XX_XX_XX_XX.a2dp_sink.monitor`

                `bluetooth.a2dp_codec = "LDAC"`

                `device.api = "bluez"`

                `bluez.path = "/org/bluez/hci0/dev_XX_XX_XX_XX_XX_XX"`

                `bluez.class = "0x240404"`

                `bluez.alias = "WH-1000XM3"`

## Fonts

`pacaur -S all-repository-fonts`

`pacaur -S nerd-fonts-git`

See also: https://aur.archlinux.org/packages/ttf-google-fonts-git/

(updated too often to install)

[GitHub - ryanoasis/nerd-fonts: Iconic font aggregator, collection, &amp; patcher. 3,600+ icons, 50+ patched fonts: Hack, Source Code Pro, more. Glyph collections: Font Awesome, Material Design Icons, Octicons, &amp; more](https://github.com/ryanoasis/nerd-fonts)

## Printing

`pacaur -S cups cups-pdf`

`systemctl enable org.cups.cupsd`

`systemctl start org.cups.cupsd`

`   `

`### Add user to sys to be able to lpinfo as user (vigr, vigr -s)`

`   `

`# https://willhaley.com/blog/printing-in-arch-linux/`

`# https://wiki.archlinux.org/index.php/CUPS/Troubleshooting#Bad_permissions`

`/etc/udev/rules.d/10-dymo.rules`

`SUBSYSTEMS=="usb", ATTRS{idVendor}=="0922", ATTRS{idProduct}=="1001", MODE="0664", GROUP="lp", OWNER="lhl"`

`udevadm control --reload-rules`

`# replug device`

`# to check lsusb to get device bus etc, the ls -l /dev/bus/usb/[bus] to make sure permissions are correct`

## Electron Apps

**Dropbox Paper**

Papyrus

**Wunderlist**

Wunderlistux

[GitHub - edipox/wunderlistux: An electron wrapper for wunderlist made with for Linux (specially for elementary OS)](https://github.com/edipox/wunderlistux)

- Run installer script (be sure to review it yourself)

`cd /usr/local/bin`

`sudo ln -s /opt/wunderlistux/Wunderlistux`

**Facebook Messenger**

Messenger for Desktop

[GitHub - aluxian/Messenger-for-Desktop: This is not an official Facebook product, and is not affiliated with, or sponsored or endorsed by, Facebook.](https://github.com/aluxian/Messenger-for-Desktop)

Caprine

[GitHub - sindresorhus/caprine: Elegant Facebook Messenger desktop app](https://github.com/sindresorhus/caprine)

**Evernote**

Whatever

[GitHub - sbrshk/whatever: An unofficial Evernote desktop client for Linux](https://github.com/CellarD0-0r/whatever)

## **Config**

- Setup .ssh keys

- Clone private dotfiles repo

- Checkout onto home/local volume in case /data doesn’t mount

- Symlink config

- mv .config .config.local 

- ln -s dotfiles/common/config .config
